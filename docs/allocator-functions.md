# `SyclAllocator` — all functions and flow diagrams

Source: `docs/aten_xpu/extern/stream_executor/allocator/allocator.cppm`
Companions: `docs/stream-executor-reference.md`, `docs/expandable-flow.md`, `docs/allocator-flow.md`

There are **64 function entries** on `SyclAllocator` (including constructors/destructors and one deleted copy/move row). Every one is listed below and appears in at least one diagram.

---

## 1. Function index (by group)

| # | Function | Kind |
|---:|---|---|
| 1 | `SyclAllocator(const SyclOpsTable&)` | ctor |
| 2 | `~SyclAllocator()` | dtor |
| 3 | copy/move ctor/assign | deleted |
| 4 | `bind` | internal |
| 5 | `release` | internal |
| 6 | `destroy` | override |
| 7 | `allocate` | override |
| 8 | `deallocate` | override |
| 9 | `record_stream` | override |
| 10 | `owns_pointer` | override |
| 11 | `get_base_allocation` | override |
| 12 | `empty_cache` | override |
| 13 | `set_memory_fraction` | override |
| 14 | `get_memory_fraction` | override |
| 15 | `set_option` | override |
| 16 | `get_option` | override |
| 17 | `get_stats` | override |
| 18 | `reset_accumulated_stats` | override |
| 19 | `reset_peak_stats` | override |
| 20 | `get_snapshot` | override |
| 21 | `generate_pool_id` | override |
| 22 | `create_mem_pool_internal` | override |
| 23 | `destroy_mem_pool_internal` | override |
| 24 | `enable_peer_access` | override |
| 25 | `export_memory` | override |
| 26 | `open_memory` | override |
| 27 | `close_memory` | override |
| 28 | `setCapturing` | internal |
| 29 | `getTrace` | internal |
| 30 | `getDeviceIndex` | internal |
| 31 | `resolve_queue` | private |
| 32 | `find_pool` | private |
| 33 | `select_pool` | private |
| 34 | `malloc` | private |
| 35 | `take_free_block` | private |
| 36 | `try_mem_pool_fallback` | private |
| 37 | `allocate_segment` | private |
| 38 | `allocate_primitive` | private |
| 39 | `free_primitive` | private |
| 40 | `allocate_expandable` | private |
| 41 | `find_expandable_block` | private |
| 42 | `map_block` | private |
| 43 | `unmap_block` | private |
| 44 | `should_split` | private |
| 45 | `carve_block` | private |
| 46 | `free` | private |
| 47 | `free_block` | private |
| 48 | `try_merge` | private |
| 49 | `insert_events` | private |
| 50 | `insert_deferred_events` | private |
| 51 | `process_events` | private |
| 52 | `synchronize_and_free_events` | private |
| 53 | `release_block` | private |
| 54 | `release_blocks` | private |
| 55 | `release_cached_blocks` | private |
| 56 | `garbage_collect` | private |
| 57 | `for_each_block` | private template |
| 58 | `find_allocated_block` | private |
| 59 | `largest_free_block` | private |
| 60 | `round_size` | private |
| 61 | `round_up_power2_division` | private |
| 62 | `segment_size_for` | private |
| 63 | `same_pool` | private |
| 64 | `out_of_memory_message` | private |

### State used by these functions

```cpp
SyclAllocator
├─ m_status, m_context, m_device, m_device_index, m_device_total
├─ m_default_queue (optional)
├─ m_enable_peer, m_peers
├─ m_small_blocks, m_large_blocks        // SyclBlockPool
├─ m_allocated                           // map<byte*, SyclBlock*> live blocks
├─ m_unified                            // set<void*>
├─ m_deferred_blocks                    // capture deferral (unused today)
├─ m_events                             // map<queue*, deque<pair<event, SyclBlock*>>>
├─ m_registered_pools                   // vector<reference_wrapper<SyclMemPool>>
├─ m_expandable_segments                // vector<unique_ptr<SyclExpandableSegment>>
├─ m_scratch_blocks                     // iteration scratch
├─ m_host_cache, m_ipc_memory
├─ m_stats, m_trace, m_snapshot
└─ fraction, GC, split, rounding, pool-sequence options
```

---

## 2. Detailed function behavior

### A. Lifecycle and binding

| Function | Behavior |
|---|---|
| `SyclAllocator(ops)` | Passes buffer/mem-pool/status/stream ops to the builder base; creates status, default small/large `SyclBlockPool`s; adds a trace tracker forwarding allocator actions to `SyclProfileCollector::recordMemory`. |
| `~SyclAllocator()` | Calls `release()`. |
| copy/move ctor/assign | Deleted. |
| `bind(context, device, device_index, enable_peer)` | Stores context/device/index/peer callback; creates `m_default_queue` (`sycl::queue(context, device, in_order)`), `m_host_cache`, `m_ipc_memory`; reads `global_mem_size` into `m_device_total`. Called by executor `create_allocator_internal`. |
| `release()` | If no default queue, returns. Else waits pending events, releases default small/large block pools, deletes `SyclBlock` objects listed in `m_allocated` (metadata only, VRAM not freed), clears maps/pools, resets host cache, IPC helper and default queue. Called by `destroy_allocator_internal`/destructor. |
| `destroy()` | `delete this`. Registry `destroy` slot. |

### B. Public allocation / ownership API

| Function | Behavior |
|---|---|
| `allocate(size, space, stream, out, status)` | Clears out handle and sets `size`. Sets opaque by branch: `k_host_pinned` → host cache allocate; `k_unified` → `sycl::aligned_alloc_shared(512, ...)` + `m_unified.insert`; otherwise → `malloc(size, stream)`, setting `opaque = block.pointer`, `payload = block`. If opaque is null: records OOM stat/trace, fails `k_resource_exhausted` with `out_of_memory_message(size)`. Catches `sycl::exception` into `fail_from`. |
| `deallocate(memory)` | Null-safe. If `payload != 0` → `free(block)`. Else tries `m_host_cache->deallocate(opaque)`; if false and `m_unified.erase(opaque)` nonzero → `sycl::free(opaque, context)`. Clears opaque/payload. IPC-opened pointers match nothing (use `close_memory`). |
| `record_stream(memory, stream, status)` | Resolves stream queue. If payload 0 → `m_host_cache->record_stream(opaque, queue)`. Else if `block.getQueue() != queue` → `block.addStreamUse(queue)`. |
| `owns_pointer(pointer, out_owns)` | True if `find_allocated_block(pointer)` or `m_host_cache->owns(pointer)`; misses unified and IPC pointers. |
| `get_base_allocation(pointer, out_base, out_size, status)` | Finds live block; fails `k_not_found` if absent. Walks `previous` to head; returns head pointer and sum of `size` along the whole chain (including unmapped blocks). |

### C. Cache, config, stats, snapshots, misc getters

| Function | Behavior |
|---|---|
| `empty_cache(status)` | `release_cached_blocks(nullopt)` then `m_host_cache->empty_cache()`; catches `sycl::exception` into status. |
| `set_memory_fraction(fraction, status)` | Validates `[0,1]`; usable factor 0.94 integrated / 0.98 otherwise; stores fraction and `m_allowed_maximum = fraction * usable * device_total`; sets `m_has_fraction = true`; passes limit to stats. |
| `get_memory_fraction(out)` | Returns `m_memory_fraction`. |
| `set_option(option, value, status)` | Sets `k_expandable_segments`, `k_no_split`, `k_use_on_oom`, `k_max_split_size` (`<=0` → `SIZE_MAX`), `k_garbage_collection_threshold` (`value/100`), `k_round_up_power2_divisions` (`max(value,0)`). Unknown → `k_invalid_argument`. |
| `get_option(option, out, status)` | Reverse mapping; `SIZE_MAX` max_split reports `-1`; GC threshold multiplied by 100 as integer. Unknown → `k_invalid_argument`. |
| `get_stats(out_stats, out_success)` | `m_stats.fill(*out_stats, largest_free_block())`; `out_success = true`. |
| `reset_accumulated_stats()` | `m_stats.reset_accumulated()`. |
| `reset_peak_stats()` | `m_stats.reset_peak()`. |
| `get_snapshot(pool_filter, out_buffer, status)` | `snapshot.begin(device_index)`; `for_each_block(pool_filter, ...)` adds only blocks with `previous == nullptr` as segment heads; records snapshot trace; `snapshot.finish(trace)` JSON into `out_buffer`; catches `std::exception` as `k_internal`. |
| `generate_pool_id(out)` | Writes `{0, ++m_pool_sequence}`. |
| `setCapturing(bool)` | Adjusts `m_active_captures` by ±1; at zero calls `insert_deferred_events()`. Not called by current code. |
| `getTrace()` | Returns `m_trace` reference. |
| `getDeviceIndex()` | Returns `m_device_index`. |

### D. Custom pools, peer access, IPC

| Function | Behavior |
|---|---|
| `create_mem_pool_internal(pool_id, is_user_created, out_pool, status)` | Chooses id: explicit `pool_id`, generated `{0, ++m_pool_sequence}` for user pool, or `{++m_graph_pool_sequence, 0}` for graph pool. If an id already exists (`find_pool`), increments its use count and returns **without binding `out_pool`**. Else `SyclMemPool::bind(id, is_user_created)` and registers reference in `m_registered_pools`. |
| `destroy_mem_pool_internal(pool)` | Calls `release_cached_blocks(pool.getPoolId())` (catching errors), then erases that pool reference from `m_registered_pools`. Does not check `use_count`. |
| `enable_peer_access(peer_device_index, status)` | If no peer callback or callback returns false → fails `k_failed_precondition`; else inserts peer into `m_peers`. |
| `export_memory(memory, out_handle, status)` | Requires payload nonzero (`k_invalid_argument`) and non-expandable block (`k_unimplemented`). Walks to segment head; calls `m_ipc_memory->export_handle(head.pointer, block.pointer - head.pointer, block.size, *out_handle)`. Catches `std::exception` → `k_internal`. |
| `open_memory(handle, out_memory, status)` | Clears output; `opaque = m_ipc_memory->open(*handle)`; `size = handle->getAllocationSize()`; catches `std::exception` → `k_internal`. |
| `close_memory(memory, status)` | `m_ipc_memory->close(opaque)`; if false → `k_not_found`; else clears opaque. |
| `find_pool(pool_id)` | Linear scan of `m_registered_pools` using `same_pool`; returns optional reference. |
| `select_pool(size, stream)` | Returns first registered pool whose `matches(stream)` is true, choosing its small/large block pool by `size <= 1 MiB`; else default small/large pool. |
| `try_mem_pool_fallback(queue, size, pool_ref)` | Only if searched pool is default; iterates registered pools with `use_on_oom` (pool or global); calls `take_free_block` on candidate's small/large pool; on success updates `pool_ref` and returns block. |
| `same_pool(left, right)` | Compares both `PoolId` fields. |

### E. Allocation internals

| Function | Behavior |
|---|---|
| `resolve_queue(stream)` | If stream handle `plugin_data == nullptr`, returns `*m_default_queue`; else downcasts `SyclStream` and returns `getNativeQueue()`. |
| `malloc(requested, stream)` | `process_events()` if not capturing; resolve queue; round size; select pool; compute `allocation_size`; `take_free_block`; on miss `allocate_segment`; if still null and not capturing: `try_mem_pool_fallback`, then if still null `release_cached_blocks(nullopt)` + retry `allocate_segment(is_retry=true)`; if null return null; `carve_block`; `garbage_collect`; return block. |
| `round_size(size)` | `<=512` → 512; if `m_round_up_power2_divisions > 1` and `size > 1024` → `round_up_power2_division`; else round up to 512 multiple. |
| `round_up_power2_division(size, divisions)` | Rounds to divisions between powers of two; powers of two unchanged; computes floor, division width from `bit_width(divisions)`, masks then rounds up. |
| `segment_size_for(size)` | `<=1 MiB` → 2 MiB; `<10 MiB` → 20 MiB; else `2 MiB * ceil(size / 2 MiB)`. Used for normal segment size and fraction gate `allocation_size`. |
| `take_free_block(pool, queue, size)` | `pool.take_best_fit(queue, size, m_use_expandable)`; if null null. Rejects candidate when `(size < max_split_size and block.size >= max_split_size)` or `(size >= max_split_size and block.size >= size + k_large_buffer)`; on reject reinserts into `m_blocks` and returns null; else returns block. |
| `allocate_segment(pool, queue, size, allocation_size, is_retry)` | Records retry stat if retry. Fraction gate: if `has_fraction` and `reserved_bytes + allocation_size > allowed_maximum` → null. If expandable and default pool → `allocate_expandable`; if block non-null `pool.addAllocation()`; return. Else `allocate_primitive`; null → null; `pool.addAllocation`; `new SyclBlock(queue, allocation_size, pool, pointer)`; stats segment + reserved; trace segment_alloc. |
| `allocate_primitive(pool, size)` | If pool owner has registered raw allocate → call it; else `sycl::aligned_alloc_device(512, size, device, context)`. |
| `free_primitive(pool, pointer)` | If owner registered raw deallocate → call it; else `sycl::free(pointer, context)`. |
| `allocate_expandable(pool, queue, size)` | `find_expandable_block`; if candidate unmapped → `map_block(candidate, min(candidate.size, size))` (fail → null). While `candidate.size < size`: map next with remaining size (fail/null next → null); advance. Erase final candidate from `m_blocks`; return candidate. |
| `find_expandable_block(pool, queue, size)` | Search `pool.m_unmapped` from key `{queue, 0}` for same queue. For each: candidate = that block, or its `previous` if previous is free. Sum contiguous free blocks along `next` while `available < size`. If enough → return candidate. Else create new `SyclExpandableSegment(context, device, small?2 MiB:20 MiB)` in `m_expandable_segments`; new unmapped block covering segment size at `segment.getPointer()`; insert into `m_unmapped`; return it. |
| `map_block(block, size)` | `segment.map({pointer, size})`; empty → false. Erase from `m_unmapped`; set mapped true. If mapped span smaller than block: create unmapped remainder block at `pointer+mapped.size` with segment pointer, splice after block, insert into `m_unmapped`, shrink block. `try_merge` with prev/next; insert block into `m_blocks`; stats `reserved_bytes += mapped.size`; trace segment_map; true. |
| `unmap_block(block)` | `segment.unmap({pointer, size})`; empty → return. Erase from `m_blocks`. Split mapped `before`/`after` pieces from returned unmapped span into new blocks, splice, insert into `m_blocks`. Set block to unmapped span, mapped=false. `try_merge` with prev/next; insert block into `m_unmapped`; `pool.remove_allocation`; stats `reserved_bytes -= unmapped.size`; trace segment_unmap. |
| `should_split(block, size)` | If global `m_no_split` false; if non-default pool with matching registered `no_split` false. `remaining = block.size - size`. If small pool or expandable: `remaining >= 512`; else (large non-expandable): `size < max_split_size && remaining > 1 MiB`. |
| `carve_block(found, size, requested)` | If `should_split`: `remaining = &found`; new `block` at found pointer and `size`; copy expandable segment; splice before remaining; shift remaining pointer by `size`, shrink its size; insert remaining into `m_blocks`; update split stats for non-expandable. Mark `block` allocated, set requested size, insert into `m_allocated`, update allocation/active/requested stats, trace. Return `block` (which is `found` if not split). |
| `out_of_memory_message(size)` | Formats allocated bytes, reserved-but-unallocated (reserved minus allocated), device total and requested size. |

### F. Freeing, events, release internals

| Function | Behavior |
|---|---|
| `free(block)` | Marks block unallocated, erases from `m_allocated`, decrements allocation stats, traces `free_requested`. If no stream uses → `free_block`. Else if capture active → `m_deferred_blocks.insert`. Else → `insert_events(block)`. |
| `free_block(block)` | `try_merge` with previous and next. Inserts merged block into `pool.m_blocks`. Updates inactive-split stats (non-expandable); decrements active/active_bytes/requested_bytes. Traces `free_completed`. |
| `try_merge(target, source, pool)` | Requires source non-null, `source.is_free()`, equal `m_mapped`. Links target to absorb source (before or after). Adds source size, erases source from `m_blocks` or `m_unmapped` by mapped state, deletes source; returns absorbed size. |
| `insert_events(block)` | Moves stream uses out, clears set; for each queue increments `event_count` and appends `{queue.ext_oneapi_submit_barrier(), &block}` to `m_events[queue]`. |
| `insert_deferred_events()` | Calls `insert_events` for every block in `m_deferred_blocks`, then clears it. Capture path is unreachable today. |
| `process_events()` | Calls `insert_deferred_events`; per queue deque: while front event status is complete, decrement `block.event_count`; if zero call `free_block`; pop front. Erases empty queue entries. Called from `malloc`. |
| `synchronize_and_free_events(pool_id)` | Calls `insert_deferred_events`; for every pending event (skipping pools not matching optional filter), `event.wait()`, decrement count, `free_block` at zero; erases completed entries (count zero) and empty queues. Called by `release_cached_blocks`. |
| `release_block(block)` | Normal whole-segment release: trace segment_free; `free_primitive` (`sycl::free` or raw dealloc); `pool.remove_allocation`; erase from `m_blocks`; decrement segment and reserved bytes; `delete &block`. |
| `release_blocks(pool)` | Collects from `pool.getBlocks()` blocks that are expandable or unsplit (`!is_split()`); then for each: expandable → `unmap_block`; else → `release_block`. |
| `release_cached_blocks(pool_id)` | `synchronize_and_free_events(pool_id)`; waits `m_default_queue`; if null/default filter → `release_blocks(m_large_blocks)`, `release_blocks(m_small_blocks)`; then for each registered pool matching filter (or any if null) with `use_count == 0` → release its small/large pools. |
| `garbage_collect()` | No-op unless `has_fraction` and threshold > 0. Threshold bytes = threshold * allowed_maximum. Scans default large/small free sets; while reserved bytes above threshold, releases unsplit non-expandable blocks via `release_block`. Skips expandable. |
| `for_each_block(pool_filter, visitor)` | Visits blocks in default small/large free sets when filter null; registered pool free sets matching filter (or all when null); finally all `m_allocated` live blocks matching owner/filter. Does not walk `m_unmapped`. |
| `find_allocated_block(pointer)` | `m_allocated.upper_bound(address)`, step back, check pointer inside block range; returns block or null. |
| `largest_free_block()` | Max size across default `m_small_blocks` and `m_large_blocks` free sets only. |

---

## 3. Flow diagrams

### 3.0 Construction, bind, destroy, release

```mermaid
flowchart TD
    CT["SyclAllocator(ops) constructor"] --> CT1["builder base ops<br/>status helper<br/>default m_small_blocks and m_large_blocks<br/>trace tracker to profile collector memory records"]
    CT1 --> READY["allocator object exists"]
    EX["executor.create_allocator_internal"] --> B["bind(context, device, device_index, enable_peer)<br/>store fields; create m_default_queue<br/>m_host_cache = new SyclHostCache<br/>m_ipc_memory = new SyclIpcMemory<br/>read device_total = global_mem_size"]
    B --> READY2["allocator ready for allocate"]
    READY --> READY2
    DEST["executor.destroy_allocator_internal"] --> REL["release():<br/>if no default_queue return<br/>synchronize_and_free_events(nullopt)<br/>release_blocks(small), release_blocks(large)<br/>delete blocks listed in m_allocated<br/>clear pools/map/registered pools<br/>reset host_cache, ipc_memory, default_queue"]
    REL --> DTR["~SyclAllocator()"]
    DTR --> REL2["release() called again<br/>default_queue empty -> returns"]
    DS["destroy() slot"] --> DEL["delete this<br/>runs destructor"]
    DEL --> DTR
    CP["copy/move ctor/assign"] --> DELD["deleted (compile error)"]
    READY2 --> REL
```

### 3.1 Allocation flow (public allocate → block)

```mermaid
flowchart TD
    A["allocate(size, space, stream, out, status)"] --> B{"space"}
    B -->|"k_host_pinned"| HC["m_host_cache->allocate(size)"]
    B -->|"k_unified"| UN["sycl::aligned_alloc_shared<br/>m_unified.insert"]
    B -->|"else (device)"| M["malloc(size, stream)"]
    HC --> OV
    UN --> OV
    OV{"out.opaque null?"}
    OV -->|"yes"| OOM["stats OOM + trace out_of_memory<br/>fail resource_exhausted<br/>out_of_memory_message(size)"]
    OV -->|"no"| RET
    M --> M0["if not capturing: process_events()<br/>queue = resolve_queue(stream)<br/>size = round_size(requested)<br/>pool = select_pool(size, stream)<br/>allocation_size = segment_size_for(size)"]
    M0 --> T["take_free_block(pool, queue, size)"]
    T --> H{"block?"}
    H -->|"yes"| C["carve_block(*block, size, requested)"]
    H -->|"no"| SEG["allocate_segment(pool, queue, size, allocation_size, false)"]
    SEG --> FR{"fraction gate failed?"}
    FR -->|"yes"| NULL
    FR -->|"no"| EX{"expandable and default pool?"}
    EX -->|"yes"| AP["allocate_expandable(pool, queue, size):<br/>find_expandable_block, map_block loops"]
    EX -->|"no"| PR["allocate_primitive(pool, allocation_size)<br/>new SyclBlock + segment stats + trace"]
    AP --> SR{"block?"}
    PR --> SR
    SR -->|"yes"| C
    SR -->|"no"| FB["try_mem_pool_fallback(pool, queue, size)"]
    FB --> FBK{"block?"}
    FBK -->|"yes"| C
    FBK -->|"no"| RC["release_cached_blocks(nullopt)<br/>(see 3.3)"]
    RC --> RT["allocate_segment(..., is_retry=true)"]
    RT --> RTK{"block?"}
    RTK -->|"yes"| C
    RTK -->|"no"| NULL["malloc returns nullptr"]
    C --> GC["garbage_collect()<br/>usually no-op for expandable"]
    GC --> RB["return block to allocate()"]
    RB --> RET["out.opaque = block.pointer<br/>out.payload = block pointer<br/>out.size = requested"]
    NULL --> OOM
```

Detailed expansion of `allocate_segment` and `map_block`:

```mermaid
flowchart TD
    AS["allocate_segment(pool, queue, size, allocation_size, is_retry)"] --> R0["if is_retry: stats.record_alloc_retry()"]
    R0 --> F0{"has_fraction and<br/>reserved + allocation_size greater than allowed_maximum?"}
    F0 -->|"yes"| N0["return nullptr"]
    F0 -->|"no"| EX0{"m_use_expandable and pool.is_default()?"}
    EX0 -->|"no"| P0["pointer = allocate_primitive(pool, allocation_size)"]
    P0 --> P1{"pointer null?"}
    P1 -->|"yes"| N0
    P1 -->|"no"| P2["pool.addAllocation()<br/>new SyclBlock(queue, allocation_size, pool, pointer)<br/>stats segment + reserved; trace segment_alloc<br/>return block"]
    EX0 -->|"yes"| AE["allocate_expandable(pool, queue, size)"]
    AE --> F1["candidate = find_expandable_block(pool, queue, size)"]
    F1 --> F2["if unmapped: map_block(candidate, min(candidate.size, size))<br/>failure returns nullptr"]
    F2 --> F3{"candidate.size < size?"}
    F3 -->|"yes"| F4["next = candidate.next<br/>map_block(next, min(size - candidate.size, next.size))<br/>null/fail returns nullptr; candidate = next"]
    F4 --> F3
    F3 -->|"no"| F5["pool.m_blocks.erase(candidate)<br/>return candidate"]
    F1 --> F6{"found or created?"}
    F6 -->|"m_unmapped block enough"| F7["return existing candidate"]
    F6 -->|"none"| F8["new SyclExpandableSegment(2/20 MiB chunk)<br/>reserve_virtual_mem(1.125 x device_total)<br/>new unmapped block in m_unmapped<br/>return it"]
    F7 --> F2
    F8 --> F2
    F5 --> F9["back in allocate_segment:<br/>if block non-null pool.addAllocation(); return block"]
```

```mermaid
flowchart TD
    MB["map_block(block, requested_range)"] --> M1["mapped = segment.map({pointer, requested_range})<br/>chunk indices: begin=floor, end=ceil<br/>per chunk: physical_mem emplace + map(read_write)"]
    M1 --> M2{"mapped empty?"}
    M2 -->|"yes"| MF["return false (rollback done in segment.map)"]
    M2 -->|"no"| M3["pool.m_unmapped.erase(block)<br/>block.mapped = true"]
    M3 --> M4{"mapped.size < block.size?"}
    M4 -->|"yes"| M5["remaining = new unmapped block at pointer+mapped.size<br/>insert into pool.m_unmapped<br/>splice after block; block.size = mapped.size"]
    M4 -->|"no"| M6
    M5 --> M6["try_merge(block, previous)<br/>try_merge(block, next)<br/>pool.m_blocks.insert(block)<br/>stats reserved += mapped.size<br/>trace segment_map"]
    M6 --> MT["return true"]
```

### 3.2 Free, stream barriers and reuse

```mermaid
flowchart TD
    A["deallocate(memory)"] --> B{"payload"}
    B -->|"0"| C["host_cache->deallocate or m_unified.erase"]
    C --> C1["host cache: delayed reuse bucket<br/>or unified: sycl::free<br/>or IPC/unknown: no-op"]
    B -->|"non-zero"| F["free(block): allocated=false<br/>m_allocated.erase; stats; trace free_requested"]
    F --> G{"m_stream_uses empty?"}
    G -->|"yes"| FB["free_block(block):<br/>try_merge with previous and next;<br/>insert into pool.m_blocks;<br/>stats active/active_bytes/requested"]
    G -->|"no"| CAP{"m_active_captures > 0?"}
    CAP -->|"yes"| DEF["m_deferred_blocks.insert(block)"]
    CAP -->|"no"| IE["insert_events(block):<br/>for each stream-use queue:<br/>event_count++; m_events[queue].push(barrier, block)"]
    DEF --> IDE["insert_deferred_events()<br/>(called by process_events and synchronize)"]
    IDE --> IE
    IE --> PE["next malloc: process_events()<br/>or empty_cache: synchronize_and_free_events()"]
    PE --> PC{"event complete?"}
    PC -->|"no"| WAIT["block not in free list yet"]
    PC -->|"yes"| DEC["event_count--; if zero free_block(block)"]
    DEC --> FB
    SFE["synchronize_and_free_events(pool_id)"] --> W["event.wait() pending barriers<br/>event_count--; at zero free_block()<br/>erase done entries"]
    W --> FB
    RS["record_stream(memory, stream)"] --> RP{"payload"}
    RP -->|"0"| RH["m_host_cache->record_stream(opaque, queue)"]
    RP -->|"non-zero"| RB["if block.queue != stream.queue:<br/>block.addStreamUse(queue)"]
    T["try_merge(target, source, pool)"] --> T1["source null / not free / mapped differs? return 0"]
    T1 --> T2["absorb source link, size += source.size<br/>erase source from m_blocks or m_unmapped<br/>delete source; return size"]
```

### 3.3 Clear-cache / release / unmap / release-block

```mermaid
flowchart TD
    A["empty_cache(status)"] --> B["release_cached_blocks(nullopt)"]
    B --> C["synchronize_and_free_events(pool_id):<br/>insert_deferred_events; wait pending events;<br/>event_count--; at zero free_block()"]
    C --> C1["m_default_queue.wait_and_throw()"]
    C1 --> D{"pool_id null/default?"}
    D -->|"yes"| E["release_blocks(m_large_blocks)<br/>release_blocks(m_small_blocks)"]
    D -->|"no"| SKIP["skip default pools"]
    E --> F["for each block in pool.m_blocks:<br/>collect if expandable != nullptr<br/>or !block.is_split()"]
    F --> G{"block.expandable != nullptr?"}
    G -->|"yes"| UM["unmap_block(*block)"]
    G -->|"no"| RB["release_block(*block)"]
    UM --> U1["segment.unmap({pointer, size})<br/>begin=ceil(left/S), end=floor(right/S)"]
    U1 --> U2{"whole chunks covered?"}
    U2 -->|"no"| U3["return; unchanged"]
    U2 -->|"yes"| U4["per chunk: experimental::unmap + m_handles[i].reset<br/>(VRAM returned)"]
    U4 --> U5["erase block from m_blocks<br/>split mapped before/after edges -> m_blocks<br/>block.mapped=false<br/>try_merge same mapped; insert m_unmapped<br/>pool.remove_allocation<br/>stats reserved -= unmapped size; trace"]
    RB --> R1["free_primitive: sycl::free(pointer, context)<br/>pool.remove_allocation; erase block<br/>stats segment/reserved; delete block"]
    C1 --> REG["for registered pools matching filter or any:<br/>if pool.use_count == 0 release their small/large pools"]
    REG --> E
    A --> HC["m_host_cache->empty_cache()"]
    B -.->|"called from malloc OOM retry and release too"| B
```

`garbage_collect` (called after every `malloc` success):

```mermaid
flowchart TD
    GC["garbage_collect()"] --> G0{"m_has_fraction and<br/>m_garbage_collection_threshold > 0?"}
    G0 -->|"no"| GX["return"]
    G0 -->|"yes"| G1["threshold = gc_threshold * m_allowed_maximum"]
    G1 --> G2["for pool in {m_large_blocks, m_small_blocks}:<br/>copy free blocks to m_scratch_blocks"]
    G2 --> G3["for each block: if reserved <= threshold return"]
    G3 --> G4["if !block.is_split and block.expandable == nullptr:<br/>release_block(*block)"]
    G4 --> G3
```

`release()` (executor destroy):

```mermaid
flowchart TD
    R["release()"] --> R0{"m_default_queue exists?"}
    R0 -->|"no"| RX["return"]
    R0 -->|"yes"| R1["synchronize_and_free_events(nullopt)"]
    R1 --> R2["release_blocks(m_small_blocks)<br/>release_blocks(m_large_blocks)"]
    R2 --> R3["for each [ptr, block] in m_allocated:<br/>delete block (metadata only)"]
    R3 --> R4["clear m_allocated and m_registered_pools<br/>m_host_cache.reset(); m_ipc_memory.reset()<br/>m_default_queue.reset()"]
```

### 3.4 Pools, routing, peer access, IPC

```mermaid
flowchart TD
    G["generate_pool_id(out)"] --> G1["out = {0, ++m_pool_sequence}"]
    C["create_mem_pool_internal(pool_id, is_user_created, out_pool, status)"] --> C0["assigned = given id, or generated user id,<br/>or graph id {++m_graph_pool_sequence, 0}"]
    C0 --> C1{"find_pool(assigned) exists?"}
    C1 -->|"yes"| C2["increment_use(); return<br/>(out_pool handle not bound)"]
    C1 -->|"no"| C3["SyclMemPool.bind(assigned, flag)<br/>m_registered_pools.emplace_back(pool)"]
    D["destroy_mem_pool_internal(pool)"] --> D1["release_cached_blocks(pool.getPoolId())"]
    D1 --> D2["erase pool reference from m_registered_pools"]
    S["select_pool(size, stream)"] --> S0["iterate m_registered_pools:<br/>if pool.matches(stream)"]
    S0 --> S1{"match found?"}
    S1 -->|"yes"| S2["pool.getSmallBlocks if size<=1 MiB<br/>else pool.getLargeBlocks"]
    S1 -->|"no"| S3["default m_small_blocks if size<=1 MiB<br/>else m_large_blocks"]
    FB["try_mem_pool_fallback(queue, size, pool_ref)"] --> FB0["if !pool_ref->is_default(): return nullptr"]
    FB0 --> FB1["for each registered pool with use_on_oom:<br/>take_free_block(candidate small/large, queue, size)"]
    FB1 --> FB2{"block?"}
    FB2 -->|"yes"| FB3["pool_ref = candidate pool<br/>return block"]
    FB2 -->|"no"| FB4["return nullptr"]
    P["enable_peer_access(peer, status)"] --> P0["m_enable_peer(m_device_index, peer)<br/>true -> m_peers.insert(peer)<br/>false -> fail k_failed_precondition"]
    E["export_memory(memory, out_handle, status)"] --> E0["payload zero -> fail invalid_argument<br/>expandable -> fail unimplemented<br/>walk previous to head"]
    E0 --> E1["m_ipc_memory->export_handle(head.ptr, offset, block.size)"]
    O["open_memory(handle, out_memory, status)"] --> O1["m_ipc_memory->open(*handle)<br/>out.opaque = ptr; out.size = handle.allocation_size"]
    X["close_memory(memory, status)"] --> X1["m_ipc_memory->close(opaque)<br/>false -> fail not_found; clear opaque"]
    FP["find_pool(id)"] -.-> S0
    FP -.-> C1
    D1 -.-> SP["same_pool(left, right)<br/>compares both PoolId fields"]
    SP -.-> C1
    SP -.-> S0
```

### 3.5 Query / utility / stats / snapshot functions

```mermaid
flowchart LR
    AA["get_stats(out_stats, ok)"] --> LFB["largest_free_block()<br/>max size in default m_blocks sets"]
    AA --> FILL["m_stats.fill(out_stats, largest)"]
    GS["get_snapshot(pool_filter, buffer, status)"] --> FEB["for_each_block(pool_filter, visitor)<br/>default free sets + registered free sets + m_allocated"]
    FEB --> SNA["snapshot.begin(device)<br/>add_segment(head blocks with previous null)<br/>snapshot.finish(trace); assign buffer"]
    RA["reset_accumulated_stats()"] --> MRA["m_stats.reset_accumulated()"]
    RP["reset_peak_stats()"] --> MRP["m_stats.reset_peak()"]

    OP["owns_pointer(ptr, out)"] --> FAB["find_allocated_block(ptr)<br/>upper_bound in m_allocated + range check"]
    OP --> HCO["m_host_cache->owns(ptr)"]
    GB["get_base_allocation(ptr, base, size, status)"] --> FAB
    FAB --> GBW["walk previous to head; sum size along next chain"]
    FAB -.-> FOR["for_each_block(pool_filter, visitor)"]

    MF["set_memory_fraction(frac, status)"] --> FREQ["get_memory_fraction(out)"]
    MF --> MALLOW["allowed_maximum = frac * 0.94/0.98 * device_total<br/>m_stats.setBytesLimit(allowed)"]
    SO["set_option(opt, value, status)"] --> GO["get_option(opt, out, status)"]
    SO --> OPT["expandable / no_split / use_on_oom / max_split_size /<br/>gc_threshold / power2_divisions"]
    RZ["round_size(size)"] --> RP2["round_up_power2_division(size, divisions)"]
    RZ -.-> SEGS["malloc / allocate_segment"]
    SZ["segment_size_for(size)"] --> SEGS
    OOM["out_of_memory_message(size)"] -.-> ALLOC["allocate() failure path"]
    SC["setCapturing(bool)"] --> AIR["m_active_captures +=/-=1<br/>at 0: insert_deferred_events()"]
    GT["getTrace()"] --> TRC["m_trace"]
    GD["getDeviceIndex()"] --> IDX["m_device_index"]
```

### 3.6 Query/free helper snippet: `for_each_block`

```mermaid
flowchart TD
    FE["for_each_block(pool_filter, visitor)"] --> FE1["if pool_filter == nullptr:<br/>visit m_small_blocks.m_blocks and m_large_blocks.m_blocks"]
    FE1 --> FE2["for each registered pool:<br/>if filter null or same_pool(pool.id, filter):<br/>visit pool small/large free sets"]
    FE2 --> FE3["for each [ptr, block] in m_allocated:<br/>if filter null or same_pool(block.pool.owner, filter):<br/>visit block"]
```

---

## 4. Diagram coverage checklist

| Functions | Diagram |
|---|---|
| `allocate`, `malloc`, `process_events`, `resolve_queue`, `round_size`, `select_pool`, `segment_size_for`, `take_free_block`, `allocate_segment`, `allocate_expandable`, `allocate_primitive`, `find_expandable_block`, `map_block`, `try_merge`, `should_split`, `carve_block`, `garbage_collect`, `try_mem_pool_fallback`, `release_cached_blocks`, `out_of_memory_message` | 3.1 allocate, 3.3 GC |
| `deallocate`, `record_stream`, `free`, `free_block`, `insert_events`, `insert_deferred_events`, `process_events`, `synchronize_and_free_events`, `try_merge` | 3.2 free/events |
| `empty_cache`, `release`, `release_cached_blocks`, `release_blocks`, `unmap_block`, `release_block`, `free_primitive`, `garbage_collect` | 3.3 clear cache/release |
| `generate_pool_id`, `create_mem_pool_internal`, `destroy_mem_pool_internal`, `find_pool`, `select_pool`, `try_mem_pool_fallback`, `enable_peer_access`, `export_memory`, `open_memory`, `close_memory`, `same_pool` | 3.4 pools/IPC |
| `SyclAllocator`, `~SyclAllocator`, `bind`, `destroy`, deleted copy/move | 3.0 lifecycle, 3.3 release |
| `get_stats`, `get_snapshot`, `for_each_block`, `reset_accumulated_stats`, `reset_peak_stats`, `owns_pointer`, `find_allocated_block`, `get_base_allocation`, `largest_free_block`, `set_memory_fraction`, `get_memory_fraction`, `set_option`, `get_option`, `round_up_power2_division`, `segment_size_for`, `out_of_memory_message`, `setCapturing`, `getTrace`, `getDeviceIndex` | 3.5 utilities, 3.6 for_each |

## 5. Shortest mental model

- **Create:** `bind` makes context-bound queue/cache/IPC; pools are two `SyclBlockPool`s for default sizes.
- **Allocate:** `allocate` → `malloc` → `select_pool` → `take_free_block` (mapped) or `allocate_segment` → `allocate_expandable` (`find_expandable_block` → `map_block`) / normal `allocate_primitive`; then `carve_block`; stats/trace.
- **Free:** `deallocate` → `free` → if no pending stream use `free_block` → `try_merge` → free list; otherwise `insert_events` and later `process_events`/`synchronize_and_free_events` → `free_block`.
- **Resize/return:** `empty_cache`/`release` → `release_cached_blocks` → `synchronize_and_free_events` + default queue wait → `release_blocks` → `unmap_block` (expandable, chunk-wise + `m_handles[i].reset`) or `release_block` (normal whole segment).
- **Everything else:** pools/IPC/config/stats/snapshot/utilities are indexed above.
