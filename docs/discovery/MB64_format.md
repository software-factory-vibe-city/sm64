# MB64 .mb64 Format

This document describes the on-disk `.mb64` file format used by Mario Builder 64 to persist and share user-authored levels.

## On-Disk Format

`.mb64` files are serialized using **FatFs** (`f_open`, `f_read`, `f_write`, `f_close`) on the N64. Key properties:

| Property | Value |
|---|---|
| Byte order | **Always big-endian** (N64 target) |
| Serialization library | FatFs via `sm64-mb64/src/mb64/file.c` |
| Target platform | N64 (via Hacker64 decomp) |
| Purpose | Persist and share user levels between MB64 instances |

> **Architecture note**: The full stack is libcart (SD card sector I/O) → `diskio.c` → FatFs (file system) → MB64 calls `f_read`/`f_write` directly. libcart provides hardware abstraction for the SD card slot; it does **not** handle file-level I/O. All `.mb64` serialization goes through FatFs.

## What .mb64 Files Store

A `.mb64` file encodes the full level state, including:

- **Geometry** — vertex data, triangle/quad indices, face data produced from the user's block placements
- **Textures / Tile Themes** — references to block texture sets; MB64 has many custom block themes with non-native textures not found in stock SM64
- **Collision Data** — per-face collision flags and surface types used by the physics system
- **Objects** — placed interactable objects (coins, enemies, warp pipes, custom MB64 objects, etc.)
- **Behaviors** — object behavior scripts/scripts attached to each object
- **Block Theme Metadata** — which tile theme is active; theme defines the visual look of all placed blocks

## FatFs Serialization Architecture

See [`sm64-mb64-notes-and-annotations.md`](sm64-mb64-notes-and-annotations.md) for the full struct-by-struct serialization order and struct layouts.

Key areas documented there:
- FatFs `f_read`/`f_write` serialization order: header (`mb64_level_save_header`) → tile array (`mb64_tile_data[]`) → object array (`mb64_object_data[]`)
- Struct field layout for header, tiles, and objects (annotations §2.4–2.6)
- How collision is generated on-demand from terrain polys, not stored directly in .mb64
- How face culling is computed at runtime from grid adjacency

## Critical Unknowns

- [x] **Exact struct layout for header, geometry section, object list, and behavior scripts** — RESOLVED: Header = `mb64_level_save_header` (~12320 bytes), tiles = `mb64_tile` (4-byte bitfield), objects = `mb64_obj` (8 bytes). See annotations §2.4–2.6.
- [x] **Whether libcart's binary format includes a magic number/version field** — RESOLVED: File header stores `"MB64-v1.1"` as a 10-byte ASCII string, followed by a `u8 version` byte set to 1. Not a traditional magic number but a human-readable identifier. See annotations §2.2.
- [x] **How tile theme data is serialized** — RESOLVED: Theme index stored as single `u8` in header (`mb64_lopt_theme`). Custom theme palettes stored as `mb64_custom_theme` (34 bytes each) in header. NOT per-tile. See annotations §2.4, §3.6.
- [x] **Whether face culling data is embedded in .mb64** — RESOLVED: No. Face culling is computed at runtime from terrain poly definitions and grid adjacency. See annotations §4.2.

## Relation to Strategy B Converter

The converter must:
1. Read `.mb64` using a FatFs-compatible parser (or implement FatFs-compatible `f_read`/`f_write` semantics) in big-endian mode
2. Decompose the level data into its constituent sections (header, tile array, object array)
3. Re-emit each section into the format coopdx's mod system expects (`.geo.bin`, `.col`, `.lvl`, etc.)

Do **not** attempt to reimplement byte-swapping logic. The N64 is big-endian; all multi-byte fields are stored big-endian in `.mb64`. Use explicit big-endian read/write semantics.
