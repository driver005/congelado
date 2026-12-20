# `SyclAllocator` — functions (short)

Source: `allocator/allocator.cppm` · 64 entries · companion: `docs/stream-executor-reference.md`

## Functions

### Lifecycle

| Function | Does |
|---|---|
| `SyclAllocator(ops)` | Stores ops/status; creates default small/large pools; registers trace→profiler tracker |
| `~SyclAllocator()` | Calls `release()` |
| copy/move ctor/assign | Deleted |
| `bind(context, device, index, peer)` | Stores fields; creates default queue, host cache, IPC helper; reads device total |
| `release()` | Waits events; releases default pools; drops live block metadata; resets helpers/queue |
| `destroy()` | `delete this` |

### Public API

| Function | Does |
|---|---|
| `allocate(size, space, stream, out, status)` | Dispatches host-pinned / unified / device (`malloc`); fills out or reports OOM |
| `deallocate(memory)` | Frees device block (`free`), host pointer, or unified pointer; payload 0 probes host cache |
| `record_stream(memory, stream, status)` | Host pointer → host-cache record; device block on other queue → `addStreamUse` |
| `owns_pointer(ptr, out)` | Live device block or host-cache pointer (misses unified/IPC) |
| `get_base_allocation(ptr, base, size, status)` | Head pointer + summed chain size |
| `empty_cache(status)` | `release_cached_blocks(nullopt)` + host cache `empty_cache` |
| `set_memory_fraction(frac, status)` | Validate; store fraction and allowed max (`0.94/0.98 × total`) |
| `get_memory_fraction(out)` | Stored fraction |
| `set_option(opt, val, status)` | Sets expandable/no_split/use_on_oom/max_split_size/GC/power2 options |
| `get_option(opt, out, status)` | Reads options |
| `get_stats(out, ok)` | Fill stats using `largest_free_block()` |
| `reset_accumulated_stats()` | Reset allocated/freed counters/retries/OOM |
| `reset_peak_stats()` | Peak = current; reset largest request |
| `get_snapshot(filter, buffer, status)` | JSON snapshot via `for_each_block` heads + trace |
| `generate_pool_id(out)` | `{0, ++m_pool_sequence}` |
| `create_mem_pool_internal(id, user, pool, status)` | Pick id; existing → use++; else bind + register pool |
| `destroy_mem_pool_internal(pool)` | Release cached blocks for pool id; unregister |
| `enable_peer_access(peer, status)` | Calls peer callback; records peer |
| `export_memory(mem, handle, status)` | Non-expandable device block → IPC handle with offset |
| `open_memory(handle, out, status)` | IPC handle → local pointer + size |
| `close_memory(mem, status)` | Closes IPC mapping/refcount; clears opaque |
| `setCapturing(bool)` | Adjusts capture depth; at 0 flushes deferred events (unused) |
| `getTrace()` | Trace reference |
| `getDeviceIndex()` | Device index |

### Internal helpers

| Function | Does |
|---|---|
| `resolve_queue(stream)` | Stream native queue; null stream → default queue |
| `malloc(req, stream)` | Reap events; round; pool; try free block/segment; fallback; cache+retry; `carve_block`; GC |
| `round_size(size)` | 512 multiple (or power2 option above 1024) |
| `round_up_power2_division(size, div)` | Rounds between powers of two |
| `segment_size_for(size)` | `<=1 MiB` → 2 MiB; `<10 MiB` → 20 MiB; else ceil 2 MiB |
| `find_pool(id)` | Registered pool by id |
| `select_pool(size, stream)` | First matching registered pool (small/large); else default |
| `take_free_block(pool, queue, size)` | Best fit; rejects by `max_split_size`; reinserts on reject |
| `try_mem_pool_fallback(queue, size, pool)` | Registered pools with `use_on_oom` |
| `allocate_segment(pool, queue, size, alloc_size, retry)` | Fraction gate; expandable or primitive; new block + segment stats |
| `allocate_primitive(pool, size)` | Raw pool allocator or `aligned_alloc_device` |
| `free_primitive(pool, ptr)` | Raw pool deallocator or `sycl::free` |
| `allocate_expandable(pool, queue, size)` | Find candidate; `map_block` until covered; erase from `m_blocks`; return |
| `find_expandable_block(pool, queue, size)` | Search `m_unmapped` for contiguous free run; else new segment + unmapped block |
| `map_block(block, size)` | `segment.map`; split mapped/unmapped; `try_merge`; insert `m_blocks`; stats |
| `unmap_block(block)` | `segment.unmap`; split mapped edges; merge; move to `m_unmapped`; stats |
| `should_split(block, size)` | Small/expandable: remainder ≥512; large normal: request<max_split and remainder>1 MiB |
| `carve_block(found, size, req)` | Split requested block + free remainder; mark allocated; `m_allocated`; stats |
| `free(block)` | Unallocate; erase `m_allocated`; stats; immediate `free_block` or events/deferred |
| `free_block(block)` | Merge neighbours via `try_merge`; insert free set; active stats |
| `try_merge(target, source, pool)` | Absorb free same-mapped neighbour; erase from set; delete source |
| `insert_events(block)` | Barrier on each stream-use queue; `event_count++` |
| `insert_deferred_events()` | Deferred blocks → events (capture path unused) |
| `process_events()` | Poll completed front events; at zero `free_block`; erase |
| `synchronize_and_free_events(pool_id)` | Wait pending barriers; free at zero; erase done |
| `release_block(block)` | `sycl::free` whole normal segment; stats; delete node |
| `release_blocks(pool)` | Scan `m_blocks`; expandable → `unmap_block`, else `release_block` |
| `release_cached_blocks(pool_id)` | Sync events, wait default queue; release default + eligible registered pools |
| `garbage_collect()` | With fraction+threshold: release unsplit non-expandable default blocks |
| `for_each_block(filter, visitor)` | Visit default/registered free sets + live blocks |
| `find_allocated_block(ptr)` | `upper_bound` in `m_allocated` + range check |
| `largest_free_block()` | Max size in default small/large free sets |
| `same_pool(a, b)` | Compare `PoolId` fields |
| `out_of_memory_message(size)` | Format OOM message (allocated/reserved/total) |

## Flows

### Allocate

```mermaid
flowchart TD
    A["allocate(size, space, stream)"] --> B{"space"}
    B -->|"host_pinned"| HC["host_cache.allocate"]
    B -->|"unified"| UN["aligned_alloc_shared + m_unified"]
    B -->|"device"| M["malloc(): process_events, resolve_queue,<br/>round_size, select_pool, segment_size_for"]
    M --> T{"take_free_block hit?"}
    T -->|"yes"| C["carve_block(): should_split / split remainder"]
    T -->|"no"| S["allocate_segment(): fraction gate<br/>expandable → find_expandable_block / map_block loop<br/>else allocate_primitive"]
    S --> OK{"block?"}
    OK -->|"yes"| C
    OK -->|"no"| F["try_mem_pool_fallback()"]
    F --> FC{"block?"}
    FC -->|"yes"| C
    FC -->|"no"| R["release_cached_blocks(); retry allocate_segment"]
    R --> RC{"block?"}
    RC -->|"yes"| C
    RC -->|"no"| OOM["out_of_memory_message(); OOM status"]
    C --> G["garbage_collect()"]
    G --> OUT["out = block pointer + payload; size = requested"]
```

### Free / events / clear cache

```mermaid
flowchart TD
    D["deallocate(memory)"] --> P{"payload"}
    P -->|"0"| H["host_cache.deallocate / m_unified erase"]
    P -->|"block"| F["free(): unallocate; erase m_allocated; stats"]
    F --> SU{"stream uses?"}
    SU -->|"no"| FB["free_block(): try_merge; insert m_blocks; stats"]
    SU -->|"yes"| IE["insert_events(): barrier per queue; event_count++"]
    IE --> PE["process_events() / synchronize_and_free_events()"]
    PE --> DEC["complete: event_count--; at 0 free_block()"]
    DEC --> FB
    FB --> EC["empty_cache / release"]
    EC --> RC["release_cached_blocks(): sync events, wait default queue"]
    RC --> RB["release_blocks(): scan m_blocks"]
    RB -->|"expandable"| UM["unmap_block(): unmap full chunks; split mapped edges; move to m_unmapped"]
    RB -->|"normal unsplit"| RL["release_block(): sycl::free segment"]
```

### Pools / queries / config

```mermaid
flowchart LR
    CP["create / destroy mem pool, generate id"] --> FP["find_pool / same_pool"] --> RP["m_registered_pools"]
    SEL["select_pool / try_mem_pool_fallback"] --> FP
    IPC["export / open / close memory"] --> I2["m_ipc_memory"]
    STAT["get_stats / reset stats"] --> S1["m_stats + largest_free_block"]
    SNAP["get_snapshot"] --> FEB["for_each_block"] --> SN["m_snapshot + m_trace"]
    OWN["owns_pointer / get_base_allocation"] --> FAB["find_allocated_block"] --> M1["m_allocated chain"]
    CFG["set/get fraction, options"] --> OPT["allowed max + stats limit + flags"]
    PEER["enable_peer_access"] --> P2["m_enable_peer + m_peers"]
    MISC["setCapturing, getTrace, getDeviceIndex,<br/>round_size, segment_size_for, OOM message"] --> U1["flags / stats / strings"]
```
