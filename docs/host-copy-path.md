# Host copy path — how device data lands on the CPU

Sources:
- `docs/aten_xpu/extern/stream_executor/executor.cppm`
- `docs/aten_xpu/extern/stream_executor/allocator/` (device source, host destination)
- `docs/aten_xpu/extern/kernel/copy/` (graph swap path)

Companion: `docs/allocator-flow.md`, `docs/stream-executor-map.md`.

---

## 1. The two ends of a D2H copy

```
SOURCE (device)                                     DESTINATION (CPU)
─────────────────────────────────────────────       ─────────────────────────────────
DeviceMemoryBase src                                 void* host_dst
  opaque  = block VA ─┐                                pageable: malloc/new/CPU tensor
  size    = n          │                                pinned:   allocator.allocate(k_host_pinned)
  payload = SyclBlock* │                                unified:  allocator.allocate(k_unified), read directly
                       ▼
        VA -> GPU page tables -> VRAM chunk
```

The copy call only receives the source **pointer** (`src.getOpaque()`), not the `SyclBlock*`. The block never travels through the copy; it only explains what physical memory the VA points to.

`DeviceMemoryBase` fields (`include/c/extern/stream_executor/types.h`):

| Field | D2H meaning |
|---|---|
| `opaque` | Device VA handed to SYCL `queue.memcpy` |
| `size` | Byte count; caller also passes explicit `size` (executor uses the argument) |
| `payload` | `SyclBlock*` for device blocks; 0 for host/unified. Ignored by copy |
| `ext` | Unused |

---

## 2. Big picture

```mermaid
flowchart LR
  subgraph DEV["Device side"]
    BLK["SyclBlock<br/>m_pointer (VA), m_size, m_queue"]
    SEG["normal segment<br/>aligned_alloc_device"]
    EXP["expandable segment<br/>reserved VA + mapped chunk"]
    VRAM["VRAM pages"]
    BLK --> SEG --> VRAM
    BLK --> EXP --> VRAM
  end

  subgraph SUB["Submit"]
    APP["Host calls Executor::memcpy_dtoh"]
    Q["Stream queue (in-order)"]
    APP -->|"enqueue queue.memcpy"| Q
    Q -->|"after earlier kernels on same stream"| CPY["DMA / copy command"]
  end

  subgraph DST["Host side"]
    PAGE["pageable buffer"]
    PIN["SyclHostCache pinned buffer"]
    UNI["unified buffer (no copy)"]
  end

  VRAM --> CPY
  CPY -->|"DMA direct or staged"| PAGE
  CPY -->|"DMA direct"| PIN
  UNI -.->|"host reads after sync"| UNI
  Q --> DONE["sync: stream.synchronize / event wait"]
  DONE --> PAGE
  DONE --> PIN
```

The in-order queue is what guarantees all earlier kernels writing the source have finished before the copy reads it.

---

## 3. Async path: `Executor::memcpy_dtoh`

Call chain:

```
ice::sonic::Executor::memcpy_dtoh(device, stream, host_dst, &src, size, status)
  -> TF_ExecutorOps::memcpy_dtoh
  -> generated wrapper unwraps Device, Stream, DeviceMemoryBase
  -> SyclExecutor::memcpy_dtoh            (executor.cppm:276)
       -> submit_copy(stream, host_dst, src->getOpaque(), size, status)
            queue = SyclStream::from_handle(stream).getNativeQueue()
            queue.memcpy(host_dst, device_src, size) -> sycl::event
            profile_collector.record(queue, "memcpy", COPY, size, event)
```

Key points:

1. `queue.memcpy(host_dst, device_src, size)` **enqueues** a copy on the stream's in-order queue. It does not block.
2. Returns immediately after enqueue; the host buffer contents are undefined until synchronization.
3. The `sycl::event` is passed to the profile collector only. If profiling is disabled, the event is still created but retained only long enough for the record call.
4. `device` argument is not used by `submit_copy`; the stream's queue determines the device.
5. Device parameter here is the source; SYCL USM pointer rules mean destination can be host USM/pinned or pageable memory accepted by `queue.memcpy`.

Failure handling:

- A synchronous `sycl::exception` while enqueueing is caught and written to `out_status` via `fail_from`.
- Async execution errors land in the queue's shared error string (`make_async_handler`, `intern/status.cppm:52`). They surface through `Executor::get_stream_status` (`executor.cppm:127`) or a later `synchronize`.

`sync_memcpy_dtoh` uses a different route; see section 6.

---

## 4. `queue.memcpy` execution

```
Stream queue (in-order)
  [ kernel: write src ]  [ memcpy(dst_host, src, n) ]  [ next kernel ]
         |                        |                         |
         +-- must complete -------+                         |
                                  +-- before enqueue returns? no:
                                      copy is queued; completion is async
```

When the copy command executes:

1. Copy engine reads `src` VA. GPU MMU looks up page tables for that VA and translates to the physical VRAM chunk (plain segment or mapped expandable chunk).
2. DMA copies from VRAM to host physical pages, across PCIe/C2C.
3. If `dst_host` is:
   - **pinned / host USM**: direct DMA.
   - **pageable**: the runtime/driver stages through an internal pinned buffer and copies into the pageable pages. Completion ordering still holds after the event.
4. Completion signals the queue's in-order progression. The next queued command can start.

The allocator's block bookkeeping is not consulted. Only the VA in `opaque` matters. For expandable segments, the chunk must be mapped (guaranteed while the block is allocated); otherwise the copy faults.

---

## 5. Synchronization: when CPU may read

| Mechanism | Code | Guarantee |
|---|---|---|
| Stream wait | `stream.synchronize()` (`stream.cppm:132`) | `queue.wait_and_throw()`; all earlier work on this queue complete |
| Host block | `Executor::block_host_until_done` (`executor.cppm:370`) | same on the given stream |
| Event record + wait | `record_event` then `block_host_for_event` | barrier event completes; host waits |
| Sync copy | `Executor::sync_memcpy_dtoh` | memcpy and wait in one call |
| Device-side barrier | `wait_for_event` / `create_stream_dependency` | orders queues without host wait |

Correct async sequence:

```
kernel writes src on stream A
executor.memcpy_dtoh(device, A, host_dst, &src, n)
stream.synchronize()           <-- only now host_dst is valid to read
```

If the source was produced on another stream B, a barrier (event wait/dependency) or a regular stream sync of B must happen before the copy is enqueued on A, or the copy may read stale/in-progress VRAM.

Memory visibility: the host must not read or modify `host_dst` until the copy completion is observed. There is no CPU cache flush call in the API; SYCL synchronization provides visibility.

---

## 6. Sync path: `Executor::sync_memcpy_dtoh`

Call chain:

```
ice::sonic::Executor::sync_memcpy_dtoh(device, host_dst, &src, size, status)
  -> SyclExecutor::sync_memcpy_dtoh        (executor.cppm:315)
       -> blocking_copy(device, host_dst, src->getOpaque(), size, status)
            sycl::queue queue{m_context, native_device(device)}  // throwaway
            queue.memcpy(host_dst, src, size).wait_and_throw()
```

Differences from async:

- Creates a fresh queue not tied to the caller's stream state.
- Runs and waits immediately.
- Does **not** observe work still pending on the caller's stream. If the source was written by a kernel on stream A and that stream is not yet drained, this can race. Caller must synchronize the stream first.
- Not recorded by the profile collector.
- On exception, writes `out_status`; otherwise returns once host memory is valid.

Use it for cold copies where no stream ordering is in play; otherwise use async + sync on that stream.

---

## 7. Where the host destination comes from

### Pageable host memory

A normal CPU tensor/buffer (`std::vector`, PyTorch CPU allocation, `new[]`). Pass its address as `host_dst`. The runtime handles staging if it cannot DMA directly.

### Pinned host memory via the allocator

```cpp
DeviceMemoryBase host = allocator.allocate(n, MemorySpace::k_host_pinned, stream, status);
```

Flow:
- `SyclAllocator::allocate` (`allocator.cppm:136`) → `m_host_cache->allocate(n)`.
- `SyclHostCache` (`host_cache.cppm:34`): `bit_ceil(max(n, 512))`, reuse a bucket or `sycl::aligned_alloc_host(512, rounded, context)`.
- Returns a `DeviceMemoryBase` with `opaque` = host pointer, `payload` = 0.
- Pass `host.getOpaque()` as `host_dst` to `memcpy_dtoh` / `sync_memcpy_dtoh`.

After the copy:
- If the host buffer may be freed while the GPU still uses it, call `allocator.record_stream(&host, copy_stream, status)`. `record_stream` sees payload == 0 and calls `m_host_cache->record_stream(opaque, queue)` (`allocator.cppm:190`).
- `allocator.deallocate(&host)` → `m_host_cache->deallocate`. With pending stream uses, the host cache submits one barrier per queue and returns the pointer to the free bucket only when all complete (`host_cache.cppm:66-84`).

Pinned host memory is not counted in `reserved_bytes` and not limited by `set_memory_fraction`.

### Unified host/device memory

```cpp
DeviceMemoryBase shared = allocator.allocate(n, MemorySpace::k_unified, stream, status);
```

- Allocated with `sycl::aligned_alloc_shared(512, n, device, context)` (`allocator.cppm:142`).
- `opaque` is the shared pointer, `payload` = 0.
- Kernel and CPU share one pointer; no `memcpy_dtoh` needed. Just synchronize the stream, then CPU reads `shared.getOpaque()`.
- `record_stream` on unified is a no-op: host cache does not own the pointer. The caller must not free it until device work completes.

---

## 8. Kernel-side copy path (`_CopyFromXpuToHost`)

Used by the memory optimizer's swap-out (grappler), not the executor API.

`docs/aten_xpu/extern/kernel/copy/copy_to_host.cppm`:

```cpp
class SyclCopyToHostKernel ... {
    static constexpr std::array<std::string_view, 1> k_host_memory_args{"y"};
    void compute(SyclKernelContext& context) {
        auto input = context.getInput(0);
        auto queue = context.getQueue();
        auto output = context.allocateOutput(0, ..., input->getDims()); // host memory arg
        queue->get().memcpy(output->get().getData(), input->get().getData(),
                            input->get().getByteSize()).wait();
    }
};
```

- Input is device tensor; output `y` is registered as host memory arg, so the kernel context allocates it on the host.
- Copy is enqueued on the kernel context's stream queue and **waited on inside compute** (blocking).
- `_CopyFromHostToXpu` mirrors it for swap-in.

This route is independent of `SyclExecutor` memcpy slots, but uses the same queue ordering and raw pointer values.

---

## 9. Sequence: async D2H into pinned host memory

```mermaid
sequenceDiagram
  participant H as Host
  participant AL as SyclAllocator
  participant EX as SyclExecutor
  participant QA as Stream A queue
  participant GPU as GPU copy engine
  participant HC as SyclHostCache

  H->>AL: allocate(n, k_host_pinned, A)
  AL->>HC: allocate(n)
  HC-->>H: opaque = aligned_alloc_host ptr

  H->>EX: memcpy_dtoh(dev, A, host_dst, &src, n)
  EX->>QA: queue.memcpy(host_dst, src.opaque, n)
  Note over QA: queued after earlier kernels on A
  EX-->>H: returns (async, data not yet valid)

  QA->>GPU: execute copy command
  GPU->>GPU: MMU: src VA -> VRAM chunk
  GPU->>HC: DMA writes pinned host pages

  H->>QA: stream.synchronize()
  QA-->>H: wait_and_throw complete
  Note over H: host_dst now valid; CPU reads

  H->>AL: record_stream(&host, A)
  H->>AL: deallocate(&host)
  AL->>HC: deallocate -> barrier on A / defer
```

---

## 10. Sequence: sync D2H

```mermaid
sequenceDiagram
  participant H as Host
  participant EX as SyclExecutor
  participant QN as New temporary queue
  participant GPU as GPU copy engine

  H->>EX: sync_memcpy_dtoh(dev, host_dst, &src, n)
  EX->>QN: sycl::queue{context, device}
  EX->>QN: memcpy(host_dst, src.opaque, n)
  QN->>GPU: execute copy
  EX->>QN: wait_and_throw()
  QN-->>EX: complete
  EX-->>H: returns; host_dst valid
  Note over H: does not wait for earlier work on caller stream
```

---

## 11. Ordering and lifetime checklist

1. **Producer before copy.** Same stream = automatic by in-order queue. Other stream = add event dependency or wait first.
2. **Copy before CPU read.** `stream.synchronize()`, `block_host_until_done`, or event wait. Never read after enqueue only.
3. **Destination lifetime.** Pinned host buffer: keep alive until sync, or `record_stream`/defer. Pageable buffer: keep alive until sync.
4. **Source lifetime.** The source device block can be freed after enqueue if reused only on the same queue, because the copy is ordered before the reused block's new work. Cross-queue reuse needs `record_stream` on the source.
5. **Size.** Copy uses explicit `size`. The allocator handle's `size` is not checked; reading past the block can read adjacent blocks or unmapped pages.
6. **Expandable chunks.** Block pointers are inside reserved VA; copy faults if the chunk is not mapped. Allocated blocks always have mapped chunks; freed merged blocks are reused after mapping.
7. **Unbound stream.** `queue_of` dereferences `SyclStream::m_queue` with no null check; the stream must have been created/bound.

---

## 12. Error and status paths

| Failure | Where it appears |
|---|---|
| Enqueue copy fails synchronously (e.g. bad args) | `sycl::exception` caught in `submit_copy`; `out_status` set |
| Enqueue sync copy fails | caught in `blocking_copy`; `out_status` set |
| Async device fault during copy | queue async error sink; `get_stream_status` returns `k_internal` |
| Wait fails | `synchronize` / `block_host_*` / sync copy catch and set `out_status` |
| Source block freed and reused too early | no check; wrong results or fault (ordering rules violated) |
| Size/pointer mismatch | no check; undefined reads |

---

## 13. One-paragraph summary

A device allocation's `opaque` field is a VA inside a `SyclBlock`; the block records the queue, pool, size and (for expandable segments) the physical chunk mapping. `memcpy_dtoh` hands that VA to `queue.memcpy` on the stream's in-order queue, which runs after earlier kernels, translates the VA through the GPU MMU to VRAM, and DMAs into the host destination. The host buffer is valid only after stream/event synchronization. `sync_memcpy_dtoh` does the same on a fresh queue and waits immediately, without caller-stream ordering. Data in unified memory skips the copy entirely and is read by the CPU after synchronization.
