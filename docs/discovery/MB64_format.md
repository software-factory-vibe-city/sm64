# MB64 .mb64 Format

This document describes the on-disk `.mb64` file format used by Mario Builder 64 to persist and share user-authored levels.

## On-Disk Format

`.mb64` files are serialized using **libcart**, MB64's internal library that simulates an N64 memory cartridge. Key properties:

| Property | Value |
|---|---|
| Byte order | **Always big-endian** |
| Serialization library | libcart (do not write custom byte-swappers) |
| Target platform | N64 (via Hacker64 decomp) |
| Purpose | Persist and share user levels between MB64 instances |

> ⚠️ **Hard-won note**: libcart is always big-endian. Use libcart's read/write APIs directly. Do not implement custom byte-swappers or endianness conversion — prior research repeatedly caught AI writing its own byte-swappers, which corrupts data. All endian handling must go through libcart.

## What .mb64 Files Store

A `.mb64` file encodes the full level state, including:

- **Geometry** — vertex data, triangle/quad indices, face data produced from the user's block placements
- **Textures / Tile Themes** — references to block texture sets; MB64 has many custom block themes with non-native textures not found in stock SM64
- **Collision Data** — per-face collision flags and surface types used by the physics system
- **Objects** — placed interactable objects (coins, enemies, warp pipes, custom MB64 objects, etc.)
- **Behaviors** — object behavior scripts/scripts attached to each object
- **Block Theme Metadata** — which tile theme is active; theme defines the visual look of all placed blocks

## libcart Serialization Architecture

See [`sm64-mb64-notes-and-annotations.md`](sm64-mb64-notes-and-annotations.md) (pending) for the full struct-by-struct serialization order and libcart API surface.

Key areas documented there:
- Which libcart functions are used for each data section (geometry, objects, textures)
- Serialization order: header → geometry → collision → objects → behaviors → theme data
- Struct field layout and any MB64-specific extensions to libcart's standard serializers

## Critical Unknowns (TODO: verify against source)

- [ ] Exact struct layout for header, geometry section, object list, and behavior scripts
- [ ] Whether libcart's binary format includes a magic number/version field
- [ ] How tile theme data is serialized (texture atlas index? raw pixel data?)
- [ ] Whether face culling data is embedded in the .mb64 or computed at render time

## Relation to Strategy B Converter

The converter must:
1. Read `.mb64` using libcart (or a compatible parser) in big-endian mode
2. Decompose the level data into its constituent sections (geometry, collision, objects, textures)
3. Re-emit each section into the format coopdx's mod system expects

Do **not** attempt to reimplement byte-swapping logic outside of libcart. If libcart source is unavailable, write a minimal shim that replicates its read/write APIs with explicit big-endian semantics.
