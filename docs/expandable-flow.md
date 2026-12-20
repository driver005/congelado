# Expandable segments — simple flow

Expandable is enabled in these diagrams.

## Allocate

```mermaid
flowchart TD
    A["allocate(size)"] --> B["round size to 512 bytes<br/>pick small or large pool"]
    B --> C{"free mapped block<br/>big enough on this stream?"}
    C -->|"yes"| F["use that block"]
    C -->|"no"| D{"unmapped VA space<br/>big enough on this stream?"}
    D -->|"yes"| E["map chunks<br/>allocate VRAM"]
    D -->|"no"| N["new expandable segment<br/>reserve VA"]
    N --> E
    E --> F
    F --> G["split off your block<br/>remainder stays free"]
    G --> H["return device pointer"]
```

If mapping a chunk fails: release cached chunks, retry once, else OOM.

## Clear cache

```mermaid
flowchart TD
    A["empty_cache()"] --> B["wait recorded barriers"]
    B --> C["scan free mapped blocks"]
    C --> D{"whole chunk<br/>fully free?"}
    D -->|"no"| E["keep mapped"]
    D -->|"yes"| F["unmap chunk<br/>return VRAM to driver"]
    F --> G["block becomes unmapped<br/>VA stays reserved"]
```

## The only two states

| Mapped | Unmapped |
|---|---|
| VRAM attached, usable by GPU | VA reserved only, no VRAM; access faults |

- `allocate` maps chunks before handing out a pointer.
- `empty_cache` unmaps fully free chunks.
- A later `allocate` maps the same VA again with fresh VRAM.
- VA is released only when the allocator is destroyed.
