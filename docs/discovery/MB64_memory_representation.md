# MB64 In-Memory Level Representation

This document describes how Mario Builder 64 (MB64) represents levels in memory — the data structures the MB64 renderer consumes and produces at runtime.

## Renderer Architecture

MB64 renders levels using the **F3DEX2 microcode** on real N64 hardware (or emulated). This is a fundamentally different rendering path from coopdx's PC-native renderer, which is descended from `sm64-port`.

The renderer divergence means:
- MB64 uses N64-specific display lists, RDP textures, and triangle/quad primitives
- coopdx uses PC GPU-native formats (likely OpenGL/DirectX/Vulkan)
- Direct struct compatibility between the two renderers is **not** expected

> See [`sm64-mb64-notes-and-annotations.md`](sm64-mb64-notes-and-annotations.md) for the full in-memory struct layout (§3) and renderer code walkthrough (§5).

## Key In-Memory Structures

### Face Culling (User-Placed Blocks)

MB64 generates geometry from user-placed blocks at **runtime**. When the level is loaded and rendered, MB64 analyzes adjacent blocks and removes internal faces that will never be visible using `should_cull()`, `get_faceshape()`, and `get_side_class()` per-block comparisons. This produces optimized geometry where only exposed surfaces are rendered during terrain display list generation.

> **Converter implication**: The converter must either replicate face culling on the coopdx side, or MB64's terrain poly definitions can be used as input to coopdx's collision generation. The prior researcher's attempt hit the "floor geo not activating collisions" problem — likely a misalignment between MB64's face-culled collision data and coopdx's collision surface expectations.

### Custom Block Themes

MB64 ships many custom block themes beyond stock SM64 textures. Each theme is a tile/texture set. Custom themes mean:
- MB64 has texture atlases or tile theme descriptors not present in stock SM64
- Block IDs in the .mb64 format may map to theme-local texture indices
- These themes must be ported to coopdx as reusable mod assets (Strategy B's approach)

### Custom Objects (Novel Behaviors)

MB64 defines **custom object types** with novel behaviors that do not exist in coopdx. The canonical examples are:
- **Red/Blue coin boxes** — colored variants of the standard coin box with different behavior
- MB64 may also define other objects with custom behavior scripts (Rex, Podoboo, Crablet, Chicken, etc.)

These cannot be mapped 1:1 to stock SM64 objects. Strategy B handles this by porting MB64-specific objects into coopdx as reusable mod assets once, then wiring them up per-level in the converter.

### Custom Behavior Scripts

MB64 object behaviors are written in SM64's behavior script language (bhvScript). Custom behaviors extend or replace stock behaviors. See [`sm64-mb64-notes-and-annotations.md`](sm64-mb64-notes-and-annotations.md) for:
- How custom behaviors are stored (compiled into ROM, not in .mb64 files)
- How behavior IDs are assigned (sequential enum values in `data.h`; no collision with coopdx which is a separate binary)
- List of known MB64-specific behavior scripts (annotations §4.4.3)

## Critical Unknowns

- [x] **Exact struct names and field layouts for the in-memory level representation** — RESOLVED: Fully documented in annotations §3. Key structs: `mb64_tile` (4-byte bitfield), `mb64_obj` (8 bytes), `mb64_grid_obj` (12-bit u16), `mb64_terrain_poly`, `mb64_terrain`, `mb64_material`, `mb64_object_info`, `mb64_custom_theme`, `mb64_comptraj`.
- [x] **How face culling is implemented** — RESOLVED: Per-block comparison using `should_cull()`, `get_faceshape()`, and `get_side_class()` during terrain display list generation. See annotations §4.2.
- [x] **What texture descriptor format MB64 uses** — RESOLVED: `mb64_material` struct: `Gfx *gfx` (RDP display list pointer), `u8 type` (MAT_OPAQUE through MAT_SCREEN), `TerrainData col` (collision surface type). See annotations §3.6.
- [x] **How object spawn data is structured** — RESOLVED: `mb64_obj` struct (8 bytes: bparam, x, y, z, type, rot, imbue, pad). Type indexes into `mb64_object_type_list[]`. See annotations §2.6, §4.4.
- [x] **Whether MB64 uses any compressed or run-length-encoded geometry data** — RESOLVED: No compression. Raw tile array sorted by `(type, mat)` for efficient indexed access. Collision generated on demand from terrain polys. See annotations §2.5.

## Additional Resolved Items

- **Custom behavior storage**: Custom behaviors are compiled into the MB64 ROM, not stored in `.mb64` files. This means `.mb64` files only contain references (behavior IDs), not the behavior code itself.
- **Behavior ID collision with coopdx**: No collision risk. MB64 and coopdx are separate binaries with their own behavior registries. MB64 behavior IDs are sequential enums in `data.h`.
- **MB64-specific behavior list**: Documented in annotations §4.4.3. Includes Rex, Podoboo, Crablet, Chicken, and other MB64-specific object types.

## Relation to Strategy B Converter

The converter reads MB64's on-disk format through FatFs `f_read`. Because the two renderers are incompatible, the converter must:
1. Decode MB64's level data from .mb64 (header → tile array → object array)
2. Map each element (geometry, collision, textures, objects) to coopdx-native equivalents
3. Emit a coopdx mod where MB64-specific systems (face culling, custom themes, custom objects) are implemented on the coopdx side

The two symptoms that killed the prior attempt were renderer-side problems: **skybox not painting** and **floor geo not activating collisions**. Strategy B avoids these by letting coopdx's renderer do all the drawing with coopdx-native data.
