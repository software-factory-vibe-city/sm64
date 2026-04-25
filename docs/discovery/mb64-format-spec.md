# .mb64 File Format Specification

Version: MB64-v1.1 (header string), internal version byte = 1

This document defines the binary `.mb64` level file format used by **Mario Builder 64** (sm64-mb64). It serves as the contract between the .mb64 reader and the converter pipeline.

---

## 1. File-Level Layout

A `.mb64` file is three sequential blocks written by FatFs `f_write()` (see `sm64-mb64/src/mb64/file.c:save_level()`):

```
┌──────────────────────────────────────────┐  offset 0
│  struct mb64_level_save_header           │  12,320 bytes (sizeof)
├──────────────────────────────────────────┤  offset 12,320
│  mb64_tile[header.tile_count]            │  4 × tile_count bytes
├──────────────────────────────────────────┤
│  mb64_obj[header.object_count]           │  8 × object_count bytes
└──────────────────────────────────────────┘
```

No file trailer, checksum, or length prefix. The file ends after the last object.

---

## 2. Byte Order

**Big-endian throughout.** The N64 target is big-endian MIPS. All multi-byte fields (`u16`, `u64`, bitfield `u32`) are stored with the most significant byte first. Single-byte fields (`u8`, `s8`, `char`) are unaffected.

---

## 3. Magic Header

| Field | Type | Offset | Size | Value |
|-------|------|--------|------|-------|
| `file_header` | `char[10]` | 0 | 10 | `"MB64-v1.1"` |

Ten ASCII bytes:

```
4D 42 36 34 2D 76 31 2E 31 00  — MB64-v1.1\0
```

This is a human-readable version string, not a traditional binary magic number. The trailing `\0` comes from the C string literal (`"MB64-v1.1"`).

> **Distinct from `version` field.** The `file_header` string is always `"MB64-v1.1"` regardless of the numeric `version` byte. The `version` byte at offset 10 is the actual format version used for upgrade logic.

---

## 4. Header Struct: `mb64_level_save_header`

Source: `sm64-mb64/src/mb64/file.h`, line 56.

On the N64 target (MIPS GCC, big-endian), the struct uses natural alignment: `u16` fields align to 2-byte boundaries, `u64` fields align to 8-byte boundaries. The `sizeof(mb64_level_save_header)` is **12,320 bytes**.

### 4.1 Field Layout with Exact Byte Offsets

| Offset | Field | Type | Size | Semantics |
|--------|-------|------|------|-----------|
| 0 | `file_header` | `char[10]` | 10 | Always `"MB64-v1.1"` |
| 10 | `version` | `u8` | 1 | Numeric format version. Current: `1` |
| 11 | `author` | `char[31]` | 31 | Author username, NULL-padded |
| 42 | `piktcher` | `u16[64][64]` | 8192 | Level thumbnail in RGBA16 (5-5-5-1 bit), row-major [y][x] |
| 8234 | `costume` | `u8` | 1 | Mario costume selection index |
| 8235 | `seq[5]` | `u8[5]` | 5 | Music sequence: `[seqtype, album, song, ?, ?]` |
| 8240 | `envfx` | `u8` | 1 | Environment effects (0=none, 1=ashes, 2=snow, 3=rain, 4=sandstorm) |
| 8241 | `theme` | `u8` | 1 | Level theme index (0=generic … 10=custom, 11=MC) |
| 8242 | `bg` | `u8` | 1 | Background/skybox index |
| 8243 | `boundary_mat` | `u8` | 1 | Boundary wall material index |
| 8244 | `boundary` | `u8` | 1 | Boundary geometry (bitfield: inner floor, outer floor, inner walls, outer walls, ceiling) |
| 8245 | `boundary_height` | `u8` | 1 | Boundary wall height in grid units |
| 8246 | `coinstar` | `u8` | 1 | Coin star threshold (number of coins needed for red coins) |
| 8247 | `size` | `u8` | 1 | Level grid size: 0=small 32³, 1=medium 48³, 2=large 64³ |
| 8248 | `waterlevel` | `u8` | 1 | Global water level (grid Y; 0 = no water) |
| 8249 | `secret` | `u8` | 1 | Secret/hidden level flag |
| 8250 | `game` | `u8` | 1 | Game mode: 0=vanilla, 1=BTCM |
| 8251 | `toolbar[9]` | `u8[9]` | 9 | Toolbar button IDs (9 slots) |
| 8260 | `toolbar_params[9]` | `u8[9]` | 9 | Toolbar button parameters (9 slots) |
| 8269 | *(padding)* | — | 1 | Implicit padding so `tile_count` aligns to 2 bytes |
| 8270 | `tile_count` | `u16` | 2 | Number of tiles in the tile section |
| 8272 | `object_count` | `u16` | 2 | Number of objects in the object section |
| 8274 | `custom_theme` | struct | 34 | See §4.2 |
| 8308 | `trajectories` | struct[20][50] | 4000 | See §9. Always embedded in header |
| 12308 | *(padding)* | — | 4 | Implicit padding so `pad` aligns to 8 bytes |
| 12312 | `pad` | `u64` | 8 | Zero padding (brings struct to exactly 12320) |

**Total: 12,320 bytes**

### 4.2 `mb64_custom_theme` (34 bytes, contiguous, no inner padding)

Source: `sm64-mb64/src/mb64/file.h`, line 38 (`NUM_MATERIALS_PER_THEME = 10`).

| Field | Type | Size | Description |
|-------|------|------|-------------|
| `mats[10]` | `u8[10]` | 10 | Material IDs for 10 theme slots |
| `topmats[10]` | `u8[10]` | 10 | Top-surface material IDs |
| `topmatsEnabled[10]` | `u8[10]` | 10 | Enable flags for top mats (1 = on) |
| `fence` | `u8` | 1 | Fence material override |
| `pole` | `u8` | 1 | Pole material override |
| `bars` | `u8` | 1 | Bars material override |
| `water` | `u8` | 1 | Water material override |

### 4.3 Forward Compatibility Contract

A comment in `main.h` guarantees:

```c
char file_header[10]; u8 version; char author[31]; u16 piktcher[64][64];
```

These four fields **must remain the first members** of `mb64_level_save_header` in all future versions. Any converter can safely parse just these fields to identify the file and decide whether it can handle the rest.

---

## 5. Tile Section

Immediately following the header at file offset 12,320. An array of `mb64_tile` structs, count given by `header.tile_count`. Each tile is a packed 32-bit bitfield (4 bytes, big-endian).

### 5.1 `mb64_tile` Bitfield Layout

Source: `sm64-mb64/src/mb64/structs.h`, line 20:

```c
struct mb64_tile { u32 x:6, y:6, z:6, type:5, mat:4, rot:2, waterlogged:1; };
```

On N64 MIPS GCC (big-endian), C bitfields are allocated from the **most significant bit (MSB)** downward within the storage unit.

| Field | Width | MSB | LSB | Shift | Mask | Range |
|-------|-------|-----|-----|-------|------|-------|
| `x` | 6 | 31 | 26 | `>> 26` | `0x3F` | 0–63 |
| `y` | 6 | 25 | 20 | `>> 20` | `0x3F` | 0–63 |
| `z` | 6 | 19 | 14 | `>> 14` | `0x3F` | 0–63 |
| `type` | 5 | 13 | 9 | `>> 9` | `0x1F` | 0–31 |
| `mat` | 4 | 8 | 5 | `>> 5` | `0x0F` | 0–15 |
| `rot` | 2 | 4 | 3 | `>> 3` | `0x03` | 0–3 (each step = 90°) |
| `waterlogged` | 1 | 2 | 2 | `>> 2` | `0x01` | 0–1 |
| *(unused)* | 2 | 1 | 0 | — | — | always 0 |

**Total used: 30 bits. 2 bits unused (LSBs 1–0).**

### 5.2 Bit Extraction (Portable, Big-Endian)

```python
# Read 4 raw bytes (big-endian)
value = (bytes[0] << 24) | (bytes[1] << 16) | (bytes[2] << 8) | bytes[3]
x           = (value >> 26) & 0x3F
y           = (value >> 20) & 0x3F
z           = (value >> 14) & 0x3F
tile_type   = (value >>  9) & 0x1F
mat         = (value >>  5) & 0x0F
rot         = (value >>  3) & 0x03
waterlogged = (value >>  2) & 0x01
```

### 5.3 Tile Type Enumeration

Source: `sm64-mb64/src/mb64/data.h`, tile type enum.

| Value | Constant | Description |
|-------|----------|-------------|
| 0 | `TILE_TYPE_EMPTY` | Empty (placeholder, not normally stored) |
| 2 | `TILE_TYPE_SLOPE` | Slope |
| 3 | `TILE_TYPE_DSLOPE` | Down slope |
| 4 | `TILE_TYPE_SLAB` | Slab (half-height block) |
| 5 | `TILE_TYPE_DSLAB` | Down slab |
| 6 | `TILE_TYPE_CORNER` | Outer corner |
| 7 | `TILE_TYPE_DCORNER` | Down outer corner |
| 8 | `TILE_TYPE_ICORNER` | Inner corner |
| 9 | `TILE_TYPE_DICORNER` | Down inner corner |
| 10 | `TILE_TYPE_SCORNER` | Sloped outer corner |
| 11 | `TILE_TYPE_DSCORNER` | Down sloped outer corner |
| 12 | `TILE_TYPE_ISCORNER` | Inverted sloped corner |
| 13 | `TILE_TYPE_DISCORNER` | Down inverted sloped corner |
| 14 | `TILE_TYPE_UGENTLE` | Up gentle slope |
| 15 | `TILE_TYPE_DUGENTLE` | Down up-gentle |
| 16 | `TILE_TYPE_LGENTLE` | Low gentle slope |
| 17 | `TILE_TYPE_DLGENTLE` | Down low-gentle |
| 18 | `TILE_TYPE_BLOCK` | Solid block (full cube) |
| 19 | `TILE_TYPE_SSLOPE` | Steep slope |
| 20 | `TILE_TYPE_SSLAB` | Steep slab |
| 21 | `TILE_TYPE_CULL` | Face cull marker (non-rendered) |
| 22 | `TILE_TYPE_TROLL` | Troll block |
| 23 | `TILE_TYPE_FENCE` | Fence tile (uses theme fence override) |
| 24 | `TILE_TYPE_POLE` | Pole tile (uses theme pole override) |
| 25 | `TILE_TYPE_BARS` | Bars tile (uses theme bars override) |
| 26 | `TILE_TYPE_WATER` | Water tile (uses theme water override) |

> **Version 1.0 upgrade note:** In version 1.0 files, `UGENTLE` was value 12. Two new shapes were inserted in 1.1 (`IS_CORNER=12`, `DIS_CORNER=13`), shifting all types ≥ 12 upward by 2. The upgrade path in `compatibility.c` handles this automatically.

---

## 6. Object Section

Immediately following the tile array. An array of `mb64_obj` structs, count given by `header.object_count`. Each object is exactly 8 bytes of `u8` fields (no alignment padding needed).

### 6.1 `mb64_obj` Layout

Source: `sm64-mb64/src/mb64/structs.h`, line 25.

| Byte Offset | Field | Type | Description |
|-------------|-------|------|-------------|
| 0 | `bparam` | `u8` | Behavior parameter (object-specific: e.g., exclamation box contents, conveyor shape) |
| 1 | `x` | `u8` | Grid X coordinate (0–255) |
| 2 | `y` | `u8` | Grid Y coordinate (0–255) |
| 3 | `z` | `u8` | Grid Z coordinate (0–255) |
| 4 | `type` | `u8` | Index into `mb64_object_type_list[]` |
| 5 | `rot` | `u8` | Rotation index (0–255; for trajectory objects = trajectory ID 0–20) |
| 6 | `imbue` | `u8` | Imbue type (see §6.3) |
| 7 | `pad` | `u8` | Unused padding |

### 6.2 Object Type Indices (key entries)

Source: `sm64-mb64/src/mb64/data.h`, `enum { OBJECT_TYPE_*, ... }`. The full enum exceeds 80 entries; the most commonly used types are:

| Value | Constant | Description |
|-------|----------|-------------|
| 0 | `OBJECT_TYPE_SETTINGS` | Settings marker |
| 2 | `OBJECT_TYPE_STAR` | Normal star |
| 3 | `OBJECT_TYPE_RED_COIN_STAR` | Red coin star |
| 4–6 | Goombas (normal, big, tiny) |
| 7–10 | Piranha plants (normal, big, tiny) |
| 11–14 | Koopa, Coin, Green Coin, Red Coin |
| 15 | `OBJECT_TYPE_BLUE_COIN` |
| 21 | `OBJECT_TYPE_BULLET_BILL` |
| 30 | `OBJECT_TYPE_MARIO_SPAWN` | Mario spawn point |
| 40–42 | Warp pipe, Badge |
| 50 | `OBJECT_TYPE_BOWSER` |
| 58 | `OBJECT_TYPE_BOO` | (v1.0 ID) |
| 70 | `OBJECT_TYPE_MONEYBAG` | (v1.0 ID) |
| 92 | `OBJECT_TYPE_CONVEYOR` | (v1.0 ID) |

> IDs 58, 70, and 92 reference the v1.0 upgrade mappings in `compatibility.c`. The object type values stored in files match the enum index positions, which may differ between versions if new types are inserted.

### 6.3 Imbue Enum

Source: `sm64-mb64/src/mb64/main.h`, `enum imbue { ... }`.

| Value | Constant | Meaning |
|-------|----------|---------|
| 0 | `IMBUE_NONE` | No imbue |
| 1 | `IMBUE_STAR` | Star imbue |
| 2 | `IMBUE_THREE_COINS` | Three coins |
| 3 | `IMBUE_ONE_COIN` | One coin |
| 4 | `IMBUE_GREEN_COIN` | Green coin |
| 5 | `IMBUE_BLUE_COIN` | Blue coin |
| 6 | `IMBUE_RED_SWITCH` | Red switch coin |
| 7 | `IMBUE_BLUE_SWITCH` | Blue switch coin |
| 8 | `IMBUE_RED_COIN` | Red coin |
| 9 | `IMBUE_TRIGGER` | Trigger |
| 10 | `IMBUE_CROWBAR` | Crowbar imbue |
| 11 | `IMBUE_BULLET_MASK` | Bullet bill mask imbue |
| 12 | `IMBUE_BADGE_BASE` | Badge imbue base |

---

## 7. Coordinate System

Source: `sm64-mb64/src/mb64/main.h`.

### 7.1 Core Constant

```
TILE_SIZE = 256    // World space units per grid cell
```

### 7.2 Grid ↔ World Conversion

```c
// Grid coordinate (0–63) → world position
#define GRID_TO_POS(gridx) ((gridx) * TILE_SIZE - (32 * TILE_SIZE) + TILE_SIZE / 2)
// Equivalently: gridx * 256 - 8064

// World position → grid coordinate
#define POS_TO_GRID(pos) (((pos) + (32 * TILE_SIZE) - TILE_SIZE / 2) / TILE_SIZE)
// Equivalently: (pos + 8064) / 256
```

**Reference points:**

| Grid | World (GRID_TO_POS) |
|------|---------------------|
| 0 | −8064 |
| 16 | −3968 |
| 31 | −128 |
| 32 | 0 (origin) |
| 33 | 128 |
| 47 | 3968 |
| 48 | 4224 |
| 63 | 8064 |

The formulas are symmetric: `POS_TO_GRID(GRID_TO_POS(g)) == g` for all `g` in [0, 63].

### 7.3 Level Grid Subregions

From `load_level()` in `file.c`:

| `size` field | grid_min | grid_size | Valid grid range per axis |
|-------------|----------|-----------|--------------------------|
| 0 (small) | 16 | 32 | 16–47 |
| 1 (medium) | 8 | 48 | 8–55 |
| 2 (large) | 0 | 64 | 0–63 |

Tiles and objects outside the configured subregion are not rendered.

---

## 8. Version Handling

### 8.1 Version Fields

| Field | Offset | Size | Value (current) | Purpose |
|-------|--------|------|-----------------|---------|
| `file_header` string | 0 | 10 bytes | `"MB64-v1.1"` | Human-readable file identifier |
| `version` byte | 10 | 1 byte | `1` | Numeric version for upgrade logic |

The constant `MB64_VERSION = 1` is defined in `file.h`. The string `"MB64-v1.1"` and the version byte `1` refer to the same format release but are stored independently.

### 8.2 Upgrade Path (1.0 → 1.1)

Source: `sm64-mb64/src/mb64/compatibility.c`.

When `load_level()` reads a file with `save.version < MB64_VERSION`, it calls `mb64_perform_file_upgrade()`. The only current upgrade path handles version 0 (1.0) files:

**Function: `compat_upgrade_1_0_to_1_1(save, tile_data, obj_data)`**

| Target | Condition | Action |
|--------|-----------|--------|
| Object | `type == 92` (Conveyor) | Set `bparam = 1` (full-block conveyor; default was 0) |
| Object | `type == 70` (Moneybag) | Set `imbue = IMBUE_THREE_COINS` (imbue semantics changed) |
| Object | `type == 58` (Boo) | Set `imbue = IMBUE_ONE_COIN` (imbue semantics changed) |
| Object | `type == 35` (Badge), `bparam == 11` | Replace with Green Coin (`type=8, bparam=0`) — Star Radar Badge removed |
| Object | `type == 35` (Badge), `bparam > 11` | Decrement `bparam` by 1 (badge IDs shifted) |
| Tile | `type >= 12` | Increment `type` by 2 (two new shapes inserted: `IS_CORNER`, `DIS_CORNER`) |

After running the upgrade, `save->version` is set to `1`.

> Version 1.0 and 1.1 files have **identical on-disk layout** (same struct sizes, same field offsets). The upgrade only remaps semantic values in-place after loading.

---

## 9. Compressed Trajectories (`mb64_comptraj`)

Source: `sm64-mb64/src/mb64/file.h`, line 49. Trajectories are embedded **within the header** at offset 8308 — not a separate file section.

### 9.1 Struct Layout

| Offset | Field | Type | Size | Description |
|--------|-------|------|------|-------------|
| 0 | `t` | `s8` | 1 | Flags; **−1 (0xFF) = end-of-trajectory marker** |
| 1 | `x` | `u8` | 1 | Grid X coordinate |
| 2 | `y` | `u8` | 1 | Grid Y coordinate |
| 3 | `z` | `u8` | 1 | Grid Z coordinate |

**Size: 4 bytes per waypoint.**

### 9.2 Array Dimensions

```c
struct mb64_comptraj trajectories[MB64_MAX_TRAJECTORIES][MB64_TRAJECTORY_LENGTH];
// = trajectories[20][50]
```

- Up to **20 trajectories** per level
- Up to **50 waypoints** per trajectory
- Total fixed allocation: 20 × 50 × 4 = **4000 bytes**

### 9.3 Termination

Each trajectory ends when `t == -1` (`0xFF` as signed byte). Unused waypoints after the terminator still occupy space in the header (the array is fixed-length).

### 9.4 Coordinate Conversion

Waypoint grid coordinates are converted to world positions using `GRID_TO_POS()`:

```c
trajectory.pos[0] = GRID_TO_PARAM(save.trajectories[i][j].x);
trajectory.pos[1] = GRID_TO_PARAM(save.trajectories[i][j].y);
trajectory.pos[2] = GRID_TO_PARAM(save.trajectories[i][j].z);
```

The `t` field corresponds to `flags` on the runtime trajectory waypoint (e.g., trajectory node type markers).

---

## 10. Alignment and Padding Summary

| Location (header offset) | Padding | Reason |
|--------------------------|---------|--------|
| 8269 | 1 byte (implicit) | Aligns `tile_count` (`u16`) to 2-byte boundary |
| 12308–12311 | 4 bytes (implicit) | Aligns `pad` (`u64`) to 8-byte boundary |
| Tile bitfield | 2 bits (MSB bit 31 → LSB bit 0: bits 1–0 unused) | 30 bits used in 32-bit storage |
| Object byte 7 | 1 byte (`pad` field, explicit) | Rounds object struct to 8 bytes |

These implicit padding bytes are **part of the on-disk format** because the header struct is serialized via `sizeof()`.

---

## 11. Worked Example: Minimal .mb64 File

A freshly created level with:
- **1 tile:** solid block at grid position `(32, 10, 32)`, material 0, rotation 0, not waterlogged
- **1 object:** Mario Spawn at grid position `(32, 3, 32)`, all defaults
- Author: empty, no thumbnail (mystery painting default), no trajectories, all defaults

### 11.1 File Header bytes 0x0000–0x000F (magic + version + author start)

```
Offset  00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F  ASCII
0000:   4D 42 36 34 2D 76 31 2E 31 00 01 00 00 00 00 00  MB64-v1.1.......
```

Breakdown:
- `4D 42 36 34 2D 76 31 2E 31 00` (offsets 0–9): `"MB64-v1.1\0"`
- `01` (offset 10): `version = 1`
- `00 00 …` (offsets 11–41): `author[31] = ""` (all zeros)

Offsets 0x002A–0x004F (piktcher + level options) are all zeros in this example.

### 11.2 tile_count and object_count (offset 0x204E = 8270)

```
Offset  HEX offset
204A:   00 00 00 00 00 01 00 01
```

- `0x204D` (8269): `00` — implicit 1-byte padding for u16 alignment
- `0x204E-204F` (8270–8271): `00 01` → `tile_count = 1` (big-endian u16)
- `0x2050-2051` (8272–8273): `00 01` → `object_count = 1` (big-endian u16)

### 11.3 Tile data (file offset 0x3020 = 12320)

Tile: `x=32, y=10, z=32, type=BLOCK(18), mat=0, rot=0, waterlogged=0`

Bitfield encoding:

```
x = 32  → 0b100000  (bits 31–26)
y = 10  → 0b001010  (bits 25–20)
z = 32  → 0b100000  (bits 19–14)
type = 18 → 0b10010  (bits 13–9)
mat = 0 → 0b0000     (bits 8–5)
rot = 0 → 0b00       (bits 4–3)
waterlogged = 0 → 0  (bit 2)
unused = 0b00        (bits 1–0)
```

Concatenated as a 32-bit big-endian value:

```
Bit  31                24 23                16 15                 8 7                  0
     ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐
     1000 0000   1010 1000   0010 0100   0000 0000
     ═══ 8 ═══   ═══ A ═══   ═══ 2 ═══   ═══ 0 ═══
```

**Raw u32 = `0x80A82400`**

Verification by decode:

```
(0x80A82400 >> 26) & 0x3F = 32    → x = 32 ✓
(0x80A82400 >> 20) & 0x3F = 10    → y = 10 ✓
(0x80A82400 >> 14) & 0x3F = 32    → z = 32 ✓
(0x80A82400 >>  9) & 0x1F = 18    → type = BLOCK ✓
(0x80A82400 >>  5) & 0x0F =  0    → mat = 0 ✓
(0x80A82400 >>  3) & 0x03 =  0    → rot = 0 ✓
(0x80A82400 >>  2) & 0x01 =  0    → waterlogged = 0 ✓
```

On-disk bytes: `80 A8 24 00`

### 11.4 Object data (file offset 0x3024 = 12324)

Object: Mario Spawn (`type=30`) at `(32, 3, 32)`:

```
bparam = 0   → 00
x      = 32  → 20
y      = 3   → 03
z      = 32  → 20
type   = 30  → 1E  (OBJECT_TYPE_MARIO_SPAWN)
rot    = 0   → 00
imbue  = 0   → 00  (IMBUE_NONE)
pad    = 0   → 00
```

On-disk bytes: `00 20 03 20 1E 00 00 00`

### 11.5 Complete File Layout

```
Section           Offset (dec)  Offset (hex)  Size      Contents
─────────────────────────────────────────────────────────────────
Header            0             0x0000        12,320    mb64_level_save_header
Tile 0            12,320        0x3020        4         80 A8 24 00
Object 0          12,324        0x3024        8         00 20 03 20 1E 00 00 00
                                  ──────────────────────────
Total                                           12,332 bytes
```

Final hex dump of the data region:

```
Offset  HEX  offset  Contents
3020:   80 A8 24 00 00 20 03 20 1E 00 00 00
        └── 4 bytes, tile ──┘ └────── 8 bytes, object ─────┘
```
