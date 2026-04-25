# Plan: Produce sm64-mb64-notes-and-annotations.md

## Context

The existing discovery docs (`MB64_format.md` and `MB64_memory_representation.md`) contain several unknowns marked as TODO, and some incorrect assumptions (e.g., they say libcart handles serialization, but the actual code uses FATFS f_read/f_write directly). The task is to produce a single comprehensive annotation document at `docs/discovery/sm64-mb64-notes-and-annotations.md` that resolves all unknowns by systematically reading the sm64-mb64 source tree.

## Key Source Files

| File | Purpose |
|------|---------|
| `src/mb64/file.h` | `mb64_level_save_header`, `mb64_custom_theme`, `mb64_comptraj` structs; save/load function declarations |
| `src/mb64/file.c` | `save_level()`, `load_level()` — the actual FATFS f_read/f_write serialization code |
| `src/mb64/structs.h` | Core in-memory structs: `mb64_tile`, `mb64_obj`, `mb64_grid_obj`, `mb64_terrain_poly`, `mb64_terrain`, `mb64_tilemat_def`, `mb64_theme`, `mb64_material`, `mb64_object_info`, `mb64_topmaterial`, `mb64_template` |
| `src/mb64/gfx.h` | Face culling enums (`mb64_culling_shapes`, `mb64_growth_types`, `mb64_mat_types`), material/theme macros |
| `src/mb64/gfx.c` | Face culling implementation: `get_faceshape()`, `get_side_class()`, `should_cull()`, `BlockSideClassifications` enum, rendering pipeline |
| `src/mb64/collision.c` | Collision generation: `mb64_create_poly()`, `generate_block_collision()`, `block_floor_collision()`, `block_ceil_collision()`, `block_wall_collision()`, `mb64_get_water_level()` |
| `src/mb64/data.h` | Tile type enum, material enum, object type enum, button enum |
| `src/mb64/data.c` | All terrain definitions, material table (`mb64_mat_table[]`), theme table (`mb64_theme_table[]`), object type list (`mb64_object_type_list[]`), fence/bar/water texture tables, custom theme default |
| `src/mb64/display_funcs.c` | Object display function implementations (df_star, df_tree, df_boo, etc.) |
| `src/mb64/main.h` | Level options, grid system, macros (GRID_TO_POS, POS_TO_GRID, TILE_SIZE), direction enum, object flags, SRAM config |
| `src/mb64/compatibility.c` | File version upgrade logic (1.0 → 1.1) |
| `src/mb64/boundary.c/h` | Level boundary rendering and collision |
| `src/mb64/trajectory.c/h` | Trajectory system for moving platforms/Koopa the Quick |
| `src/libcart/include/cart.h` | Cartridge hardware abstraction (64Drive, EverDrive, SummerCart) |
| `Makefile` | Build system — GRUCODE=f3dzex (F3DEX2-based), SRC_DIRS includes src/mb64, src/libcart/ff, src/libcart/src |

## Approach

Write the document in six major sections matching the acceptance criteria:

1. **File Layout** — Directory structure, src/mb64/ file purposes, src/libcart/ structure, Makefile/build system notes
2. **.mb64 On-Disk Format** — Exact binary layout from file.c's save_level()/load_level(), struct fields, sizes, serialization order, FATFS (not libcart) note, big-endian N64 target
3. **In-Memory Level Representation** — All key structs from structs.h, file.h, main.h with field layouts
4. **MB64-Specific Systems** — Tile themes, face culling, custom objects, collision generation
5. **Renderer Divergence** — F3DEX2 microcode, N64 display lists, RDP textures
6. **Converter Implications** — Face culling replication, theme material translation, object type mapping

## Pitfalls

- The existing docs incorrectly say libcart handles serialization. The actual code uses FATFS (f_open/f_read/f_write/f_close) directly. libcart provides the cartridge hardware abstraction (cart_init, SD card access), but FATFS provides the file-level I/O.
- The `mb64_tile` struct uses bitfields (x:6, y:6, z:6, type:5, mat:4, rot:2, waterlogged:1) totaling 30 bits in a u32 — the remaining 2 bits are unused. On big-endian N64, the bitfield layout matters for correct parsing.
- Face culling is NOT stored in .mb64 files — it is computed at runtime from the terrain poly definitions + grid adjacency. The converter must replicate this logic.
- The `mb64_obj.type` field indexes into `mb64_object_type_list[]`, which maps to specific behavior scripts and model IDs. Many of these are MB64-specific (e.g., OBJECT_TYPE_REX, OBJECT_TYPE_CHICKEN, OBJECT_TYPE_SHOWRUNNER).
- The theme system is indirect: a tile's `mat` field (0-9) indexes into the active theme's `mats[]` array, which then provides `mat` and `topmat` indices into the global `mb64_mat_table[]`. For the custom theme, `mb64_custom_theme.mats[]` and `topmats[]` provide the indices directly.
- The `file_header` field is "MB64-v1.1" (not a magic number in the traditional sense).
- Version upgrade logic exists in `compatibility.c` for migrating older save files.

## Testing Strategy

Since this is a documentation task, verification is:
1. Check file exists at correct path
2. Grep for key structural elements (section headers, struct names, function names)
3. Verify specific facts: FATFS usage, big-endian, struct field names, enum values
4. Verify all TODOs from existing docs are resolved or explicitly marked unknown
