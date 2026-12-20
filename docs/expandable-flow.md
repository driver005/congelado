# Expandable segments — simple flow

Expandable is enabled for the default pools. Custom pools use normal segments.

## Allocate

```mermaid
flowchart TD
    A["allocate(size)"] --> B["round size to 512 bytes<br/>pick pool: active custom pool if filter matches,<br/>else default small or large"]
    B --> P{"default pool?"}
    P -->|"no: custom pool"| CP["normal segment path<br/>not expandable"]
    CP --> G["split off your block<br/>remainder stays free"]
    P -->|"yes"| C{"free mapped block<br/>big enough on this stream?"}
    C -->|"yes"| F["use that block"]
    C -->|"no"| D{"unmapped VA space<br/>big enough on this stream?"}
    D -->|"yes"| E["map chunks<br/>allocate VRAM"]
    D -->|"no"| N["new expandable segment<br/>reserve VA"]
    N --> E
    E --> F
    F --> G
    G --> H["return device pointer"]
```

If mapping a chunk fails: release cached chunks, retry once, else OOM.

## Clear cache

```mermaid
flowchart TD
    A["empty_cache()"] --> B["wait recorded barriers"]
    B --> C["scan free blocks in pools<br/>default small/large + custom pools with use_count 0"]
    C --> P{"normal block?<br/>custom pool or non-expandable"}
    P -->|"yes"| Q{"whole segment<br/>unsplit free?"}
    Q -->|"yes"| R["free whole segment<br/>VA and VRAM released"]
    Q -->|"no"| S["skip: live neighbours keep segment"]
    P -->|"no: expandable default pool"| D{"whole chunk<br/>fully free?"}
    D -->|"no"| E["keep mapped"]
    D -->|"yes"| F["unmap chunk<br/>return VRAM to driver"]
    F --> G["block becomes unmapped<br/>VA stays reserved"]
```

## Custom pool setup

```mermaid
flowchart TD
    A["allocator.create_mem_pool_internal(id, is_user_created, pool)"] --> B["register pool<br/>pool gets own small/large blocks"]
    B --> C["pool.begin_allocate_to_pool(filter)"]
    C --> D["matching allocations go to this pool<br/>only normal segments"]
    D --> E["pool.end_allocate_to_pool()"]
    E --> F["allocations return to default pool"]
    F --> G["free all blocks in pool"]
    G --> H["allocator.destroy_mem_pool_internal(pool)"]
    H --> I["pool.destroy()"]
```

Custom pools:

- are never expandable (`pool.is_default()` false);
- route only while `begin_allocate_to_pool` is active;
- must outlive every block allocated from them;
- when freed, release only whole unsplit segments, like non-expandable blocks.

## The only two expandable states

| Mapped | Unmapped |
|---|---|
| VRAM attached, usable by GPU | VA reserved only, no VRAM; access faults |

- `allocate` maps chunks before handing out a pointer.
- `empty_cache` unmaps fully free chunks.
- A later `allocate` maps the same VA again with fresh VRAM.
- VA is released only when the allocator is destroyed.
