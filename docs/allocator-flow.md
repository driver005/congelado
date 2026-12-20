# XPU caching allocator — flow diagrams

Source: `docs/aten_xpu/extern/stream_executor/allocator/`
Companion: `docs/stream-executor-map.md`

All diagrams describe the code as written, including paths that are currently unreachable. Those are called out.

---

## 1. Components

```mermaid
flowchart LR
  EX["Executor::create_allocator_internal"] --> AL["SyclAllocator"]
  AL --> SP{"memory_space"}
  SP -->|"k_device"| DEV["device cache"]
  SP -->|"k_host_pinned"| HC["SyclHostCache"]
  SP -->|"k_unified"| UNI["aligned_alloc_shared"]

  DEV --> DS["default small pool<br/>request at most 1 MiB"]
  DEV --> DL["default large pool<br/>request over 1 MiB"]
  DEV --> RP["registered pools<br/>SyclMemPool"]

  DS --> BLK["SyclBlock"]
  DL --> BLK
  RP --> BLK

  AL --> SEG["expandable segments"]
  AL --> IPC["SyclIpcMemory"]
  AL --> ST["SyclAllocatorStats"]
  AL --> TR["SyclAllocatorTrace"]
  AL --> SN["SyclAllocatorSnapshot"]

  SEG --> PM["physical_mem per mapped chunk"]
```

---

## 2. `allocate()` — top-level dispatch

```mermaid
flowchart TD
  A["allocate(size, space, stream)"] --> B{"space"}
  B -->|"host_pinned"| H["host_cache.allocate(size)"]
  B -->|"unified"| U["aligned_alloc_shared(512, size)"]
  B -->|"device"| C["malloc(size, stream)"]

  C --> C1{"active captures == 0?"}
  C1 -->|"yes"| C2["process_events()"]
  C1 -->|"no"| C3["skip"]
  C2 --> D
  C3 --> D["round_size(size)"]
  D --> E["select_pool(size, stream)"]
  E --> F["segment_size_for(size)"]
  F --> G["take_free_block(pool, queue, size)"]

  G --> G1{"found?"}
  G1 -->|"yes"| K["carve_block()"]
  G1 -->|"no"| I["allocate_segment()"]
  I --> I1{"block?"}
  I1 -->|"yes"| K
  I1 -->|"no"| J["try_mem_pool_fallback()"]
  J --> J1{"block?"}
  J1 -->|"yes"| K
  J1 -->|"no"| L["release_cached_blocks()<br/>allocate_segment(retry)"]
  L --> L1{"block?"}
  L1 -->|"yes"| K
  L1 -->|"no"| OOM["out_of_memory<br/>OOM message"]

  K --> M["mark allocated<br/>m_allocated[ptr] = block<br/>stats + trace"]
  M --> N["garbage_collect()"]
  N --> R["return block"]
  H --> R
  U --> R
```

---

## 3. `malloc()` — detail

```mermaid
flowchart TD
  A["malloc(requested, stream)"] --> B["queue = resolve_queue(stream)"]
  B --> C["size = round_size(requested)"]
  C --> D["pool = select_pool(size, stream)"]
  D --> E["allocation_size = segment_size_for(size)"]

  E --> F["take_free_block(pool, queue, size)"]
  F --> F1{"best fit found?"}
  F1 -->|"no"| G["allocate_segment(pool, queue, size, allocation_size, retry=false)"]
  F1 -->|"yes"| H{"max_split_size rules"}
  H -->|"reject"| G
  H -->|"accept"| K

  G --> G1{"block?"}
  G1 -->|"yes"| K
  G1 -->|"no"| I["try_mem_pool_fallback(queue, size, pool)"]
  I --> I1{"block?"}
  I1 -->|"yes"| K
  I1 -->|"no"| J["release_cached_blocks(nullopt)<br/>allocate_segment(retry=true)"]
  J --> J1{"block?"}
  J1 -->|"yes"| K
  J1 -->|"no"| OOM["return nullptr"]

  K["carve_block(block, size, requested)"] --> L["m_allocated.emplace(ptr, block)<br/>stats.increase(...)<br/>trace.record(alloc)"]
  L --> M["garbage_collect()"]
  M --> N["return block"]
```

`resolve_queue`: null stream → allocator's `m_default_queue`; otherwise the stream's native queue.

---

## 4. Size classes

| Constant | Value | Meaning |
|---|---:|---|
| `k_min_block_size` | 512 B | Allocation alignment |
| `k_small_size` | 1 MiB | Small/large split |
| `k_small_buffer` | 2 MiB | Segment size for small pool |
| `k_min_large_alloc` | 10 MiB | Below this, large segment is fixed 20 MiB |
| `k_round_large` | 2 MiB | Rounding for large requests |
| `k_large_segment` | 20 MiB | Segment size for large requests under 10 MiB |
| `k_large_buffer` | 20 MiB | Oversize rejection slack |

```
segment_size_for(size):
  size <= 1 MiB   -> 2 MiB
  size < 10 MiB   -> 20 MiB
  size >= 10 MiB  -> ceil(size / 2 MiB) * 2 MiB
```

---

## 5. Segment and block layout

A segment is one `sycl::aligned_alloc_device(512, segment_size)`. The allocator splits it into `SyclBlock` nodes linked by `previous` / `next` in address order.

```
segment (2 MiB or 20 MiB, 512-byte aligned)
+------------+------------+---------------------------+
| SyclBlock  | SyclBlock  | SyclBlock                 |
| allocated  | allocated  | free                      |
| size=8 KiB | size=4 KiB | size=rest                 |
+------------+------------+---------------------------+
^            ^            ^
|            |            +-- in pool.getBlocks()  (free set)
|            +--------------- in m_allocated
+---------------------------- segment head

requested_size may be smaller than size (rounding + carving).
```

Per-block state that controls reuse:

```
m_allocated = false
m_event_count = 0
m_stream_uses = {}
        |
        v
      is_free() == true   ->   reusable on m_queue only
```

`SyclBlockPool::m_blocks` is ordered by `(queue, size, pointer)`, so a free block is only found by `lower_bound` for the **same queue**.

---

## 6. Split on allocate

```
before:
  [================ free block 16 MiB ================]

carve_block(size = 1 MiB):
  [== allocated 1 MiB ==][======= free remainder 15 MiB =======]
                          ^
                          new head for the remainder
```

Rules (`should_split`):

```
no_split option                 -> never split
non-default pool with no_split  -> never split
small pool or expandable mode   -> split if remainder >= 512 B
large pool                      -> split if size < max_split_size
                                          and remainder > 1 MiB
```

`requested_size` is stored separately so stats and snapshots show the real demand, not the rounded block size.

---

## 7. `deallocate()`

```mermaid
flowchart TD
  A["deallocate(memory)"] --> B{"payload != 0?"}
  B -->|"no"| C{"host cache owns?"}
  C -->|"yes"| C1["host cache deallocate<br/>may defer on streams"]
  C -->|"no"| C2{"in m_unified?"}
  C2 -->|"yes"| C3["sycl::free"]
  C2 -->|"no"| C4["no-op<br/>IPC pointer: use close_memory"]

  B -->|"yes"| D["block = payload"]
  D --> E["setAllocated(false)<br/>erase m_allocated<br/>stats + trace free_requested"]
  E --> F{"stream uses empty?"}
  F -->|"yes"| G["free_block()"]
  F -->|"no"| H{"active captures > 0?"}
  H -->|"yes"| I["m_deferred_blocks<br/>unreachable today"]
  H -->|"no"| J["insert_events()"]

  J --> K["for each queue:<br/>event_count++<br/>submit_barrier()"]
  K --> L["next malloc:<br/>process_events()"]
  L --> M{"all barriers complete?"}
  M -->|"no"| L
  M -->|"yes"| G

  G --> N["merge free neighbours<br/>insert into pool free set<br/>stats active/active_bytes down"]
```

---

## 8. Block lifecycle

```mermaid
stateDiagram-v2
  [*] --> Unmapped: expandable segment created
  [*] --> MappedFree: aligned_alloc_device

  Unmapped --> MappedFree: map_block()
  MappedFree --> Allocated: carve_block()
  Allocated --> MappedFree: deallocate, no stream uses
  Allocated --> PendingBarriers: deallocate, stream uses present
  PendingBarriers --> MappedFree: all barriers complete
  MappedFree --> Unmapped: unmap_block()
  MappedFree --> [*]: empty_cache or release
  Unmapped --> [*]: release or allocator destruction
```

`PendingBarriers` is when `event_count > 0`. `m_stream_uses` is cleared when the barriers are submitted.

`DeferredCapture` is omitted because `SyclAllocator::setCapturing` is never called. As written, a free during graph capture still goes through `PendingBarriers`.

---

## 9. Stream-ordered reuse

```mermaid
sequenceDiagram
  participant H as Host
  participant AL as SyclAllocator
  participant BL as SyclBlock
  participant QA as Stream A
  participant QB as Stream B

  H->>AL: allocate(1 KiB, k_device, A)
  AL->>QA: aligned_alloc_device or reuse from pool A
  AL->>BL: allocated=true, queue=A
  AL-->>H: memory

  H->>AL: record_stream(memory, B)
  AL->>BL: stream_uses += B

  H->>AL: deallocate(memory)
  AL->>BL: allocated=false
  AL->>QB: ext_oneapi_submit_barrier()
  AL->>BL: event_count=1

  Note over QB: queued work on B runs

  H->>AL: allocate(1 KiB, k_device, A)
  AL->>BL: process_events()
  QB-->>AL: barrier complete
  AL->>BL: event_count=0
  AL->>BL: free_block(), merge, insert free set
  AL-->>H: same block may be reused
```

Without `record_stream(B)`, the block is reusable immediately after `deallocate` and B may still be reading it. That is the bug the mechanism prevents.

---

## 10. Pool routing

```mermaid
flowchart TD
  A["malloc(size, stream)"] --> B["select_pool(size, stream)"]
  B --> C{"registered pool matches?<br/>allocating && filter(stream)"}
  C -->|"yes"| D{"size <= 1 MiB?"}
  C -->|"no"| E{"size <= 1 MiB?"}

  D -->|"yes"| P1["pool.small_blocks"]
  D -->|"no"| P2["pool.large_blocks"]

  E -->|"yes"| P3["default m_small_blocks"]
  E -->|"no"| P4["default m_large_blocks"]

  P1 --> X["take_best_fit on that pool"]
  P2 --> X
  P3 --> X
  P4 --> X

  X --> Y{"default pool failed and<br/>pool.use_on_oom or global use_on_oom?"}
  Y -->|"yes"| Z["try free blocks in registered pools"]
  Y -->|"no"| W["allocate segment"]
  Z --> W
```

Routing state lives on `SyclMemPool`:

```
begin_allocate_to_pool(filter, data)
        |
        v
  m_allocating = true
  select_pool() routes matching allocations here
        |
        v
end_allocate_to_pool()
  m_allocating = false
```

`m_no_split` and raw allocate/deallocate hooks exist on the class but have no ABI slot.

---

## 11. Expandable segments

One VA reservation per `SyclExpandableSegment`. Physical chunks are mapped and unmapped inside it.

```
VA reservation: 1.125 * global_mem_size
+---------+---------+---------+---------+-----+---------+
| chunk 0 | chunk 1 | chunk 2 | chunk 3 | ... | chunk N |
+---------+---------+---------+---------+-----+---------+
   mapped    mapped    unmapped   mapped
   p_mem 0   p_mem 1     none     p_mem 3

m_handles: [P0] [P1] [null] [P3] ...
```

Mapping rounds outward:

```
request [1.5 MiB .. 3.5 MiB) with 2 MiB chunks

chunk:   0          1          2
map:   [========================]
       begin=floor(1.5/2)=0
       end  =ceil (3.5/2)=2
```

Unmapping rounds inward:

```
same range

chunk:   0          1          2
unmap:             [====]
       begin=ceil (1.5/2)=1
       end  =floor(3.5/2)=1
       begin >= end -> nothing unmapped
```

Only whole chunks are released. A chunk still backing a live block stays mapped.

```mermaid
flowchart TD
  A["allocate_expandable(pool, queue, size)"] --> B["find_expandable_block()"]
  B --> C{"enough contiguous unmapped chunks?"}
  C -->|"no"| D["new SyclExpandableSegment<br/>reserve_virtual_mem"]
  C -->|"yes"| E["candidate"]
  D --> E

  E --> F["map chunks<br/>physical_mem + map(read_write)"]
  F --> G{"all mapped?"}
  G -->|"no"| H["rollback mappings<br/>return nullptr"]
  G -->|"yes"| I["split mapped / remaining<br/>merge neighbours"]
  I --> J["insert into free set<br/>reserved_bytes += mapped"]
```

Release:

```mermaid
flowchart TD
  A["unmap_block(block)"] --> B["align inward to chunk boundaries"]
  B --> C["unmap each full chunk"]
  C --> D["physical_mem reset -> VRAM freed"]
  D --> E["split before/after ranges"]
  E --> F["merge with unmapped neighbours"]
  F --> G["move block to pool.m_unmapped"]
  G --> H["reserved_bytes -= unmapped"]
```

---

## 12. Memory-space dispatch

```
allocate
├─ k_device
│    ├─ payload = SyclBlock*
│    ├─ traced in stats and snapshot
│    └─ free via block/event machinery
├─ k_host_pinned
│    ├─ SyclHostCache, 512-aligned, bit_ceil buckets
│    ├─ record_stream per queue
│    └─ free after barriers complete
└─ k_unified
     ├─ sycl::aligned_alloc_shared
     ├─ no cache, no events
     └─ free immediately
```

Deallocate reads `payload` first, then probes host cache, then unified. An IPC-opened pointer matches none of these and needs `close_memory`.

---

## 13. Invariants the design relies on

1. A block in `m_blocks` is free, mapped, and has zero pending events and zero stream uses.
2. Free blocks are per-queue: `take_best_fit` never returns a block from another queue.
3. Splits keep address order; merges only join adjacent blocks with the same `mapped` state.
4. `requested_size` is preserved across splits and merges for stats and snapshots.
5. Device pointers carry their `SyclBlock*` in `payload`; address lookup is only for queries, not free.
6. `reserved_bytes` counts mapped segments, not VA reservation.
7. Reuse after `record_stream` requires a completed barrier on every recorded queue.

---

## 14. Known dead or dangerous paths

| Path | Status |
|---|---|
| `SyclAllocator::setCapturing` / `m_active_captures` | Never called; capture deferral unreachable |
| `m_deferred_blocks` | Only filled by the unreachable capture path |
| `m_peers` | Written, never read |
| `SyclAllocatorTrace::m_enabled` / `m_max_entries` | No ABI slot sets them; snapshot trace always empty |
| `SyclMemPool::setNoSplit` | No ABI slot; pool-level no-split always false |
| `SyclMemPool::setRawAllocator` | No ABI slot; custom raw allocation unreachable |
| `SyclPluggableAllocator` | Compiled and exported, never registered |
| `create_mem_pool_internal` on an existing pool | Increments use count but does not bind `out_pool` |
| `destroy_mem_pool_internal` | Ignores `use_count` |
| `owns_pointer` | Misses unified and IPC-opened pointers |
| Allocator `release()` | Deletes live `SyclBlock` metadata without freeing their segments |
