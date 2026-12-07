# `stream_executor` — file and member-variable map

Source tree: `docs/aten_xpu/extern/stream_executor/`
Module family: `aten_xpu_extern_stream_executor` (primary interface `base.cppm`)
Namespace: `aten_xpu`

Scope: every file under `docs/aten_xpu/extern/stream_executor/`, including `allocator/`, plus the `BUILD` target. Types from `aten_xpu_intern` (`SyclOpsTable`, `SyclStatus`, `SyclProfileCollector`, `SyclPhiloxState`) are external dependencies and are listed separately at the end.

Each `Sycl*` class derives from an `ice::builder::*` base except the plain helper classes. The builder base supplies the C vtable and the `{plugin_data}` handle; the members below are the plugin's own state.

---

## 1. File inventory

| File | Module partition | Classes | Role |
|---|---|---|---|
| `base.cppm` | `aten_xpu_extern_stream_executor` | — | Re-exports every partition |
| `BUILD` | — | — | Bazel target; lists partitions + deps |
| `device.cppm` | `:device` | `SyclDevice` | One GPU handle + cached properties |
| `device_guard.cppm` | `:device_guard` | `SyclDeviceGuard` | RAII save/restore of current device |
| `event.cppm` | `:event` | `SyclEvent` | Lazy SYCL event, timing, IPC |
| `executor.cppm` | `:executor` | `SyclExecutor` | Device resources: streams, events, timers, copies, allocator, RNG |
| `level_zero.cppm` | `:level_zero` | `SyclLevelZero` | Optional `dlopen` wrapper for Level Zero |
| `memory.cppm` | `:memory` | `SyclMemory` | Allocator name string only |
| `mem_pool.cppm` | `:mem_pool` | `SyclMemPool` | Named pair of block pools + routing |
| `peer_access.cppm` | `:peer_access` | `SyclPeerAccess` | Cached P2P query/enable |
| `platform.cppm` | `:platform` | `SyclPlatform` | Device enumeration, context, current device, peer access |
| `stream.cppm` | `:stream` | `SyclQueueFactory`, `SyclStream` | Queue creation + stream handle |
| `stream_executor.cppm` | `:stream_executor` | `SyclStreamExecutor` | Facade name/destroy only |
| `stream_pool.cppm` | `:stream_pool` | `SyclStreamPool` | 3 × 32 queue pool per device |
| `timer.cppm` | `:timer` | `SyclTimer` | Two barrier events + delta |
| `allocator/allocator.cppm` | `:allocator` | `SyclAllocator` | Caching device allocator |
| `allocator/block.cppm` | `:allocator_block` | `SyclBlock`, `SyclBlockSizeLess`, `SyclBlockAddressLess` | Segment/block node + orderings |
| `allocator/block_pool.cppm` | `:allocator_block_pool` | `SyclBlockPool` | Free/unmapped block sets per size class |
| `allocator/expandable_segment.cppm` | `:allocator_expandable_segment` | `SyclExpandableSegment` | Virtual reserve + physical map/unmap |
| `allocator/host_cache.cppm` | `:allocator_host_cache` | `SyclHostCache` | Pinned host allocation cache |
| `allocator/ipc_memory.cppm` | `:allocator_ipc_memory` | `SyclIpcMemory` | Export/open/close device memory handles |
| `allocator/pluggable_allocator.cppm` | `:allocator_pluggable` | `SyclPluggableAllocator` | Forwarding allocator stub (not registered) |
| `allocator/snapshot.cppm` | `:allocator_snapshot` | `SyclAllocatorSnapshot` | JSON snapshot builder |
| `allocator/stats.cppm` | `:allocator_stats` | `SyclAllocatorStats` | Counters for 9 kinds × 3 scopes |
| `allocator/trace.cppm` | `:allocator_trace` | `SyclAllocatorTrace` | Ring buffer + trackers |

---

## 2. Top-level files

### `base.cppm`

No declarations. Re-exports, in this order:

```
peer_access, level_zero, device, stream, stream_pool, event, timer,
allocator_block, allocator_block_pool, allocator_expandable_segment,
allocator_stats, allocator_trace, allocator_snapshot, allocator_ipc_memory,
allocator_host_cache, allocator_pluggable, mem_pool, allocator, memory,
executor, platform, device_guard, stream_executor
```

### `BUILD`

Bazel `congelado_module_library`:

- `primary_interface = "base.cppm"`
- `partitions` = every `.cppm` listed above
- `deps` = Level Zero headers, `aten_xpu_intern`, random generator, C headers, generated builder/sonic modules, SYCL

No runtime state.

---

## 3. `device.cppm` — `SyclDevice`

`class SyclDevice : public ice::builder::Device`

Members:

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Error/string helper over host ops |
| `m_device` | `sycl::device` | default | Bound native device |
| `m_device_index` | `int` | `-1` | Platform enumeration index |
| `m_global_index` | `int32_t` | `-1` | Index in `sycl::device::get_devices()` |
| `m_pci_bus_id` | `std::string` | empty | Intel PCI address; filled only if `ext_intel_pci_address` |
| `m_properties` | `ice::sonic::DeviceProperties` | — | Cached property struct |

Key methods: `bind`, `fill_properties`, `get_memory_bandwidth`, `get_gflops`, `get_device_properties`, `get_native_handle`.

Property fallbacks: EU count 512, EU per subslice 8, SIMD width 8, hardware threads/EU 8; Xe topology hard-coded to 1 stack / 1 region / 1 cluster / 64 cores / 8 EUs per core.

---

## 4. `device_guard.cppm` — `SyclDeviceGuard`

Plain class, no builder base.

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_platform` | `SyclPlatform&` | — | Platform whose thread-local device is guarded |
| `m_original_index` | `int` | — | Device index to restore in the destructor |

Key methods: constructor calls `platform.exchange_device(new)`, destructor restores, `reset_device`, `getOriginalIndex`.

---

## 5. `event.cppm` — `SyclEvent`

`class SyclEvent : public ice::builder::Event`

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Status/string helper |
| `m_event` | `std::optional<sycl::event>` | empty | Created lazily on `record` |
| `m_device_index` | `int` | `-1` | Bound device; `-1` means unchecked |
| `m_enable_timing` | `bool` | `false` | Allow `elapsed_time` |
| `m_enable_ipc` | `bool` | `false` | Allow `export_ipc` |
| `m_reusable` | `bool` | `false` | Set but never read |
| `m_imported` | `bool` | `false` | Opened from IPC; cannot re-export |

Key methods: `bind`, `bind_from_ipc`, `record` (`ext_oneapi_submit_barrier`), `is_complete`, `elapsed_time`, `export_ipc`, `get_native_event`.

---

## 6. `executor.cppm` — `SyclExecutor`

Namespace-scope state:

| Name | Type | Purpose |
|---|---|---|
| `t_current_streams` | `inline thread_local std::vector<SyclCurrentStream>` | Per-thread, per-device current stream aliases |

Alias:

```cpp
using SyclCurrentStream =
    std::tuple<std::shared_ptr<sycl::queue>, std::shared_ptr<std::string>, int32_t>;
// (queue, async-error sink, priority)
```

`class SyclExecutor : public ice::builder::Executor`

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Status helper |
| `m_queue_factory` | `SyclQueueFactory` | — | Creates in-order queues |
| `m_context` | `sycl::context` | default | Copied from platform at `bind` |
| `m_enable_peer` | `PeerAccessCallback` | — | `std::function<bool(int,int)>` into platform |
| `m_stream_pool` | `SyclStreamPool` | — | Pooled queues |
| `m_owned_queues` | `std::vector<std::pair<int, std::shared_ptr<sycl::queue>>>` | empty | Explicit streams; `{device_index, queue}` |
| `m_default_generators` | `std::vector<std::shared_ptr<SyclPhiloxState>>` | empty | Default RNG state per device |

Other aliases: `PeerAccessCallback`, private `using CurrentStream = SyclCurrentStream`.

Key methods: `bind`, `release`, `create_stream_internal`, `create_stream_with_options`, `get_stream_from_pool`, `get_current_stream`, `set_current_stream`, `create_stream_from_native`, `create_stream_dependency`, `get_stream_status`, `record_event`, `wait_for_event`, `block_host_for_event`, `block_host_until_done`, `synchronize_all_activity`, `memcpy_*`, `sync_memcpy_*`, `mem_zero`, `memset`, `memset32`, `host_callback`, `create_allocator_internal`, `create_random_generator_internal`, `get_default_random_generator`.

---

## 7. `level_zero.cppm` — `SyclLevelZero`

Plain class; optional Level Zero API.

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_library` | `void*` | `nullptr` | `dlopen("libze_loader.so")` handle |
| `m_module_create` | `decltype(&zeModuleCreate)` | `nullptr` | Resolved symbol |
| `m_kernel_create` | `decltype(&zeKernelCreate)` | `nullptr` | Resolved symbol |
| `m_kernel_get_properties` | `decltype(&zeKernelGetProperties)` | `nullptr` | Resolved symbol |
| `m_mem_get_alloc_properties` | `decltype(&zeMemGetAllocProperties)` | `nullptr` | Pointer → device fallback |
| `m_module_build_log_get_string` | `decltype(&zeModuleBuildLogGetString)` | `nullptr` | Build log |
| `m_module_build_log_destroy` | `decltype(&zeModuleBuildLogDestroy)` | `nullptr` | Build log |
| `m_scratch_log` | `std::string` | empty | Reused build-log buffer |

Key methods: `query_allocation_device`, `query_kernel_properties`, `create_kernel`, private `load`/`resolve`/`read_build_log`.

---

## 8. `memory.cppm` — `SyclMemory`

`class SyclMemory : public ice::builder::Memory`

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Used by `get_name` |

Returns `"xpu_caching_allocator"`. No state beyond the status helper.

---

## 9. `mem_pool.cppm` — `SyclMemPool`

`class SyclMemPool : public ice::builder::MemPool`

Aliases:

```cpp
using RawAllocate = std::function<void*(std::size_t)>;
using RawDeallocate = std::function<void(void*)>;
```

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Status helper |
| `m_pool_id` | `ice::sonic::PoolId` | `{0,0}` | Identity compared by `same_pool` |
| `m_is_user_created` | `bool` | `true` | User vs graph pool |
| `m_allocating` | `bool` | `false` | Pool is routing allocations |
| `m_use_on_oom` | `bool` | `false` | Allowed as OOM fallback |
| `m_no_split` | `bool` | `false` | Pool-level split veto; never set via ABI |
| `m_use_count` | `int` | `0` | Ownership count; starts at 1 on bind |
| `m_stream_filter` | `TF_StreamFilterFn` | `nullptr` | Host callback deciding stream routing |
| `m_filter_data` | `void*` | `nullptr` | Opaque data for filter |
| `m_small_blocks` | `std::unique_ptr<SyclBlockPool>` | null | Small pool (≤ 1 MiB) |
| `m_large_blocks` | `std::unique_ptr<SyclBlockPool>` | null | Large pool (> 1 MiB) |
| `m_raw_allocate` | `RawAllocate` | empty | Optional custom segment allocator |
| `m_raw_deallocate` | `RawDeallocate` | empty | Optional custom segment free |

Key methods: `bind`, `increment_use`, `matches`, `is_freeable`, `begin_allocate_to_pool`, `end_allocate_to_pool`, `release`, `set_use_on_oom`, getters.

---

## 10. `peer_access.cppm` — `SyclPeerAccess`

Plain class.

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_device_count` | `std::size_t` | `0` | Matrix dimension |
| `m_cache` | `std::vector<int8_t>` | empty | `count*count`; `-1` unknown, `1` yes, `0` no; diagonal `1` |

Key methods: `reset(count)`, `can_access` (caches `ext_oneapi_can_access_peer`), `enable` (`ext_oneapi_enable_peer_access`).

---

## 11. `platform.cppm` — `SyclPlatform`

Namespace-scope state:

| Name | Type | Default | Purpose |
|---|---|---|---|
| `t_current_device_index` | `inline thread_local int` | `0` | Current device per thread |

`class SyclPlatform : public ice::builder::Platform`

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Status helper |
| `m_native_devices` | `std::vector<sycl::device>` | empty | Enumerated GPUs |
| `m_context` | `sycl::context` | default | KHR default context of first device |
| `m_peer_access` | `SyclPeerAccess` | — | P2P cache |
| `m_next_device_index` | `std::size_t` | `0` | Round-robin creation cursor |
| `m_level_zero` | `mutable SyclLevelZero` | — | Pointer fallback; mutable for const lookup |

Key methods: `enumerate_devices`, `collect_devices`, `create_device_internal` (round-robin), `create_executor_internal` (binds context + peer callback), `get/set_current_device`, `get_device_for_pointer`, `can_access_peer`, `enable_peer_access`, `exchange_device`, `getNativeDevice`, `getContext`.

---

## 12. `stream.cppm` — `SyclQueueFactory`, `SyclStream`

### `SyclQueueFactory`

Plain helper.

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Builds the async handler |

Key methods: `create_queue`, private static `make_properties`. No queue ownership.

### `SyclStream`

`class SyclStream : public ice::builder::Stream`

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Status helper |
| `m_queue` | `std::shared_ptr<sycl::queue>` | null | Shared with pool or owner |
| `m_async_error` | `std::shared_ptr<std::string>` | null | Queue's async error sink |
| `m_device_index` | `int` | `-1` | Bound device |
| `m_priority` | `int32_t` | `0` | Requested priority |
| `m_capturing` | `bool` | `false` | Explicit capture flag from device graph |

Key methods: `bind`, `release`, `query`, `synchronize`, `get_capture_status`, `get_native_handle`, `setCapturing`, `getNativeQueue`, `getSharedQueue`, `getAsyncError`, `getSharedAsyncError`, `getCapturing`.

---

## 13. `stream_executor.cppm` — `SyclStreamExecutor`

`class SyclStreamExecutor : public ice::builder::StreamExecutor`

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Used by `get_name` |

`get_name` writes `"XPU"`. No other state; the facade struct itself is host-owned.

---

## 14. `stream_pool.cppm` — `SyclStreamPool`

Plain class.

`enum Limits`:

| Constant | Value |
|---|---|
| `k_streams_per_priority` | `32` |
| `k_priority_count` | `3` |

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_queues` | `std::vector<std::vector<std::shared_ptr<sycl::queue>>>` | empty | `[slot] → 32 queues` |
| `m_async_errors` | `std::vector<std::vector<std::shared_ptr<std::string>>>` | empty | Parallel error sinks |
| `m_counters` | `std::vector<std::size_t>` | empty | Round-robin index per slot |

Key methods: `acquire_into`, `synchronize(device)`, `priority_level`, `slot_index`, `ensure_filled`.

Slot formula: `device_index * 3 + level`, with `negative → 2` (high), `0 → 1` (normal), `positive → 0` (low).

---

## 15. `timer.cppm` — `SyclTimer`

`class SyclTimer : public ice::builder::Timer`

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_start` | `std::optional<sycl::event>` | empty | Barrier at start |
| `m_stop` | `std::optional<sycl::event>` | empty | Barrier at stop |

Key methods: `nanoseconds`, `setStartEvent`, `setStopEvent`.

`nanoseconds` waits `m_stop` and diffs `command_end`. No try/catch and `noexcept`: requires a profiling queue.

---

## 16. `allocator/allocator.cppm` — `SyclAllocator`

`class SyclAllocator : public ice::builder::Allocator`

Aliases:

```cpp
using PeerAccessCallback = std::function<bool(int, int)>;
using Kind   = SyclAllocatorStats::Kind;
using Action = SyclAllocatorTrace::Action;
```

`enum Limits`:

| Constant | Value |
|---|---|
| `k_min_block_size` | `512` |
| `k_small_size` | `1 << 20` |
| `k_small_buffer` | `2 << 20` |
| `k_min_large_alloc` | `10 << 20` |
| `k_round_large` | `2 << 20` |
| `k_large_segment` | `20 << 20` |
| `k_large_buffer` | `20 << 20` |

Members:

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Status helper |
| `m_context` | `sycl::context` | default | Copied from executor |
| `m_device` | `sycl::device` | default | Bound device |
| `m_device_index` | `int` | `-1` | Device index |
| `m_device_total` | `std::size_t` | `0` | `global_mem_size` |
| `m_default_queue` | `std::optional<sycl::queue>` | empty | For null-stream calls and sync |
| `m_enable_peer` | `PeerAccessCallback` | empty | Platform P2P callback |
| `m_peers` | `std::set<int>` | empty | Peers enabled; write-only |
| `m_small_blocks` | `SyclBlockPool` | `{true, {0,0}}` | Default small pool |
| `m_large_blocks` | `SyclBlockPool` | `{false, {0,0}}` | Default large pool |
| `m_allocated` | `std::map<std::byte*, SyclBlock*>` | empty | Live blocks by pointer |
| `m_unified` | `std::set<void*>` | empty | Shared allocations |
| `m_deferred_blocks` | `std::set<SyclBlock*>` | empty | Freed during capture; path is dead |
| `m_events` | `std::map<sycl::queue*, std::deque<std::pair<sycl::event, SyclBlock*>>>` | empty | Pending stream barriers per queue |
| `m_registered_pools` | `std::vector<std::reference_wrapper<SyclMemPool>>` | empty | User/graph pools |
| `m_expandable_segments` | `std::vector<std::unique_ptr<SyclExpandableSegment>>` | empty | Virtual reservations; not cleared by `release` |
| `m_scratch_blocks` | `std::vector<SyclBlock*>` | empty | Reused iteration buffer |
| `m_host_cache` | `std::unique_ptr<SyclHostCache>` | null | Pinned host cache |
| `m_ipc_memory` | `std::unique_ptr<SyclIpcMemory>` | null | IPC handles |
| `m_stats` | `SyclAllocatorStats` | — | Counters |
| `m_trace` | `SyclAllocatorTrace` | — | Ring buffer + trackers |
| `m_snapshot` | `SyclAllocatorSnapshot` | — | JSON builder |
| `m_memory_fraction` | `double` | `1.0` | Last fraction set |
| `m_allowed_maximum` | `std::size_t` | `0` | Fraction × usable × total |
| `m_has_fraction` | `bool` | `false` | Enforce limit |
| `m_use_expandable` | `bool` | `false` | Expandable segments option |
| `m_no_split` | `bool` | `false` | Global split veto |
| `m_use_on_oom` | `bool` | `false` | Global pool fallback |
| `m_max_split_size` | `std::size_t` | `size_t::max()` | Split cap |
| `m_garbage_collection_threshold` | `double` | `0.0` | Fraction of allowed max |
| `m_round_up_power2_divisions` | `std::size_t` | `0` | Size rounding option |
| `m_pool_sequence` | `std::uint64_t` | `0` | User pool id sequence |
| `m_graph_pool_sequence` | `std::uint64_t` | `0` | Graph pool id sequence |
| `m_active_captures` | `int` | `0` | Never incremented by current code |

Key methods: `bind`, `release`, `allocate`, `deallocate`, `record_stream`, `owns_pointer`, `get_base_allocation`, `empty_cache`, `set/get_memory_fraction`, `set/get_option`, `get_stats`, `reset_*_stats`, `get_snapshot`, `generate_pool_id`, `create/destroy_mem_pool_internal`, `enable_peer_access`, `export/open/close_memory`, `setCapturing`.

Private helpers: `resolve_queue`, `find_pool`, `select_pool`, `malloc`, `take_free_block`, `try_mem_pool_fallback`, `allocate_segment`, `allocate_primitive`, `free_primitive`, `allocate_expandable`, `find_expandable_block`, `map_block`, `unmap_block`, `should_split`, `carve_block`, `free`, `free_block`, `try_merge`, `insert_events`, `insert_deferred_events`, `process_events`, `synchronize_and_free_events`, `release_block(s)`, `release_cached_blocks`, `garbage_collect`, `for_each_block`, `find_allocated_block`, `largest_free_block`, `round_size`, `round_up_power2_division`, `segment_size_for`, `same_pool`, `out_of_memory_message`.

---

## 17. `allocator/block.cppm`

### `SyclBlock`

Plain node.

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_queue` | `sycl::queue*` | `nullptr` | Queue that owns the segment / free-set key |
| `m_size` | `std::size_t` | `0` | Current usable size |
| `m_requested_size` | `std::size_t` | `0` | Caller request before rounding/carving |
| `m_pool` | `SyclBlockPool*` | `nullptr` | Owning size-class pool |
| `m_pointer` | `std::byte*` | `nullptr` | Address of this block |
| `m_allocated` | `bool` | `false` | In use |
| `m_mapped` | `bool` | `true` | Physical memory mapped (expandable) |
| `m_previous` | `SyclBlock*` | `nullptr` | Address-order previous inside segment |
| `m_next` | `SyclBlock*` | `nullptr` | Address-order next inside segment |
| `m_event_count` | `int` | `0` | Pending barrier count before reuse |
| `m_expandable_segment` | `SyclExpandableSegment*` | `nullptr` | Set for expandable blocks |
| `m_stream_uses` | `std::set<sycl::queue*>` | empty | Queues that recorded use |

`is_free()` = `!m_allocated && m_event_count == 0 && m_stream_uses.empty()`.
`is_split()` = has a previous or next link.

### `SyclBlockSizeLess`

No members. Orders by `(queue, size, pointer)`.

### `SyclBlockAddressLess`

No members. Orders by `(queue, pointer)`.

---

## 18. `allocator/block_pool.cppm` — `SyclBlockPool`

Plain class.

Aliases:

```cpp
using SizeOrderedSet    = std::set<SyclBlock*, SyclBlockSizeLess>;
using AddressOrderedSet = std::set<SyclBlock*, SyclBlockAddressLess>;
```

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_is_small` | `bool` | — | Small vs large size class |
| `m_owner` | `ice::sonic::PoolId` | — | `{0,0}` means default pool |
| `m_allocation_count` | `int` | `0` | Live segments owned by this pool |
| `m_blocks` | `SizeOrderedSet` | empty | Free, mapped blocks |
| `m_unmapped` | `AddressOrderedSet` | empty | Free, unmapped expandable blocks |

Destructor `delete`s every block in both sets. Key methods: `addAllocation`, `remove_allocation`, `take_best_fit`, `is_default`, `getIsSmall`, `getOwner`, `getAllocationCount`, `getBlocks`, `getUnmapped`.

---

## 19. `allocator/expandable_segment.cppm` — `SyclExpandableSegment`

Plain class.

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_context` | `sycl::context` | — | Allocation context |
| `m_device` | `sycl::device` | — | Target device |
| `m_segment_size` | `std::size_t` | — | Granularity multiple; 2 MiB small / 20 MiB large |
| `m_max_handles` | `std::size_t` | `0` | `ceil((device_total * 1.125) / segment_size)` |
| `m_base` | `std::uintptr_t` | `0` | Reserved virtual base |
| `m_handles` | `std::vector<std::optional<sycl::ext::oneapi::experimental::physical_mem>>` | empty | Mapped chunk per segment index |

Key methods: `map`, `unmap`, `getPointer`, `getSize`, private `unmap_handle`, `trim_handles`, `segment_count`, `segment_left`, `segment_right`, `range_of`.

---

## 20. `allocator/host_cache.cppm` — `SyclHostCache`

Plain class. `k_host_alignment = 512`.

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_context` | `sycl::context` | — | Allocation context |
| `m_free` | `std::map<std::size_t, std::vector<void*>>` | empty | Buckets keyed by `bit_ceil(size)` |
| `m_sizes` | `std::unordered_map<void*, std::size_t>` | empty | Pointer → rounded size |
| `m_pending_streams` | `std::unordered_map<void*, std::set<sycl::queue*>>` | empty | Queues that used a pointer |
| `m_outstanding` | `std::unordered_map<void*, int>` | empty | Pending barrier count per pointer |
| `m_events` | `std::vector<std::pair<sycl::event, void*>>` | empty | Barriers awaiting completion |
| `m_reserved_bytes` | `std::size_t` | `0` | Sum of rounded allocations |

Key methods: `allocate`, `record_stream`, `deallocate`, `owns`, `empty_cache`, `getReservedBytes`, private `process_events`, `release_all`.

---

## 21. `allocator/ipc_memory.cppm` — `SyclIpcMemory`

Plain class.

`enum Header`:

| Constant | Value |
|---|---|
| `k_handle_version` | `1` |
| `k_handle_type_device_malloc` | `0` |
| `k_header_size` | `3 + sizeof(int64_t)` = 11 |

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_context` | `sycl::context` | — | Open/close context |
| `m_device` | `sycl::device` | — | Target device |
| `m_opened` | `std::unordered_map<std::string, std::pair<void*, int>>` | empty | Key → `{base, refcount}` |
| `m_pointer_keys` | `std::unordered_multimap<void*, std::string>` | empty | Offset pointer → handle key |

Key methods: `export_handle`, `open`, `close`, private `close_all`.

Handle layout: `[version][type][sycl_size][offset int64][sycl handle bytes]`, capacity 128.

---

## 22. `allocator/pluggable_allocator.cppm` — `SyclPluggableAllocator`

`class SyclPluggableAllocator : public ice::builder::Allocator`

Aliases:

```cpp
using AllocateFunction     = std::function<void*(std::size_t, int, sycl::queue*)>;
using DeallocateFunction   = std::function<void(void*, std::size_t, int, sycl::queue*)>;
using RecordStreamFunction = std::function<void(void*, sycl::queue*)>;
```

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Status helper |
| `m_allocate` | `AllocateFunction` | empty | Custom allocate |
| `m_deallocate` | `DeallocateFunction` | empty | Custom deallocate |
| `m_record_stream` | `RecordStreamFunction` | empty | Custom stream record |
| `m_device_index` | `int` | `-1` | Device passed to callbacks |
| `m_default_queue` | `std::optional<std::reference_wrapper<sycl::queue>>` | empty | Null-stream fallback |
| `m_metadata` | `std::unordered_map<void*, std::pair<std::size_t, sycl::queue*>>` | empty | Pointer → `{size, queue}` |
| `m_pool_sequence` | `std::uint64_t` | `0` | Pool id sequence |

Key methods: `setFunctions`, `setRecordStream`, `bind`, `allocate`, `deallocate`, `record_stream`, `owns_pointer`, `get_base_allocation`, unimplemented cache/options/stats/pools/IPC/peer.

Not registered in `SyclPluginRegistry::load_plugin_ops`; no `create` slot targets it.

---

## 23. `allocator/snapshot.cppm` — `SyclAllocatorSnapshot`

Plain class.

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_scratch_text` | `std::string` | empty | JSON under construction |
| `m_first_segment` | `bool` | `true` | Comma separator state |
| `m_total_active` | `std::size_t` | `0` | Sum of active sizes |

Key methods: `begin(device)`, `add_segment(head)`, `finish(trace)`, `getTotalActive`.

Output: `{"device":N,"segments":[...],"trace":[...]}`.

---

## 24. `allocator/stats.cppm` — `SyclAllocatorStats`

Plain class.

Enums:

- `Kind`: allocation, segment, active, inactive_split, allocated_bytes, reserved_bytes, active_bytes, inactive_split_bytes, requested_bytes, count.
- `Scope`: aggregate, small_pool, large_pool, count.
- `Slot`: current, peak, allocated, freed.
- `Extent`: `k_scope_count`.

Aliases: `Entry = std::array<int64_t, 4>`.

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_entries` | `std::array<Entry, size_t(Kind::count) * k_scope_count>` | zero | One 4-slot cell per kind × scope |
| `m_alloc_retries` | `int64_t` | `0` | OOM retry counter |
| `m_out_of_memory_count` | `int64_t` | `0` | OOM counter |
| `m_largest_alloc_size` | `int64_t` | `0` | Largest request observed |
| `m_bytes_limit` | `std::optional<int64_t>` | empty | Reported limit |

Key methods: `increase`, `decrease`, `getCurrent`, `getPeak`, `getAllocRetries`, `getOutOfMemoryCount`, `record_alloc_retry`, `record_out_of_memory`, `observe_allocation_size`, `reset_accumulated`, `reset_peak`, `fill`, `setBytesLimit`.

---

## 25. `allocator/trace.cppm` — `SyclAllocatorTrace`

Plain class.

`enum Action`: alloc, free_requested, free_completed, segment_alloc, segment_free, segment_map, segment_unmap, snapshot, out_of_memory.

Aliases:

```cpp
using Entry   = std::tuple<Action, std::uintptr_t, std::size_t, sycl::queue*, ice::sonic::PoolId>;
using Tracker = std::function<void(const Entry&)>;
```

| Member | Type | Default | Purpose |
|---|---|---|---|
| `m_enabled` | `bool` | `false` | Ring-buffer recording; never enabled |
| `m_max_entries` | `std::size_t` | `0` | Ring size; never set |
| `m_next` | `std::size_t` | `0` | Write cursor |
| `m_entries` | `std::vector<Entry>` | empty | Ring buffer |
| `m_trackers` | `std::vector<Tracker>` | empty | Always invoked, independent of `m_enabled` |

Key methods: `addTracker`, `setMaxEntries`, `setEnabled`, `getEnabled`, `record`, `for_each`, `action_name`.

---

## 26. Alias / typedef index

| Alias | Declared in | Underlying |
|---|---|---|
| `SyclCurrentStream` | `executor.cppm` | `tuple<shared_ptr<sycl::queue>, shared_ptr<string>, int32_t>` |
| `SyclExecutor::PeerAccessCallback` | `executor.cppm` | `function<bool(int,int)>` |
| `SyclExecutor::CurrentStream` | `executor.cppm` (private) | `SyclCurrentStream` |
| `SyclQueueFactory::make_properties` | `stream.cppm` (private, template) | not a type |
| `SyclMemPool::RawAllocate` | `mem_pool.cppm` | `function<void*(size_t)>` |
| `SyclMemPool::RawDeallocate` | `mem_pool.cppm` | `function<void(void*)>` |
| `SyclAllocator::PeerAccessCallback` | `allocator.cppm` | `function<bool(int,int)>` |
| `SyclAllocator::Kind` | `allocator.cppm` | `SyclAllocatorStats::Kind` |
| `SyclAllocator::Action` | `allocator.cppm` | `SyclAllocatorTrace::Action` |
| `SyclBlockPool::SizeOrderedSet` | `block_pool.cppm` | `set<SyclBlock*, SyclBlockSizeLess>` |
| `SyclBlockPool::AddressOrderedSet` | `block_pool.cppm` | `set<SyclBlock*, SyclBlockAddressLess>` |
| `SyclAllocatorStats::Entry` | `stats.cppm` | `array<int64_t,4>` |
| `SyclAllocatorTrace::Entry` | `trace.cppm` | tuple of action/address/size/queue/pool |
| `SyclAllocatorTrace::Tracker` | `trace.cppm` | `function<void(const Entry&)>` |
| `SyclPluggableAllocator::AllocateFunction` | `pluggable_allocator.cppm` | `function<void*(size_t,int,queue*)>` |
| `SyclPluggableAllocator::DeallocateFunction` | `pluggable_allocator.cppm` | `function<void(void*,size_t,int,queue*)>` |
| `SyclPluggableAllocator::RecordStreamFunction` | `pluggable_allocator.cppm` | `function<void(void*,queue*)>` |

---

## 27. Namespace-scope variables

| Name | Type | File | Semantics |
|---|---|---|---|
| `t_current_streams` | `inline thread_local std::vector<SyclCurrentStream>` | `executor.cppm` | One slot per device, per thread; process-wide for the module |
| `t_current_device_index` | `inline thread_local int` | `platform.cppm` | Current device, per thread |

---

## 28. Ownership graph

```
SyclPlatform
├─ m_native_devices
├─ m_context ───────────────┐
├─ m_peer_access            │
└─ m_level_zero             │
                            │ bind
SyclExecutor ◄──────────────┘
├─ m_queue_factory
├─ m_stream_pool ──► shared_ptr<sycl::queue> ──► SyclStream::m_queue
├─ m_owned_queues ─► shared_ptr<sycl::queue> ──► SyclStream::m_queue
└─ m_default_generators

SyclAllocator
├─ m_small_blocks / m_large_blocks ──► SyclBlockPool ──► SyclBlock
├─ m_registered_pools ──► SyclMemPool ──► SyclBlockPool ×2
├─ m_expandable_segments ──► SyclExpandableSegment
├─ m_host_cache
├─ m_ipc_memory
└─ m_stats / m_trace / m_snapshot
```

Ownership notes:

- `SyclStream` never owns a queue; it holds `shared_ptr`.
- `SyclExecutor` owns pool and explicit queues indirectly through `shared_ptr`.
- `SyclBlockPool` deletes all `SyclBlock` nodes it holds.
- `SyclBlock` does not own its pointer; the pool/allocator frees segments.
- `SyclAllocator` owns host cache, IPC state, expandable segments and block pools.
- `SyclMemPool` owns its two block pools via `unique_ptr`.

---

## 29. Classes with zero member variables

- `SyclBlockSizeLess`
- `SyclBlockAddressLess`
- `base.cppm` (no class)
- `BUILD` (no class)

`SyclQueueFactory` has one (`m_status`); `SyclMemory` and `SyclStreamExecutor` have one each.

---

## 30. External dependencies referenced by these files

| File | Used for |
|---|---|
| `docs/aten_xpu/intern/ops_table.cppm` | `SyclOpsTable` singleton, holds host vtables |
| `docs/aten_xpu/intern/status.cppm` | `SyclStatus`, `make_async_handler`, `fail`, `copy_into` |
| `docs/aten_xpu/intern/profile_collector.cppm` | `SyclProfileCollector`, `record`, `recordMemory` |
| `docs/aten_xpu/intern/profile_activity.cppm` | `SyclProfileActivity::Kind` |
| `docs/aten_xpu/intern/random_generator/…` | `SyclPhiloxState`, `SyclRandomGenerator` |
| `docs/aten_xpu/extern/random_generator/…` | Default Philox state |
| `docs/aten_xpu/extern/grappler/device_graph.cppm` | Calls `SyclStream::setCapturing` |
| `docs/aten_xpu/extern/registration/registration.cppm` | Registers prototypes and `create` slots |
| `include/c/extern/stream_executor/*.h` | C ABI structs and ops tables |
| `include/cc/ice/extern/stream_executor/builder/*.cppm` | `ice::builder::*` bases and generated vtables |
| `include/cc/ice/extern/stream_executor/sonic/*.cppm` | `ice::sonic::*` caller wrappers |
| `include/cc/ice/runtime/builder/runtime.cppm` | `plugin_data` handle + `from_handle` |
| `include/cc/ice/runtime/sonic/runtime.cppm` | Caller-side handle wrapper |
