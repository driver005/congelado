# `stream_executor` — complete file, member and function reference

Scope: every file under `docs/aten_xpu/extern/stream_executor/`, including `allocator/`, plus `BUILD`.

Companion documents:
- `docs/stream-executor-map.md` — compact file/member map
- `docs/allocator-flow.md` — allocator diagrams
- `docs/host-copy-path.md` — D2H copy diagrams

How to read the function tables:

- **override** — implements an `ice::builder::*` virtual; reachable from the host through a `TF_*Ops` vtable slot.
- **slot** — the function-pointer table entry itself (C ABI name in the header).
- **internal** — no C ABI slot; called only by other plugin code.
- **factory** — registry `create` lambda allocates the object; `create` is not a virtual on the builder base.
- **deleted** — copy/move explicitly disabled.
- `_internal` in a slot name means the host calls it with an already-created wrapper handle; the plugin binds state into the existing `plugin_data` object.

---

## 1. File index

| # | File | Module partition | Classes | Role |
|---:|---|---|---|---|
| 1 | `base.cppm` | `aten_xpu_extern_stream_executor` | — | Primary interface; re-exports all partitions |
| 2 | `BUILD` | — | — | Bazel target and dependency list |
| 3 | `device.cppm` | `:device` | `SyclDevice` | Bound GPU handle + cached `DeviceProperties` |
| 4 | `device_guard.cppm` | `:device_guard` | `SyclDeviceGuard` | RAII save/restore of thread-local current device |
| 5 | `event.cppm` | `:event` | `SyclEvent` | Lazy SYCL event: record, status, timing, IPC |
| 6 | `executor.cppm` | `:executor` | `SyclExecutor` | Per-device orchestration: streams, events, timers, copies, fills, callbacks, allocator and RNG creation |
| 7 | `level_zero.cppm` | `:level_zero` | `SyclLevelZero` | Optional `dlopen` wrapper around Level Zero symbols |
| 8 | `memory.cppm` | `:memory` | `SyclMemory` | Allocator display name only |
| 9 | `mem_pool.cppm` | `:mem_pool` | `SyclMemPool` | Named block pools + stream routing/filter state |
| 10 | `peer_access.cppm` | `:peer_access` | `SyclPeerAccess` | Cached P2P capability matrix and enable |
| 11 | `platform.cppm` | `:platform` | `SyclPlatform` | Device enumeration, context, current device, peer access, executor binding |
| 12 | `stream.cppm` | `:stream` | `SyclQueueFactory`, `SyclStream` | Queue creation + stream handle/state |
| 13 | `stream_executor.cppm` | `:stream_executor` | `SyclStreamExecutor` | Facade name/destroy only |
| 14 | `stream_pool.cppm` | `:stream_pool` | `SyclStreamPool` | 3 × 32 queue pool per device, lazy |
| 15 | `timer.cppm` | `:timer` | `SyclTimer` | Two barrier events + profiling delta |
| 16 | `allocator/allocator.cppm` | `:allocator` | `SyclAllocator` | Caching device allocator, host/unified dispatch, pools, IPC, stats |
| 17 | `allocator/block.cppm` | `:allocator_block` | `SyclBlock`, `SyclBlockSizeLess`, `SyclBlockAddressLess` | Block linked-list node + free-set orderings |
| 18 | `allocator/block_pool.cppm` | `:allocator_block_pool` | `SyclBlockPool` | Free/mapped and unmapped block sets per size class |
| 19 | `allocator/expandable_segment.cppm` | `:allocator_expandable_segment` | `SyclExpandableSegment` | VA reservation + per-chunk physical map/unmap |
| 20 | `allocator/host_cache.cppm` | `:allocator_host_cache` | `SyclHostCache` | Pinned host memory cache with stream deferral |
| 21 | `allocator/ipc_memory.cppm` | `:allocator_ipc_memory` | `SyclIpcMemory` | Export/open/close device IPC handles |
| 22 | `allocator/pluggable_allocator.cppm` | `:allocator_pluggable` | `SyclPluggableAllocator` | Forwarding allocator stub (not registered) |
| 23 | `allocator/snapshot.cppm` | `:allocator_snapshot` | `SyclAllocatorSnapshot` | JSON allocator snapshot builder |
| 24 | `allocator/stats.cppm` | `:allocator_stats` | `SyclAllocatorStats` | Counters: 9 kinds × 3 scopes × 4 slots |
| 25 | `allocator/trace.cppm` | `:allocator_trace` | `SyclAllocatorTrace` | Action ring buffer + always-on trackers |

---

## 2. `base.cppm`

No classes, members, or functions.

Exports in order:

```
peer_access, level_zero, device, stream, stream_pool, event, timer,
allocator_block, allocator_block_pool, allocator_expandable_segment,
allocator_stats, allocator_trace, allocator_snapshot, allocator_ipc_memory,
allocator_host_cache, allocator_pluggable, mem_pool, allocator, memory,
executor, platform, device_guard, stream_executor
```

---

## 3. `BUILD`

```python
congelado_module_library(
    name = "aten_xpu_extern_stream_executor",
    partitions = [ ...all .cppm files... ],
    primary_interface = "base.cppm",
    visibility = ["//visibility:public"],
    deps = [
        "@level_zero//:headers",
        "//docs/aten_xpu/extern/random_generator:...",
        "//docs/aten_xpu/intern:aten_xpu_intern",
        "//include/c:tf_c_headers",
        "//include/cc/ice/extern/stream_executor/builder:...",
        "//include/cc/ice/extern/stream_executor/sonic:...",
        "//include/cc/ice/intern/sonic:...",
        "@sycl//:sycl",
    ],
)
```

No runtime state.

---

## 4. `device.cppm` — `SyclDevice`

`class SyclDevice : public ice::builder::Device`

Role: holds one bound GPU handle, its platform index, its global SYCL index, and a cached `DeviceProperties`.

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Host status/string helper |
| `m_device` | `sycl::device` | default | Bound native device |
| `m_device_index` | `int` | `-1` | Platform enumeration index |
| `m_global_index` | `int32_t` | `-1` | Index in `sycl::device::get_devices()` across all platforms |
| `m_pci_bus_id` | `std::string` | empty | Intel PCI address string |
| `m_properties` | `ice::sonic::DeviceProperties` | default | Cached property struct |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `SyclDevice(const SyclOpsTable&)` | ctor | Passes status/string ops to builder base |
| `~SyclDevice()` | dtor | default |
| copy/move ctor/assign | deleted | non-copyable, non-movable |
| `bind(device, index)` | internal | Stores device/index, resolves global index, calls `fill_properties()` |
| `destroy()` | override | `delete this` |
| `get_numa_node(out)` | override | Always `-1` |
| `get_memory_bandwidth(out)` | override | `bus_width/8 * mem_clock_khz * 1000 * 2` |
| `get_gflops(out)` | override | `eu_count * eu_simd_width * 2 * max_clock_mhz / 1000` |
| `get_hardware_name(out)` | override | Copies `properties.getName()` |
| `get_device_vendor(out)` | override | Copies `properties.getVendor()` |
| `get_pci_bus_id(out)` | override | Copies `m_pci_bus_id` |
| `get_device_properties(out, status)` | override | Copies cached `m_properties` |
| `get_native_handle(out)` | override | Returns `&m_device` |
| `getNativeDevice()` | internal | `const sycl::device&` |
| `getDeviceIndex()` | internal | Platform index |
| `getGlobalIndex()` | internal | Global SYCL index |
| `getProperties()` | internal | Cached `DeviceProperties` |
| `resolve_global_index(device)` | private | Linear search in `sycl::device::get_devices()` |
| `copy_bounded(source, span)` | private template | Copies at most `Extent-1` chars, NUL-terminates |
| `query_intel<Info>(aspect, fallback)` | private template | `get_info<Info>()` if aspect present, else fallback |
| `fp_config_bits(configs)` | private | Bitmask of `sycl::info::fp_config` values |
| `fill_properties()` | private | Fills all `DeviceProperties` from SYCL + Intel extension info; hard-coded Xe topology (1 stack, 1 region, 1 cluster, 64 cores, 8 EUs/core, 32 lanes/HW thread); UUID, PCI; `hasBfloat16Conversions = true` |

Property fallbacks when an Intel aspect is absent: EU count 512, EU/subslice 8, SIMD width 8, HW threads/EU 8, device id 0, memory clock 0, bus width 0.

---

## 5. `device_guard.cppm` — `SyclDeviceGuard`

Plain RAII helper; no builder base.

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_platform` | `SyclPlatform&` | — | Platform whose thread-local device is guarded |
| `m_original_index` | `int` | — | Device index to restore |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `SyclDeviceGuard(platform, index)` | ctor | Calls `platform.exchange_device(index)`, saves previous |
| `~SyclDeviceGuard()` | dtor | Restores `m_original_index` via `exchange_device` |
| copy ctor/assign | deleted | non-copyable |
| `reset_device(index)` | internal | Changes current device through platform |
| `getOriginalIndex()` | internal | Returns saved index |

---

## 6. `event.cppm` — `SyclEvent`

`class SyclEvent : public ice::builder::Event`

Role: wrapper around a lazily created `sycl::event` barrier, with timing, IPC and completion query.

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Status helper |
| `m_event` | `std::optional<sycl::event>` | empty | Set on `record` or IPC open |
| `m_device_index` | `int` | `-1` | Bound device; `-1` = unbound/unchecked |
| `m_enable_timing` | `bool` | `false` | `elapsed_time` allowed |
| `m_enable_ipc` | `bool` | `false` | `export_ipc` allowed |
| `m_reusable` | `bool` | `false` | Set from options/IPC; never read |
| `m_imported` | `bool` | `false` | Opened from IPC; export rejected |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `SyclEvent(ops)` | ctor | Passes event/status ops to builder base |
| `~SyclEvent()` | dtor | default |
| copy/move ctor/assign | deleted | |
| `bind(options, device_index)` | internal | Stores flags (`timing`, `ipc`, `reusable = reusable \|\| ipc`), device, resets `m_event` |
| `bind_from_ipc(handle, context, device, device_index)` | internal | Requires `aspect::ext_oneapi_ipc_event`; reconstructs `ipc::handle_data_t`; opens `ipc::event::open`; sets ipc/reusable/imported flags |
| `record(queue)` | internal | `m_event = queue.ext_oneapi_submit_barrier()` |
| `is_complete()` | internal | True if no event or `command_execution_status == complete` |
| `destroy()` | override | `delete this` |
| `elapsed_time(end, ms, status)` | override | Requires both timing-enabled and recorded; waits both events; `(end.command_end - start.command_end) / 1e6`; catches `sycl::exception` |
| `export_ipc(out_handle, status)` | override | Requires `enable_ipc` and not imported; requires recorded; gets `ipc::event::get(*event).data()`; fails if > 64 bytes; copies bytes, sets `data_size` |
| `get_native_handle(out)` | override | Pointer to stored `sycl::event` or `nullptr` |
| `getNativeEvent()` | internal | `const optional<sycl::event>&` |
| `getDeviceIndex()` | internal | Bound device index |

Note: `m_reusable` is dead state.

---

## 7. `executor.cppm`

### Namespace-scope state and aliases

| Name | Type | Meaning |
|---|---|---|
| `SyclCurrentStream` | `using` = `tuple<shared_ptr<sycl::queue>, shared_ptr<std::string>, int32_t>` | `(queue, async error sink, priority)` |
| `t_current_streams` | `inline thread_local std::vector<SyclCurrentStream>` | Per-thread, per-device current-stream slots; one entity for the whole module |

### `SyclExecutor : public ice::builder::Executor`

Role: per-device resource owner and operation dispatcher.

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Status helper |
| `m_queue_factory` | `SyclQueueFactory` | — | Queue creation policy |
| `m_context` | `sycl::context` | default | Bound from platform |
| `m_enable_peer` | `PeerAccessCallback` | empty | `std::function<bool(int,int)>` to platform |
| `m_stream_pool` | `SyclStreamPool` | — | Pooled queues |
| `m_owned_queues` | `std::vector<std::pair<int, std::shared_ptr<sycl::queue>>>` | empty | Explicit streams `{device, queue}`; grows until release |
| `m_default_generators` | `std::vector<std::shared_ptr<SyclPhiloxState>>` | empty | Default RNG state per device |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `SyclExecutor(ops)` | ctor | Passes 7 ops tables to builder base; constructs status + queue factory |
| `~SyclExecutor()` | dtor | default |
| copy/move ctor/assign | deleted | |
| `bind(context, enable_peer)` | internal | Stores context and peer callback |
| `release()` | internal | Clears pool, owned queues, default generators |
| `destroy()` | override | `delete this` |
| `device_memory_usage(device, free, total, ok)` | override | total = `global_mem_size`; free via `ext_intel_free_memory` if present else `ok=false` |
| `create_stream_internal(device, stream, status)` | override | `bind_new_stream(device, stream, 0, status)` |
| `destroy_stream_internal(device, stream)` | override | Calls `SyclStream::release()` |
| `create_stream_dependency(device, dependent, other, status)` | override | Barrier on `other`, then barrier on `dependent` depending on it |
| `get_stream_status(device, stream, status)` | override | If stream's async error string non-empty, fails `k_internal` with it |
| `create_event_internal(device, event, status)` | override | Binds default `EventOptions` and device index; ignores `status` |
| `destroy_event_internal(device, event)` | override | No-op |
| `get_event_status(device, event, out)` | override | `is_complete()` → `k_complete`/`k_pending`; exception → `k_error` |
| `record_event(device, stream, event, status)` | override | Rejects event bound to another device; calls `SyclEvent::record(queue)` |
| `wait_for_event(device, stream, event, status)` | override | If event has native handle, submits dependent barrier on stream queue |
| `create_timer_internal(device, timer, status)` | override | No-op |
| `destroy_timer_internal(device, timer)` | override | No-op |
| `start_timer(device, stream, timer, status)` | override | `SyclTimer::setStartEvent(queue.ext_oneapi_submit_barrier())` |
| `stop_timer(device, stream, timer, status)` | override | `SyclTimer::setStopEvent(...)` |
| `memcpy_dtoh(device, stream, host_dst, dev_src, size, status)` | override | `submit_copy(stream, host_dst, dev_src->getOpaque(), size)` |
| `memcpy_htod(device, stream, dev_dst, host_src, size, status)` | override | `submit_copy(stream, dev_dst->getOpaque(), host_src, size)` |
| `memcpy_dtod(device, stream, dev_dst, dev_src, size, status)` | override | `submit_copy(stream, dev_dst->getOpaque(), dev_src->getOpaque(), size)` |
| `sync_memcpy_dtoh(device, host_dst, dev_src, size, status)` | override | `blocking_copy(device, host_dst, dev_src->getOpaque(), size)` |
| `sync_memcpy_htod(device, dev_dst, host_src, size, status)` | override | `blocking_copy(device, dev_dst->getOpaque(), host_src, size)` |
| `sync_memcpy_dtod(device, dev_dst, dev_src, size, status)` | override | `blocking_copy(device, dev_dst->getOpaque(), dev_src->getOpaque(), size)` |
| `block_host_for_event(device, event, status)` | override | Copies native event and calls `wait_and_throw()` |
| `block_host_until_done(device, stream, status)` | override | `queue.wait_and_throw()` |
| `synchronize_all_activity(device, status)` | override | `m_stream_pool.synchronize(device_index)` + waits owned queues of that device |
| `mem_zero(device, stream, location, size, status)` | override | `submit_fill(..., 0, size)` |
| `memset(device, stream, location, pattern, size, status)` | override | `submit_fill(..., pattern, size)` |
| `memset32(device, stream, location, pattern, size, status)` | override | `queue.fill<uint32_t>(pattern, size/4)`, profiled |
| `host_callback(device, stream, fn, arg, out_success)` | override | `queue.submit` + `handler.host_task`; task creates/destroys a host status, invokes `fn`; `out_success` true on submit, false on exception |
| `create_stream_with_options(device, options, stream, status)` | override | `bind_new_stream` with `options->priority` or 0 |
| `get_stream_from_pool(device, priority, out_stream, status)` | override | `m_stream_pool.acquire_into(...)`; catches `sycl::exception` |
| `get_current_stream(device, out_stream, status)` | override | If slot empty, acquire pool stream priority 0 and cache shared handles; else bind caller stream to cached shared handles |
| `set_current_stream(device, stream, status)` | override | Copies source shared queue/error/priority into thread-local slot |
| `create_stream_from_native(device, native_handle, out_stream, status)` | override | Requires non-null in-order `sycl::queue*`; wraps a queue copy in `shared_ptr`; binds wrapper; does not track in `m_owned_queues` |
| `create_event_with_options_internal(device, options, event, status)` | override | Rejects `ipc && timing`; binds options |
| `create_event_from_ipc_internal(device, handle, event, status)` | override | `bind_from_ipc`; catches `std::exception` |
| `create_allocator_internal(device, allocator, status)` | override | `SyclAllocator::bind(context, device, index, m_enable_peer)` |
| `destroy_allocator_internal(device, allocator)` | override | `SyclAllocator::release()` |
| `create_random_generator_internal(device, seed, generator, status)` | override | Binds new `SyclPhiloxState(seed)` |
| `destroy_random_generator_internal(device, generator)` | override | `SyclRandomGenerator::release()` |
| `get_default_random_generator(device, generator, status)` | override | Binds shared per-device default Philox state |
| `get_native_handle(device, out_handle)` | override | Stores `&m_context` (does not depend on `device`) |
| `getDefaultGeneratorState(device_index)` | internal | Resizes vector; lazily creates state with `k_default_seed` |
| `getContext()` | internal | `const sycl::context&` |
| `current_stream_slot(device_index)` | private | Resizes `t_current_streams`; returns slot reference |
| `native_device(device)` | private | `SyclDevice::from_handle` → `getNativeDevice()` |
| `device_index(device)` | private | `SyclDevice::from_handle` → `getDeviceIndex()` |
| `queue_of(stream)` | private | `SyclStream::from_handle` → `getNativeQueue()` (no bound check) |
| `bind_new_stream(device, stream, priority, status)` | private | New error sink + queue from factory; records owned queue; `SyclStream::bind` |
| `submit_copy(stream, dst, src, size, status)` | private | `queue.memcpy`; profile `COPY` record; catches `sycl::exception` |
| `submit_fill(device, stream, location, pattern, size, status)` | private | `queue.memset`; profile `COPY` record; catches |
| `blocking_copy(device, dst, src, size, status)` | private | Constructs fresh `sycl::queue{context, device}`, `memcpy(...).wait_and_throw()` |

`create` and `destroy` follow the standard pattern: registry lambda allocates `SyclExecutor`, `destroy` deletes it.

---

## 8. `level_zero.cppm` — `SyclLevelZero`

Plain optional wrapper; resolves Level Zero symbols from `libze_loader.so`.

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_library` | `void*` | `nullptr` | `dlopen` handle |
| `m_module_create` | `decltype(&zeModuleCreate)` | `nullptr` | `zeModuleCreate` |
| `m_kernel_create` | `decltype(&zeKernelCreate)` | `nullptr` | `zeKernelCreate` |
| `m_kernel_get_properties` | `decltype(&zeKernelGetProperties)` | `nullptr` | `zeKernelGetProperties` |
| `m_mem_get_alloc_properties` | `decltype(&zeMemGetAllocProperties)` | `nullptr` | Pointer → device query |
| `m_module_build_log_get_string` | `decltype(&zeModuleBuildLogGetString)` | `nullptr` | Build log read |
| `m_module_build_log_destroy` | `decltype(&zeModuleBuildLogDestroy)` | `nullptr` | Build log destroy |
| `m_scratch_log` | `std::string` | empty | Reused build-log buffer |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `SyclLevelZero()` | ctor | default |
| `~SyclLevelZero()` | dtor | `dlclose` library if loaded |
| copy/move ctor/assign | deleted | |
| `query_allocation_device(context, pointer)` | internal | Loads symbols; converts context to native Level Zero context; `zeMemGetAllocProperties`; returns device handle or nullopt |
| `query_kernel_properties(kernel)` | internal | Loads; `zeKernelGetProperties`; returns struct or nullopt |
| `create_kernel(context, device, spirv, name)` | internal | Loads; `zeModuleCreate` from SPIR-V; reads build log on failure; `zeKernelCreate`; destroys log; returns kernel or `unexpected<string>` |
| `load()` | private | `dlopen("libze_loader.so", RTLD_NOW \| RTLD_LOCAL)` and resolves all symbols |
| `resolve(target, symbol)` | private template | `dlsym` into function pointer |
| `read_build_log(log)` | private | Queries size, reads string, destroys log |

---

## 9. `memory.cppm` — `SyclMemory`

`class SyclMemory : public ice::builder::Memory`

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Used by `get_name` |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `SyclMemory(ops)` | ctor | passes string ops to base |
| `~SyclMemory()` | dtor | default |
| copy/move ctor/assign | deleted | |
| `destroy()` | override | `delete this` |
| `get_name(out_name)` | override | Copies `"xpu_caching_allocator"` |

---

## 10. `mem_pool.cppm` — `SyclMemPool`

`class SyclMemPool : public ice::builder::MemPool`

Role: a named pool with two size-class block pools and routing state for `begin_allocate_to_pool` sessions.

### Aliases

```cpp
using RawAllocate = std::function<void*(std::size_t)>;
using RawDeallocate = std::function<void(void*)>;
```

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Status helper |
| `m_pool_id` | `ice::sonic::PoolId` | `{0,0}` | Identity |
| `m_is_user_created` | `bool` | `true` | User vs graph pool |
| `m_allocating` | `bool` | `false` | Currently routing allocations |
| `m_use_on_oom` | `bool` | `false` | Usable as fallback on OOM |
| `m_no_split` | `bool` | `false` | Pool-level split veto; no ABI setter |
| `m_use_count` | `int` | `0` | Ownership/use count; 1 on bind |
| `m_stream_filter` | `TF_StreamFilterFn` | `nullptr` | Host routing predicate |
| `m_filter_data` | `void*` | `nullptr` | Filter user data |
| `m_small_blocks` | `std::unique_ptr<SyclBlockPool>` | null | Small pool |
| `m_large_blocks` | `std::unique_ptr<SyclBlockPool>` | null | Large pool |
| `m_raw_allocate` | `RawAllocate` | empty | Optional custom segment allocation |
| `m_raw_deallocate` | `RawDeallocate` | empty | Optional custom segment free |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `SyclMemPool(ops)` | ctor | Stores ops/status |
| `~SyclMemPool()` | dtor | default |
| copy/move ctor/assign | deleted | |
| `setNoSplit(bool)` | internal | Stores `m_no_split`; no caller |
| `setRawAllocator(alloc, dealloc)` | internal | Stores custom raw hooks; no caller |
| `bind(pool_id, is_user_created)` | internal | Stores id/user flag; `use_count=1`; creates two block pools tagged with id |
| `increment_use()` | internal | `++m_use_count` |
| `matches(TF_Stream*)` | internal | False if `!m_allocating`; true if no filter; else calls filter with `m_filter_data` |
| `is_freeable()` | internal | `use_count == 0` and both block pools have `allocation_count == 0` |
| `destroy()` | override | `delete this` |
| `get_id(out)` | override | Copies `m_pool_id` |
| `use_count(out)` | override | Copies `m_use_count` |
| `begin_allocate_to_pool(filter, data, status)` | override | Fails `k_failed_precondition` if already allocating; stores filter/data; `m_allocating=true` |
| `end_allocate_to_pool(status)` | override | Clears allocating flag/filter/data |
| `release(status)` | override | Fails `k_failed_precondition` if `use_count <= 0`; else decrements |
| `set_use_on_oom(bool, status)` | override | Stores flag |
| `getPoolId()` | internal | const ref |
| `getIsUserCreated()` | internal | flag |
| `getUseOnOom()` | internal | flag |
| `getNoSplit()` | internal | flag |
| `getUseCount()` | internal | count |
| `getSmallBlocks()` | internal | `*m_small_blocks` |
| `getLargeBlocks()` | internal | `*m_large_blocks` |
| `getRawAllocate()` | internal | const ref to hook |
| `getRawDeallocate()` | internal | const ref to hook |

---

## 11. `peer_access.cppm` — `SyclPeerAccess`

Plain class.

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_device_count` | `std::size_t` | `0` | Matrix dimension |
| `m_cache` | `std::vector<int8_t>` | empty | `count*count`; `-1` unknown, `1` yes, `0` no; diagonal `1` |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `reset(device_count)` | internal | Allocates cache with `-1`; sets diagonal to `1` |
| `can_access(device, i, peer, j)` | internal | Reads cache; if `-1`, queries `ext_oneapi_can_access_peer(..., access_supported)` and caches; returns `== 1` |
| `enable(device, i, peer, j)` | internal | Returns false if `can_access` false; if `i != j`, calls `ext_oneapi_enable_peer_access`; returns true |

---

## 12. `platform.cppm` — `SyclPlatform`

### Namespace-scope state

| Name | Type | Default | Meaning |
|---|---|---|---|
| `t_current_device_index` | `inline thread_local int` | `0` | Per-thread current device |

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Status helper |
| `m_native_devices` | `std::vector<sycl::device>` | empty | Enumerated GPUs |
| `m_context` | `sycl::context` | default | Default context of first device's platform |
| `m_peer_access` | `SyclPeerAccess` | — | P2P cache |
| `m_next_device_index` | `std::size_t` | `0` | Round-robin creation cursor |
| `m_level_zero` | `mutable SyclLevelZero` | — | Pointer→device fallback |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `SyclPlatform(ops)` | ctor | Stores ops/status, calls `enumerate_devices()` |
| `~SyclPlatform()` | dtor | default |
| copy/move ctor/assign | deleted | |
| `destroy()` | override | `delete this` |
| `get_device_count(out, status)` | override | Writes `m_native_devices.size()` |
| `create_device_internal(device, status)` | override | Fails `k_not_found` if no devices; selects `m_next_device_index % count`, increments cursor; `SyclDevice::bind`; catches `sycl::exception` |
| `destroy_device_internal(device)` | override | No-op |
| `create_executor_internal(executor, status)` | override | `SyclExecutor::from_handle.bind(m_context, lambda → enable_peer_access)` |
| `destroy_executor_internal(executor)` | override | `SyclExecutor::release()` |
| `get_current_device(out, status)` | override | Writes thread-local index |
| `set_current_device(index, status)` | override | Fails `k_out_of_range` if invalid; stores index |
| `get_device_for_pointer(ptr, out, status)` | override | `find_pointer_device`; fails `k_not_found` if none |
| `can_access_peer(i, j, out, status)` | override | Validates both; calls `m_peer_access.can_access` |
| `get_native_handle(out)` | override | Stores `&m_context` |
| `exchange_device(index)` | internal | Sets current if valid; returns previous |
| `enable_peer_access(i, j)` | internal | Validates; calls `m_peer_access.enable` |
| `getContext()` | internal | const context |
| `getNativeDevice(index)` | internal | `m_native_devices.at(index)` |
| `getDeviceCount()` | internal | count as int |
| `is_valid_index(index)` | private | `0 <= index < count` |
| `find_pointer_device(ptr)` | private | `sycl::get_pointer_device(ptr, context)`; on exception, Level Zero `query_allocation_device` and match native handle |
| `is_integrated(device)` | private | `aspect::ext_oneapi_is_integrated_gpu` |
| `has_gpu(platform, want_integrated)` | private | Platform backend must be Level Zero; any GPU with matching integrated flag |
| `collect_devices(platforms, want_integrated)` | private | Pushes GPUs from first matching platform; returns whether one was selected |
| `enumerate_devices()` | private | Try discrete L0 GPUs, fallback integrated; clears on exception; if non-empty sets context from front platform and initializes peer cache |

Note: `create_device_internal` binds devices round-robin, not by requested index.

---

## 13. `stream.cppm` — `SyclQueueFactory` and `SyclStream`

### `SyclQueueFactory`

Role: creates in-order queues with async error sink and fixed-at-creation profiling/priority.

#### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Builds the queue async handler |

#### Functions

| Function | Kind | Behavior |
|---|---|---|
| `SyclQueueFactory(ops)` | ctor | Stores status helper |
| `create_queue(context, device, priority, error_sink)` | internal | `PROFILE = isRequested() && supportsDevice(device)`; picks `priority_high` (<0), `priority_low` (>0), normal (0); `make_properties(PROFILE, ...)`; returns `shared_ptr<sycl::queue>` |
| `make_properties<Properties...>(profile, extra...)` | private static template | Always includes `in_order`; adds `enable_profiling` if `profile`; adds extra properties |

### `SyclStream`

`class SyclStream : public ice::builder::Stream`

Role: stream wrapper around a shared queue and shared async error sink.

#### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Status helper |
| `m_queue` | `std::shared_ptr<sycl::queue>` | null | Shared queue (pool/owned/native) |
| `m_async_error` | `std::shared_ptr<std::string>` | null | Queue async error sink |
| `m_device_index` | `int` | `-1` | Bound device index |
| `m_priority` | `int32_t` | `0` | Requested priority |
| `m_capturing` | `bool` | `false` | Explicit graph-capture flag |

#### Functions

| Function | Kind | Behavior |
|---|---|---|
| `SyclStream(ops)` | ctor | Stores status helper |
| `~SyclStream()` | dtor | default |
| copy/move ctor/assign | deleted | |
| `bind(queue, async_error, device_index, priority)` | internal | Stores shared queue and error sink + metadata |
| `release()` | internal | Resets shared queue and error sink |
| `destroy()` | override | `delete this` |
| `get_priority(out)` | override | Writes `m_priority` |
| `get_device_index(out)` | override | Writes `m_device_index` |
| `query(out_idle, status)` | override | Unbound → `k_failed_precondition`; else `ext_oneapi_empty()` |
| `synchronize(status)` | override | Unbound → error; else `wait_and_throw()`; catches into status |
| `get_capture_status(out, status)` | override | Active if queue state is `recording` or `m_capturing`; else none |
| `get_native_handle(out)` | override | Stores `m_queue.get()` |
| `setCapturing(bool)` | internal | Stores flag |
| `getNativeQueue()` | internal | `*m_queue` (assumes bound) |
| `getAsyncError()` | internal | `*m_async_error` |
| `getSharedQueue()` | internal | shared queue |
| `getSharedAsyncError()` | internal | shared error sink |
| `getCapturing()` | internal | flag |

---

## 14. `stream_executor.cppm` — `SyclStreamExecutor`

`class SyclStreamExecutor : public ice::builder::StreamExecutor`

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Used by `get_name` |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `SyclStreamExecutor(ops)` | ctor | Passes string ops to base |
| `~SyclStreamExecutor()` | dtor | default |
| copy/move ctor/assign | deleted | |
| `destroy()` | override | `delete this` |
| `get_name(out)` | override | Copies `"XPU"` |

---

## 15. `stream_pool.cppm` — `SyclStreamPool`

Plain class.

### `enum Limits`

| Constant | Value |
|---|---|
| `k_streams_per_priority` | `32` |
| `k_priority_count` | `3` |

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_queues` | `std::vector<std::vector<std::shared_ptr<sycl::queue>>>` | empty | Per-slot 32 queues |
| `m_async_errors` | `std::vector<std::vector<std::shared_ptr<std::string>>>` | empty | Parallel error sinks |
| `m_counters` | `std::vector<std::size_t>` | empty | Round-robin position per slot |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `acquire_into(stream, queues, context, device, device_index, priority)` | internal | Computes slot; lazily fills; `position = counter % 32`; increments counter; `SyclStream::bind` with shared queue/error sink |
| `synchronize(device_index)` | internal | Loops 3 priority levels for that device; skips out-of-range; `wait_and_throw()` every pool queue |
| `priority_level(priority)` | internal | `<0 → 2`, `>0 → 0`, `0 → 1` |
| `slot_index(device_index, priority)` | private | `device * 3 + level`; resizes all three vectors; new counters initialized 0 |
| `ensure_filled(slot, queues, context, device, priority)` | private | If slot non-empty return; reserves 32; creates sinks and 32 queues via factory |

---

## 16. `timer.cppm` — `SyclTimer`

`class SyclTimer : public ice::builder::Timer`

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_start` | `std::optional<sycl::event>` | empty | Start barrier event |
| `m_stop` | `std::optional<sycl::event>` | empty | Stop barrier event |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `SyclTimer()` | ctor | default |
| `~SyclTimer()` | dtor | default |
| copy/move ctor/assign | deleted | |
| `destroy()` | override | `delete this` |
| `nanoseconds(out)` | override | If either event missing → 0; waits stop; reads `command_end` of start/stop; difference (0 if stop < start); no try/catch |
| `setStartEvent(event)` | internal | Moves event into `m_start` |
| `setStopEvent(event)` | internal | Moves event into `m_stop` |

Requires profiling-enabled queues; otherwise `get_profiling_info` throws inside `noexcept`.

---

## 17. `allocator/allocator.cppm` — `SyclAllocator`

`class SyclAllocator : public ice::builder::Allocator`

Role: caching device allocator modeled on PyTorch's `XPUCachingAllocator`, with host-pinned cache, unified allocation, IPC, expandable segments, user pools, stats, trace, snapshots.

### Aliases

```cpp
using PeerAccessCallback = std::function<bool(int, int)>;
using Kind   = SyclAllocatorStats::Kind;
using Action = SyclAllocatorTrace::Action;
```

### `enum Limits`

| Constant | Value | Meaning |
|---|---:|---|
| `k_min_block_size` | 512 | Alignment |
| `k_small_size` | 1 MiB | Small/large split |
| `k_small_buffer` | 2 MiB | Small segment size |
| `k_min_large_alloc` | 10 MiB | Threshold for fixed 20 MiB large segments |
| `k_round_large` | 2 MiB | Large rounding unit |
| `k_large_segment` | 20 MiB | Large segment for <10 MiB |
| `k_large_buffer` | 20 MiB | Oversize slack |

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Status helper |
| `m_context` | `sycl::context` | default | Copied from executor |
| `m_device` | `sycl::device` | default | Bound device |
| `m_device_index` | `int` | `-1` | Device index |
| `m_device_total` | `std::size_t` | `0` | `global_mem_size` |
| `m_default_queue` | `std::optional<sycl::queue>` | empty | Null-stream queue + sync |
| `m_enable_peer` | `PeerAccessCallback` | empty | Platform P2P callback |
| `m_peers` | `std::set<int>` | empty | Enabled peers; write-only |
| `m_small_blocks` | `SyclBlockPool` | `{true,{0,0}}` | Default small pool |
| `m_large_blocks` | `SyclBlockPool` | `{false,{0,0}}` | Default large pool |
| `m_allocated` | `std::map<std::byte*, SyclBlock*>` | empty | Live device blocks by pointer |
| `m_unified` | `std::set<void*>` | empty | Shared allocations |
| `m_deferred_blocks` | `std::set<SyclBlock*>` | empty | Freed during capture (path unreachable) |
| `m_events` | `std::map<sycl::queue*, std::deque<std::pair<sycl::event, SyclBlock*>>>` | empty | Pending barriers per queue |
| `m_registered_pools` | `std::vector<std::reference_wrapper<SyclMemPool>>` | empty | User/graph pools |
| `m_expandable_segments` | `std::vector<std::unique_ptr<SyclExpandableSegment>>` | empty | VA reservations |
| `m_scratch_blocks` | `std::vector<SyclBlock*>` | empty | Reused iteration buffer |
| `m_host_cache` | `std::unique_ptr<SyclHostCache>` | null | Pinned host cache |
| `m_ipc_memory` | `std::unique_ptr<SyclIpcMemory>` | null | IPC export/open |
| `m_stats` | `SyclAllocatorStats` | — | Counters |
| `m_trace` | `SyclAllocatorTrace` | — | Ring buffer + trackers |
| `m_snapshot` | `SyclAllocatorSnapshot` | — | JSON builder |
| `m_memory_fraction` | `double` | `1.0` | Stored fraction |
| `m_allowed_maximum` | `std::size_t` | `0` | `fraction * usable * total` |
| `m_has_fraction` | `bool` | `false` | Enforce limit |
| `m_use_expandable` | `bool` | `false` | Expandable option |
| `m_no_split` | `bool` | `false` | Global no-split |
| `m_use_on_oom` | `bool` | `false` | Global pool OOM fallback |
| `m_max_split_size` | `std::size_t` | `max()` | Split cap |
| `m_garbage_collection_threshold` | `double` | `0.0` | Fraction of `m_allowed_maximum` |
| `m_round_up_power2_divisions` | `std::size_t` | `0` | Power-of-two rounding option |
| `m_pool_sequence` | `std::uint64_t` | `0` | User pool id sequence |
| `m_graph_pool_sequence` | `std::uint64_t` | `0` | Graph pool id sequence |
| `m_active_captures` | `int` | `0` | Capture depth; never incremented |

### Public / override functions

| Function | Kind | Behavior |
|---|---|---|
| `SyclAllocator(ops)` | ctor | Sets status and pools; adds trace tracker that forwards actions to `SyclProfileCollector::recordMemory` |
| `~SyclAllocator()` | dtor | Calls `release()` |
| copy/move ctor/assign | deleted | |
| `bind(context, device, device_index, enable_peer)` | internal | Stores context/device/index/peer; creates default in-order queue, host cache, IPC helper; reads `device_total` |
| `release()` | internal | If no default queue return; sync/free events; release default block pools; deletes metadata for live blocks without freeing VRAM; clears maps/pools, resets host cache/IPC/default queue |
| `destroy()` | override | `delete this` |
| `allocate(size, space, stream, out_memory, status)` | override | Clears out handle, sets size; branches host_pinned → host cache; unified → `aligned_alloc_shared` + track; else `malloc` → sets opaque + payload; on null records OOM stat/trace and fails `k_resource_exhausted`; catches `sycl::exception` |
| `deallocate(memory)` | override | Null-safe; payload → device `free(block)`; else host cache dealloc or unified `sycl::free`; clears opaque/payload |
| `record_stream(memory, stream, status)` | override | Resolves queue; payload 0 → host cache records stream; else adds queue to block's stream uses if different from block's own queue |
| `owns_pointer(pointer, out)` | override | True if `find_allocated_block` finds it or host cache owns it (misses unified/IPC) |
| `get_base_allocation(pointer, out_base, out_size, status)` | override | Finds block; fails `k_not_found`; walks `previous` to segment head; sums chain size from head |
| `empty_cache(status)` | override | `release_cached_blocks(nullopt)` + host cache `empty_cache`; catches |
| `set_memory_fraction(fraction, status)` | override | Validates `[0,1]`; usable 0.94 integrated / 0.98 otherwise; computes allowed maximum; records stats limit |
| `get_memory_fraction(out)` | override | Returns stored fraction |
| `set_option(option, value, status)` | override | Sets expandable/no_split/use_on_oom/max_split_size/GC threshold(percent)/power2 divisions; unknown fails `k_invalid_argument` |
| `get_option(option, out, status)` | override | Reads matching option; unknown fails |
| `get_stats(out_stats, out_success)` | override | Fills stats struct with `largest_free_block()`; `out_success=true` |
| `reset_accumulated_stats()` | override | Resets stats allocated/freed counters, retries, OOM count |
| `reset_peak_stats()` | override | Peak = current; resets largest allocation |
| `get_snapshot(pool_filter, out_snapshot, status)` | override | Starts JSON, adds each head block (previous null) as segments, records trace, appends trace section, assigns Buffer; catches `std::exception` |
| `generate_pool_id(out)` | override | `{0, ++m_pool_sequence}` |
| `create_mem_pool_internal(pool_id, is_user_created, out_pool, status)` | override | Chooses given id, user sequence, or graph sequence; if existing increments use count and returns (does not bind `out_pool`); else binds target `SyclMemPool`, increments use, registers |
| `destroy_mem_pool_internal(pool)` | override | Releases cached blocks for pool id; erases pool from registration |
| `enable_peer_access(peer, status)` | override | Calls `m_enable_peer(device_index, peer)`; fails `k_failed_precondition` if false; inserts into `m_peers` |
| `export_memory(memory, out_handle, status)` | override | Rejects payload 0 and expandable; walks to segment head; calls `m_ipc_memory->export_handle(head, offset, block size, *out_handle)`; catches |
| `open_memory(handle, out_memory, status)` | override | Clears out, `m_ipc_memory->open`, sets size from handle; catches |
| `close_memory(memory, status)` | override | Calls `m_ipc_memory->close`; fails `k_not_found` if false; clears opaque |
| `setCapturing(bool)` | internal | Adjusts `m_active_captures`; inserts deferred events when it hits 0; nothing calls it |
| `getTrace()` | internal | Reference to trace |
| `getDeviceIndex()` | internal | Device index |

### Private helpers

| Function | Behavior |
|---|---|
| `resolve_queue(stream)` | Null/unbound stream (`plugin_data == nullptr`) → `*m_default_queue`; else stream's native queue |
| `find_pool(pool_id)` | Linear scan of `m_registered_pools` for matching id |
| `select_pool(size, stream)` | First registered pool whose `matches(stream)` true; pick its small/large; else default small/large |
| `malloc(requested, stream)` | `process_events` if not capturing; resolve queue; round size; select pool; segment size; take free block; else new segment; else pool fallback; else release cache + retry; carve; GC; return |
| `take_free_block(pool, queue, size)` | Best fit from pool; reject oversize blocks per `m_max_split_size`; reinsert on reject; return nullptr |
| `try_mem_pool_fallback(queue, size, pool&)` | Only from default pool; try registered pools with `use_on_oom` or global use_on_oom; returns block and switches `pool` |
| `allocate_segment(pool, queue, size, allocation_size, is_retry)` | Records retry; enforces fraction on `reserved_bytes + allocation_size`; expandable path for default pool; else primitive alloc + new block; updates segment/reserved stats + trace |
| `allocate_primitive(pool, size)` | User pool raw allocate if set, else `sycl::aligned_alloc_device(512, size, device, context)` |
| `free_primitive(pool, pointer)` | User pool raw deallocate if set, else `sycl::free(pointer, context)` |
| `allocate_expandable(pool, queue, size)` | Finds/maps chunks until block >= size; removes candidate from free set; returns candidate |
| `find_expandable_block(pool, queue, size)` | Search same-queue unmapped blocks for enough contiguous free chunks; else create new `SyclExpandableSegment` and unmapped block inserted into `m_unmapped` |
| `map_block(block, size)` | Maps range on segment; splits remainder; merges; inserts free set; bumps reserved + trace `segment_map`; returns success |
| `unmap_block(block)` | Unmaps aligned range; splits before/after; makes block unmapped; merges; inserts into `m_unmapped`; removes allocation count; decreases reserved; trace |
| `should_split(block, size)` | `no_split`/pool no_split → false; small or expandable → remainder >= 512; large → size < max_split and remainder > 1 MiB |
| `carve_block(found, size, requested)` | Splits if needed, reusing found as remainder and creating requested block; maintains split stats; marks allocated; inserts `m_allocated`; updates allocation/active bytes stats; trace `alloc`; returns block |
| `free(block)` | Marks unallocated, erases map, stats decrease, trace `free_requested`; no stream uses → `free_block`; capture → deferred; else `insert_events` |
| `free_block(block)` | Merges prev/next; inserts into free set; adjusts split stats; decreases active stats; trace `free_completed` |
| `try_merge(target, source, pool)` | Requires source non-null, free, same mapped state; links; adds size; erases source from appropriate set; deletes source; returns subsumed size |
| `insert_events(block)` | Moves stream uses; for each queue increments event count and pushes `{queue.ext_oneapi_submit_barrier(), &block}` into `m_events[queue]` |
| `insert_deferred_events()` | Converts all `m_deferred_blocks` into events and clears set |
| `process_events()` | Inserts deferred; drains completed front events per queue; decrements count; frees at 0; erases empty queues |
| `synchronize_and_free_events(pool_id)` | Inserts deferred; waits each matching event; frees at 0; erases completed entries and empty queues |
| `release_block(block)` | Trace `segment_free`; frees primitive; decrements pool allocation count; erases from set; decreases segment/reserved stats; deletes block |
| `release_blocks(pool)` | Collects expandable or unsplit blocks; unmaps expandable / releases others |
| `release_cached_blocks(pool_id)` | Syncs events + default queue; releases default small/large when filter null or default; for registered pools matching filter with use count 0, releases their pools |
| `garbage_collect()` | If fraction + threshold set: while reserved > threshold, release unsplit non-expandable blocks from both default pools |
| `for_each_block<Visitor>(filter, visitor)` | Visits default pools, matching registered pools, and matching allocated blocks |
| `find_allocated_block(pointer)` | `m_allocated.upper_bound(pointer)`, step back, range-check against block pointer+size |
| `largest_free_block()` | Max size in default small/large free sets only |
| `round_size(size)` | Align to 512; optional power-of-two-division rounding above 1024 |
| `round_up_power2_division(size, divisions)` | Power-of-two subdivision rounding |
| `segment_size_for(size)` | `<=1 MiB → 2 MiB`; `<10 MiB → 20 MiB`; else round up to 2 MiB multiple |
| `same_pool(a, b)` | Compares `first` and `second` |
| `out_of_memory_message(size)` | Formats OOM text with device, total, allocated, reserved |

---

## 18. `allocator/block.cppm`

### `SyclBlock`

Plain linked-list node describing a contiguous range of a segment.

#### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_queue` | `sycl::queue*` | `nullptr` | Creating queue / free-set key |
| `m_size` | `std::size_t` | `0` | Current usable size |
| `m_requested_size` | `std::size_t` | `0` | Original request |
| `m_pool` | `SyclBlockPool*` | `nullptr` | Owning size-class pool |
| `m_pointer` | `std::byte*` | `nullptr` | Block start address |
| `m_allocated` | `bool` | `false` | Handed to caller |
| `m_mapped` | `bool` | `true` | Backing physical memory attached |
| `m_previous` | `SyclBlock*` | `nullptr` | Previous address-adjacent block |
| `m_next` | `SyclBlock*` | `nullptr` | Next address-adjacent block |
| `m_event_count` | `int` | `0` | Pending barrier count |
| `m_expandable_segment` | `SyclExpandableSegment*` | `nullptr` | Set for expandable blocks |
| `m_stream_uses` | `std::set<sycl::queue*>` | empty | Queues that recorded use |

#### Functions

| Function | Behavior |
|---|---|
| `SyclBlock(queue, size, pool, pointer)` | Full constructor |
| `SyclBlock(queue, size)` | Key constructor for ordered-set lookups (pointer null) |
| `addStreamUse(queue)` | Inserts queue into stream uses |
| `setSize(size)` | Setter |
| `setRequestedSize(size)` | Setter |
| `setPointer(pointer)` | Setter |
| `setAllocated(bool)` | Setter |
| `setMapped(bool)` | Setter |
| `setPrevious(ptr)` | Setter |
| `setNext(ptr)` | Setter |
| `setEventCount(int)` | Setter |
| `setExpandableSegment(seg)` | Setter |
| `getQueue()` | Getter |
| `getSize()` | Getter |
| `getRequestedSize()` | Getter |
| `getPool()` | Getter |
| `getPointer()` | Getter |
| `getAllocated()` | Getter |
| `getMapped()` | Getter |
| `getPrevious()` | Getter |
| `getNext()` | Getter |
| `getEventCount()` | Getter |
| `getExpandableSegment()` | Getter |
| `getStreamUses()` | Mutable ref to stream-use set |
| `is_split()` | `previous != nullptr \|\| next != nullptr` |
| `is_free()` | `!allocated && event_count == 0 && stream_uses.empty()` |
| `splice(before, after)` | Links this node between neighbors and updates both neighbors' links |

No members in either comparator.

### `SyclBlockSizeLess`

| Function | Behavior |
|---|---|
| `operator()(left, right)` | Orders by `(queue pointer, size, pointer)` |

### `SyclBlockAddressLess`

| Function | Behavior |
|---|---|
| `operator()(left, right)` | Orders by `(queue pointer, pointer)` |

---

## 19. `allocator/block_pool.cppm` — `SyclBlockPool`

### Aliases

```cpp
using SizeOrderedSet    = std::set<SyclBlock*, SyclBlockSizeLess>;
using AddressOrderedSet = std::set<SyclBlock*, SyclBlockAddressLess>;
```

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_is_small` | `bool` | — | Size class |
| `m_owner` | `ice::sonic::PoolId` | — | Owner id; `{0,0}` default |
| `m_allocation_count` | `int` | `0` | Live segments |
| `m_blocks` | `SizeOrderedSet` | empty | Free mapped blocks |
| `m_unmapped` | `AddressOrderedSet` | empty | Free unmapped expandable blocks |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `SyclBlockPool(is_small, owner)` | ctor | Stores class/owner |
| `~SyclBlockPool()` | dtor | Deletes all blocks in both sets |
| copy/move ctor/assign | deleted | |
| `addAllocation()` | internal | Increments allocation count |
| `getIsSmall()` | internal | flag |
| `getOwner()` | internal | pool id |
| `getAllocationCount()` | internal | count |
| `getBlocks()` | internal | free mapped set |
| `getUnmapped()` | internal | free unmapped set |
| `remove_allocation()` | internal | Decrements count if >0 |
| `is_default()` | internal | owner `{0,0}` |
| `take_best_fit(queue, size, use_expandable)` | internal | `lower_bound` on key `(queue,size)`; rejects other queue; skips expandable blocks when `!use_expandable`; erases and returns block or nullptr |

---

## 20. `allocator/expandable_segment.cppm` — `SyclExpandableSegment`

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_context` | `sycl::context` | — | Allocation context |
| `m_device` | `sycl::device` | — | Target device |
| `m_segment_size` | `std::size_t` | — | Chunk size (multiple of granularity) |
| `m_max_handles` | `std::size_t` | `0` | `ceil(device_total * 1.125 / segment_size)` |
| `m_base` | `std::uintptr_t` | `0` | Reserved virtual base |
| `m_handles` | `std::vector<std::optional<sycl::ext::oneapi::experimental::physical_mem>>` | empty | Physical chunk per index |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `SyclExpandableSegment(context, device, segment_size)` | ctor | Queries minimum granularity; validates `segment_size % granularity`; computes max handles; `reserve_virtual_mem`; validates base non-zero and aligned; throws on failure |
| `~SyclExpandableSegment()` | dtor | Unmaps every non-null handle, then `free_virtual_mem(base, segment_size * max_handles)` |
| copy/move ctor/assign | deleted | |
| `getPointer()` | internal | `reinterpret_cast<std::byte*>(m_base)` |
| `getSize()` | internal | `m_max_handles * m_segment_size` (full VA reservation) |
| `map(span range)` | internal | Outward chunk alignment; resizes handles; per chunk constructs `physical_mem` and maps full chunk read-write; on exception resets current, unmaps rollback chunks, trims, returns empty range |
| `unmap(span range)` | internal | Inward chunk alignment; if none fully covered returns `{data,0}`; unmaps each chunk; trims; returns unmapped chunk-aligned range |
| `unmap_handle(index)` | private | `experimental::unmap(base + index*S, S, context)` then resets handle |
| `trim_handles()` | private | Pops trailing empty optionals |
| `segment_count(size)` | private | Ceil division by `m_segment_size` |
| `segment_left(pointer)` | private | Floor `(pointer - base) / S` |
| `segment_right(pointer)` | private | Ceil `(pointer - base) / S` |
| `range_of(begin, end)` | private | Span `{base + S*begin, S*(end-begin)}` |

---

## 21. `allocator/host_cache.cppm` — `SyclHostCache`

### `enum Alignment`

| Constant | Value |
|---|---:|
| `k_host_alignment` | `512` |

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_context` | `sycl::context` | — | Allocation context |
| `m_free` | `std::map<std::size_t, std::vector<void*>>` | empty | Free buckets keyed by rounded size |
| `m_sizes` | `std::unordered_map<void*, std::size_t>` | empty | Pointer → rounded size |
| `m_pending_streams` | `std::unordered_map<void*, std::set<sycl::queue*>>` | empty | Recorded streams per pointer |
| `m_outstanding` | `std::unordered_map<void*, int>` | empty | Remaining barriers per pointer |
| `m_events` | `std::vector<std::pair<sycl::event, void*>>` | empty | Pending barriers |
| `m_reserved_bytes` | `std::size_t` | `0` | Sum of rounded allocations |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `SyclHostCache(context)` | ctor | Stores context |
| `~SyclHostCache()` | dtor | `release_all()` |
| copy/move ctor/assign | deleted | |
| `allocate(size)` | internal | `process_events`; round to `bit_ceil(max(size,512))`; pop bucket or `aligned_alloc_host`; on null empty cache + retry; track size/reserved |
| `record_stream(pointer, queue)` | internal | If pointer tracked, insert queue into pending set |
| `deallocate(pointer)` | internal | If unknown false; if no pending streams push to free bucket; else emit one barrier per queue, set outstanding count; true |
| `owns(pointer)` | internal | `m_sizes.contains(pointer)` |
| `empty_cache()` | internal | `process_events`; free every pointer in every free bucket; clear buckets |
| `getReservedBytes()` | internal | `m_reserved_bytes` |
| `process_events()` | private | Erase completed barriers; decrement outstanding; at zero push pointer to free bucket |
| `release_all()` | private noexcept | Free every tracked pointer; clear maps |

---

## 22. `allocator/ipc_memory.cppm` — `SyclIpcMemory`

### `enum Header`

| Constant | Value |
|---|---:|
| `k_handle_version` | `1` |
| `k_handle_type_device_malloc` | `0` |
| `k_header_size` | `3 + sizeof(int64_t)` = 11 |

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_context` | `sycl::context` | — | Context |
| `m_device` | `sycl::device` | — | Device |
| `m_opened` | `std::unordered_map<std::string, std::pair<void*, int>>` | empty | Handle key → `{base, refcount}` |
| `m_pointer_keys` | `std::unordered_multimap<void*, std::string>` | empty | Returned pointer → handle key |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `SyclIpcMemory(context, device)` | ctor | Stores context/device |
| `~SyclIpcMemory()` | dtor | `close_all()` |
| copy/move ctor/assign | deleted | |
| `export_handle(segment_base, offset, allocation_size, out_handle)` | internal | Calls `ipc_memory::get(segment_base, context)`; checks `handle_data.size() + header <= 128` else `length_error`; writes version/type/size/offset/bytes; sets `data_size` and `allocation_size` |
| `open(handle)` | internal | Validates version/type; full handle bytes as key; opens once per key and refcounts; returns `base + offset`; records pointer→key |
| `close(pointer)` | internal | Looks up pointer key; erases pointer; decrements refcount; closes SYCL handle at 0 and erases entry; false if unknown |
| `close_all()` | private noexcept | Calls `ipc_memory::close` for each opened base ignoring exceptions; clears maps |

---

## 23. `allocator/pluggable_allocator.cppm` — `SyclPluggableAllocator`

`class SyclPluggableAllocator : public ice::builder::Allocator`

Not registered in `SyclPluginRegistry`; present as a forwarding shape for a future pluggable allocator slot.

### Aliases

```cpp
using AllocateFunction     = std::function<void*(std::size_t, int, sycl::queue*)>;
using DeallocateFunction   = std::function<void(void*, std::size_t, int, sycl::queue*)>;
using RecordStreamFunction = std::function<void(void*, sycl::queue*)>;
```

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_status` | `SyclStatus` | — | Status helper |
| `m_allocate` | `AllocateFunction` | empty | Custom allocate |
| `m_deallocate` | `DeallocateFunction` | empty | Custom deallocate |
| `m_record_stream` | `RecordStreamFunction` | empty | Custom stream record |
| `m_device_index` | `int` | `-1` | Device passed to callbacks |
| `m_default_queue` | `std::optional<std::reference_wrapper<sycl::queue>>` | empty | Null-stream fallback |
| `m_metadata` | `std::unordered_map<void*, std::pair<std::size_t, sycl::queue*>>` | empty | Pointer → `{size, queue}` |
| `m_pool_sequence` | `std::uint64_t` | `0` | Pool id sequence |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `SyclPluggableAllocator(ops)` | ctor | Stores ops/status |
| `~SyclPluggableAllocator()` | dtor | default |
| copy/move ctor/assign | deleted | |
| `setFunctions(alloc, dealloc)` | internal | Stores allocate/deallocate callbacks |
| `setRecordStream(fn)` | internal | Stores record-stream callback |
| `bind(device_index, default_queue)` | internal | Stores index and reference to default queue |
| `destroy()` | override | `delete this` |
| `allocate(size, space, stream, out, status)` | override | Device only and `m_allocate` set else `k_unimplemented`; resolve queue; call allocate; null → `k_resource_exhausted`; record metadata; set opaque/size |
| `deallocate(memory)` | override | Looks up metadata; calls `m_deallocate(ptr, size, device, queue)`; erases; clears opaque |
| `record_stream(memory, stream, status)` | override | Calls `m_record_stream(ptr, queue)` if set |
| `owns_pointer(pointer, out)` | override | Contains in metadata |
| `get_base_allocation(pointer, base, size, status)` | override | Metadata lookup; fail `k_not_found`; returns pointer/size |
| `empty_cache(status)` | override | `fail_unimplemented` |
| `set_memory_fraction(fraction, status)` | override | `fail_unimplemented` |
| `get_memory_fraction(out)` | override | `1.0` |
| `set_option(option, value, status)` | override | `fail_unimplemented` |
| `get_option(option, value, status)` | override | `fail_unimplemented` |
| `get_stats(out, success)` | override | `out_success = false` |
| `reset_accumulated_stats()` | override | No-op |
| `reset_peak_stats()` | override | No-op |
| `get_snapshot(filter, out, status)` | override | `fail_unimplemented` |
| `generate_pool_id(out)` | override | `{0, ++m_pool_sequence}` |
| `create_mem_pool_internal(...)` | override | `fail_unimplemented` |
| `destroy_mem_pool_internal(pool)` | override | No-op |
| `enable_peer_access(peer, status)` | override | `fail_unimplemented` |
| `export_memory(...)` | override | `fail_unimplemented` |
| `open_memory(...)` | override | `fail_unimplemented` |
| `close_memory(...)` | override | `fail_unimplemented` |
| `resolve_queue(stream)` | private | Unbound/null stream → default queue if set else nullptr; else stream queue |

---

## 24. `allocator/snapshot.cppm` — `SyclAllocatorSnapshot`

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_scratch_text` | `std::string` | empty | JSON text being built |
| `m_first_segment` | `bool` | `true` | Comma state |
| `m_total_active` | `std::size_t` | `0` | Sum of active segment sizes |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `begin(device_index)` | internal | Resets text with `{"device":N,"segments":[`; resets flags/total |
| `add_segment(head)` | internal | Skips if `head.previous` is mapped; emits segment object (address, queue, is_large, is_expandable, pool id, blocks array, totals); walks mapped `next` chain; sums active |
| `finish(trace)` | internal | Appends `,"trace":[...]` from trace entries; closes `]}`; returns `string_view` |
| `getTotalActive()` | internal | Returns total active bytes |

---

## 25. `allocator/stats.cppm` — `SyclAllocatorStats`

### Enums and aliases

```cpp
enum class Kind : uint8_t {
    allocation, segment, active, inactive_split,
    allocated_bytes, reserved_bytes, active_bytes,
    inactive_split_bytes, requested_bytes, count
};
enum class Scope : uint8_t { aggregate, small_pool, large_pool, count };
using Entry = std::array<int64_t, 4>;
enum Slot : size_t { k_current, k_peak, k_allocated, k_freed };
enum Extent : size_t { k_scope_count = size_t(Scope::count) };
```

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_entries` | `std::array<Entry, size_t(Kind::count)*k_scope_count>` | zero | Cell per kind × scope |
| `m_alloc_retries` | `int64_t` | `0` | Retry count |
| `m_out_of_memory_count` | `int64_t` | `0` | OOM count |
| `m_largest_alloc_size` | `int64_t` | `0` | Largest request |
| `m_bytes_limit` | `std::optional<int64_t>` | empty | Reported limit |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `setBytesLimit(limit)` | internal | Stores optional limit |
| `getCurrent(kind)` | internal | Aggregate current value |
| `getPeak(kind)` | internal | Aggregate peak |
| `getAllocRetries()` | internal | retry count |
| `getOutOfMemoryCount()` | internal | OOM count |
| `increase(kind, small_pool, amount)` | internal | Applies `+amount` to aggregate and small/large scope |
| `decrease(kind, small_pool, amount)` | internal | Applies `-amount` |
| `record_alloc_retry()` | internal | Increments retries |
| `record_out_of_memory()` | internal | Increments OOM count |
| `observe_allocation_size(size)` | internal | Updates max observed request |
| `reset_accumulated()` | internal | Zeroes allocated/freed slots for all entries, retries, OOM count |
| `reset_peak()` | internal | Peak = current for all entries; resets largest to 0 |
| `fill(out_stats, largest_free_block)` | internal | Resets struct then maps counters and optional limit |
| `entry(kind, scope)` | private | Indexes cell array |
| `apply(kind, scope, amount)` | private | Adds to current, updates peak, increments allocated or freed counter |

---

## 26. `allocator/trace.cppm` — `SyclAllocatorTrace`

### `enum Action`

`alloc`, `free_requested`, `free_completed`, `segment_alloc`, `segment_free`, `segment_map`, `segment_unmap`, `snapshot`, `out_of_memory`.

### Aliases

```cpp
using Entry   = std::tuple<Action, std::uintptr_t, std::size_t, sycl::queue*, ice::sonic::PoolId>;
using Tracker = std::function<void(const Entry&)>;
```

### Member variables

| Member | Type | Default | Meaning |
|---|---|---|---|
| `m_enabled` | `bool` | `false` | Ring buffer recording; never enabled |
| `m_max_entries` | `std::size_t` | `0` | Ring size; never set via ABI |
| `m_next` | `std::size_t` | `0` | Next write slot |
| `m_entries` | `std::vector<Entry>` | empty | Ring buffer |
| `m_trackers` | `std::vector<Tracker>` | empty | Always invoked |

### Functions

| Function | Kind | Behavior |
|---|---|---|
| `addTracker(tracker)` | internal | Appends tracker |
| `setMaxEntries(max)` | internal | Sets capacity; clears buffer; resets cursor |
| `setEnabled(bool)` | internal | Stores flag |
| `getEnabled()` | internal | Returns flag |
| `record(action, address, size, queue, pool)` | internal | Builds entry; calls every tracker unconditionally; if enabled and capacity >0, appends or overwrites ring slot and advances `m_next` |
| `for_each(visitor)` | internal template | Iterates ring oldest→newest `(m_next + i) % size` |
| `action_name(action)` | internal | Returns string for action (`"oom"` for out_of_memory) |

---

## 27. Cross-file enums, aliases and namespace variables

### Namespace-scope variables

| Name | Type | File |
|---|---|---|
| `t_current_device_index` | `inline thread_local int` | `platform.cppm` |
| `t_current_streams` | `inline thread_local std::vector<SyclCurrentStream>` | `executor.cppm` |

### Enum summaries

| Enum | Values |
|---|---|
| `SyclStreamPool::Limits` | `k_streams_per_priority = 32`, `k_priority_count = 3` |
| `SyclAllocator::Limits` | 512, 1 MiB, 2 MiB, 10 MiB, 2 MiB, 20 MiB, 20 MiB |
| `SyclIpcMemory::Header` | version 1, type 0, header size 11 |
| `SyclHostCache::Alignment` | `k_host_alignment = 512` |
| `SyclAllocatorStats::Kind` | allocation, segment, active, inactive_split, allocated_bytes, reserved_bytes, active_bytes, inactive_split_bytes, requested_bytes, count |
| `SyclAllocatorStats::Scope` | aggregate, small_pool, large_pool, count |
| `SyclAllocatorStats::Slot` | current, peak, allocated, freed |
| `SyclAllocatorTrace::Action` | alloc, free_requested, free_completed, segment_alloc, segment_free, segment_map, segment_unmap, snapshot, out_of_memory |

### Alias list

| Alias | Underlying |
|---|---|
| `SyclCurrentStream` | `tuple<shared_ptr<sycl::queue>, shared_ptr<std::string>, int32_t>` |
| `SyclExecutor::PeerAccessCallback` | `function<bool(int,int)>` |
| `SyclMemPool::RawAllocate` | `function<void*(size_t)>` |
| `SyclMemPool::RawDeallocate` | `function<void(void*)>` |
| `SyclAllocator::PeerAccessCallback` | `function<bool(int,int)>` |
| `SyclAllocator::Kind` | `SyclAllocatorStats::Kind` |
| `SyclAllocator::Action` | `SyclAllocatorTrace::Action` |
| `SyclBlockPool::SizeOrderedSet` | `set<SyclBlock*, SyclBlockSizeLess>` |
| `SyclBlockPool::AddressOrderedSet` | `set<SyclBlock*, SyclBlockAddressLess>` |
| `SyclAllocatorStats::Entry` | `array<int64_t,4>` |
| `SyclAllocatorTrace::Entry` | tuple action/address/size/queue/pool |
| `SyclAllocatorTrace::Tracker` | `function<void(const Entry&)>` |
| `SyclPluggableAllocator::AllocateFunction` | `function<void*(size_t,int,sycl::queue*)>` |
| `SyclPluggableAllocator::DeallocateFunction` | `function<void(void*,size_t,int,sycl::queue*)>` |
| `SyclPluggableAllocator::RecordStreamFunction` | `function<void(void*,sycl::queue*)>` |

---

## 28. External dependencies used by this module

| Dependency | Used for |
|---|---|
| `aten_xpu_intern:ops_table.cppm` | `SyclOpsTable` host/plugin ops tables |
| `aten_xpu_intern:status.cppm` | `SyclStatus`, async handler, status failures |
| `aten_xpu_intern:profile_collector.cppm` | Copy/fill/callback/memory activity records |
| `aten_xpu_intern:profile_activity.cppm` | `SyclProfileActivity::Kind` |
| `aten_xpu_extern_random_generator` | `SyclPhiloxState`, `SyclRandomGenerator` |
| `aten_xpu_extern_grappler:device_graph` | Calls `SyclStream::setCapturing` |
| `aten_xpu_extern_registration` | Registry prototypes and `create` lambdas |
| `aten_xpu_extern_kernel:context` | `SyclKernelContext::getQueue` returns stream native queue |
| `include/c/extern/stream_executor/*.h` | C structs/vtables |
| `include/cc/ice/extern/stream_executor/builder` | `ice::builder::*` bases + generated vtable lambdas |
| `include/cc/ice/extern/stream_executor/sonic` | `ice::sonic::*` caller wrappers |
| `include/cc/ice/runtime/builder/runtime.cppm` | `plugin_data` handle, `from_handle`, `wrap` |
| `include/cc/ice/runtime/sonic/runtime.cppm` | Caller handle/ops holder |
| SYCL runtime | queues, events, memory, virtual memory, IPC, profiling |

---

## 29. Known dead state / sharp edges (reference)

| Item | Status |
|---|---|
| `SyclEvent::m_reusable` | Written, never read |
| `SyclAllocator::m_active_captures`, `setCapturing`, `m_deferred_blocks` | Capture hook never called; deferred path unreachable |
| `SyclAllocator::m_peers` | Written, never read |
| `SyclAllocatorTrace::m_enabled`, `m_max_entries` | No ABI setters; ring buffer always empty; trackers still run |
| `SyclMemPool::m_no_split` setter | No ABI slot |
| `SyclMemPool::m_raw_allocate`/`m_raw_deallocate` setters | No ABI slot |
| `SyclPluggableAllocator` | Compiled/exported, never registered or created |
| `SyclTimer::nanoseconds` | `noexcept`, unguarded profiling read |
| `SyclExecutor::blocking_copy` | Fresh queue ignores caller stream ordering |
| `SyclAllocator::create_mem_pool_internal` existing pool | Increments count, does not bind caller handle |
| `SyclAllocator::destroy_mem_pool_internal` | Ignores `use_count` |
| `SyclAllocator::owns_pointer` | Misses unified/IPC pointers |
| `SyclPlatform::create_device_internal` | Round-robin device binding, not index-based |
| `t_current_streams` | Process-wide inline thread_local, shared across executors |
| Block `m_queue` | Raw pointer; queue must outlive cached blocks |
| `SyclAllocator::release` | Deletes metadata for live blocks without freeing their VRAM |
