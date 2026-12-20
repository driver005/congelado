# Expandable-segment allocator — flow diagrams (Mermaid source)

Scope: expanded segments only (`m_use_expandable = true`, default small/large pools, `MemorySpace::k_device`). Non-expandable/legacy paths are marked and ignored.

Companion: `docs/allocator-flow.md`, `docs/stream-executor-reference.md`.

---

## 1. Allocate flow

```mermaid
flowchart TD
    A["allocator.allocate(size, k_device, stream, &out, status)"] --> B["SyclAllocator::allocate<br/>out cleared; out.size = requested"]
    B --> C["malloc(requested, stream)"]
    C --> D["if active_captures == 0:<br/>process_events()"]
    D --> E["queue = resolve_queue(stream)<br/>stream native queue, or m_default_queue for null stream"]
    E --> F["size = round_size(requested)<br/>multiple of 512, or power2 option"]
    F --> G["pool = select_pool(size, stream)<br/>small if size at most 1 MiB, else large"]
    G --> H["allocation_size = segment_size_for(size)"]
    H --> I["block = take_free_block(pool, queue, size)"]
    I --> J{"found mapped free block?<br/>same queue, block size at least request,<br/>accepted by max_split_size"}

    J -->|"yes"| CARVE
    J -->|"no"| SEG["allocate_segment(pool, queue, size, allocation_size, is_retry=false)"]

    subgraph SG["allocate_segment: expandable, default pool"]
        S0["fraction gate:<br/>m_has_fraction and<br/>reserved_bytes + allocation_size exceeds m_allowed_maximum"]
        S0 --> S1{"gate failed?"}
        S1 -->|"yes"| SNULL["return nullptr"]
        S1 -->|"no"| S2["candidate = find_expandable_block(pool, queue, size)"]
        S2 --> S3{"unmapped block on same queue<br/>with enough contiguous free space?"}
        S3 -->|"yes"| S4["candidate = existing block<br/>from pool.m_unmapped"]
        S3 -->|"no"| S5["new SyclExpandableSegment(context, device, chunk_size 2 or 20 MiB)<br/>reserve_virtual_mem(1.125 x global_mem_size)<br/>new SyclBlock covering full VA reservation<br/>m_mapped = false, insert into pool.m_unmapped"]
        S4 --> S6
        S5 --> S6["map_block(candidate, range) as needed:<br/>segment.map to physical_mem(chunk) + map(VA, S, read_write)<br/>split mapped block / unmapped remainder<br/>reserved_bytes += mapped size"]
        S6 --> S7{"mapping succeeded?"}
        S7 -->|"no, rolled back"| SNULL
        S7 -->|"yes"| S8["erase candidate from pool.m_blocks<br/>pool.addAllocation()<br/>return candidate"]
    end

    S8 --> SRES{"allocate_segment result"}
    SNULL --> SRES
    SRES -->|"block"| CARVE
    SRES -->|"null"| FB["try_mem_pool_fallback(pool, queue, size)<br/>registered pools with use_on_oom"]
    FB --> FBOK{"block?"}
    FBOK -->|"yes"| CARVE
    FBOK -->|"no"| RC["release_cached_blocks(nullopt)<br/>run Clear Cache flow below"]
    RC --> RT["retry allocate_segment(..., is_retry=true)<br/>stats.record_alloc_retry()"]
    RT --> RTOK{"block?"}
    RTOK -->|"yes"| CARVE
    RTOK -->|"no"| OOM["malloc returns nullptr"]

    CARVE["carve_block(*block, size, requested):<br/>should_split if remaining at least 512<br/>split requested block + mapped free remainder<br/>mark allocated; set requested_size<br/>register in m_allocated<br/>stats allocation/bytes; trace alloc"]
    CARVE --> GC["garbage_collect()<br/>skips expandable blocks"]
    GC --> RET["return block to allocate()"]
    RET --> OUT["out.opaque = block.pointer, out.payload = block pointer<br/>out.size = requested"]
    OOM --> FAIL["out.opaque = nullptr; out.payload = 0<br/>stats OOM; trace OOM<br/>status = k_resource_exhausted"]
```

---

## 2. Clear cache (`empty_cache`) flow

Notes before reading:

- `empty_cache` is explicit. The same `release_cached_blocks` body also runs automatically on `malloc` OOM retry, allocator `release()` and `destroy_mem_pool_internal`, but `m_host_cache->empty_cache()` runs only in this explicit path.
- `synchronize_and_free_events` waits allocator-recorded `record_stream` barriers and the allocator's `m_default_queue`; it does not wait arbitrary user stream queues. Synchronize the producing stream before calling in real workloads.
- VA reservation is **not** released here; only `experimental::unmap` + `m_handles[index].reset()` (VRAM) and moving blocks to `pool.m_unmapped`.

```mermaid
flowchart TD
    A["allocator.empty_cache(status)"] --> B["try"]
    B --> C["release_cached_blocks(nullopt)"]
    C --> D["synchronize_and_free_events(nullopt)"]
    D --> D1["insert_deferred_events()"]
    D1 --> D2["for each queue in m_events:<br/>for each pending event/block pair"]
    D2 --> D3["event.wait()<br/>block.event_count--<br/>if count reaches 0: free_block(block)<br/>merge and insert into pool.m_blocks"]
    D3 --> D4["erase completed event entries and empty queues"]
    D4 --> E["m_default_queue.wait_and_throw()"]
    E --> F["for each pool to release:<br/>m_large_blocks, m_small_blocks,<br/>registered pools with use_count == 0<br/>call release_blocks(pool)"]

    subgraph RB["release_blocks(pool)"]
        R0["for each block in pool.m_blocks<br/>(free mapped blocks)"] --> R1{"block.expandable != nullptr<br/>or !block.is_split()?"}
        R1 -->|"no"| R9["skip: segment still has live neighbours"]
        R1 -->|"yes"| R2{"block.expandable != nullptr?"}
        R2 -->|"no, legacy non-expandable"| R3["release_block(*block)<br/>sycl::free whole segment (ignored here)"]
        R2 -->|"yes"| R4["unmap_block(*block)"]
        R4 --> R5["segment.unmap of block pointer and size<br/>round INWARD to whole chunks"]
        R5 --> R6{"any whole chunk covered?"}
        R6 -->|"no"| R10["return: no state change"]
        R6 -->|"yes"| R7["for each covered chunk:<br/>experimental::unmap(base + index*S, S, context)<br/>m_handles[index].reset()<br/>physical_mem destroyed, VRAM freed"]
        R7 --> R8["pool.m_blocks.erase(block)<br/>split mapped before/after edges into pool.m_blocks<br/>block becomes chunk-aligned unmapped range<br/>m_mapped = false<br/>try_merge with same-mapped free neighbours<br/>pool.m_unmapped.insert(block)<br/>pool.remove_allocation()<br/>reserved_bytes -= unmapped.size<br/>trace segment_unmap"]
    end

    F --> R0
    R8 --> NEXT["next block / next pool"]
    R9 --> NEXT
    R10 --> NEXT
    R3 --> NEXT
    NEXT --> HOST["m_host_cache->empty_cache()<br/>wait/process completed host barriers<br/>free already-free pinned buckets"]
    HOST --> RES["done:<br/>VA reservation unchanged<br/>live blocks untouched<br/>mapped edge fragments stay in m_blocks<br/>free whole chunks now in m_unmapped"]
    HOST -->|"sycl::exception"| ERR["fail_from(status)"]
    C -->|"sycl::exception"| ERR
```

---

## 3. State transitions in one table

| Stage | `pool.m_blocks` | `pool.m_unmapped` | `m_handles[i]` | `reserved_bytes` |
|---|---|---|---|---|
| Segment constructed | — | one block covering full VA reservation | all `nullopt` | 0 |
| `map_block` maps chunks | mapped block(s) | unmapped remainder block | mapped chunks hold `physical_mem` | += mapped size |
| `carve_block` allocates | free mapped remainder stays | unchanged | unchanged | unchanged |
| `deallocate` block free | merged mapped free block inserted | unchanged | unchanged | unchanged |
| `empty_cache` aligned free block | block erased | unmapped block inserted/merged | covered chunks reset to `nullopt` | -= unmapped size |
| Later allocation remaps chunks | mapped block inserted then erased for allocation | remainder | `physical_mem` + `map` for new chunks | += mapped size |
