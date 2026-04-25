# SM64-MB64: Notes and Annotations

This document is a comprehensive technical reference for the sm64-mb64 source tree, produced by systematic analysis of the codebase. It is intended to support the development of a converter that translates `.mb64` level files into coopdx-compatible mods.

---

## Table of Contents

1. [File Layout](#1-file-layout)
2. [.mb64 On-Disk Format](#2-mb64-on-disk-format)
3. [In-Memory Level Representation](#3-in-memory-level-representation)
4. [MB64-Specific Systems](#4-mb64-specific-systems)
5. [Renderer Divergence](#5-renderer-divergence)
6. [Converter Implications](#6-converter-implications)

---

## 1. File Layout

### 1.1 Top-Level Directory Structure

```
sm64-mb64/
├── actors/          # Actor model assets (including MB64-specific maker/ models)
├── asm/             # Assembly routines
├── assets/          # Processed asset data
├── bin/             # Binary data blobs
├── data/            # Segment data definitions
├── enhancements/    # Enhancement features
├── include/         # Global headers (N64, ultra64, PR/gbi, etc.)
├── levels/          # Level scripts and data
├── lib/             # Static libraries
├── rsp/             # RSP microcode
├── sound/           # Audio sequences and samples
├── src/             # C source code
│   ├── mb64/        # ★ Mario Builder 64 core (the level editor)
│   ├── libcart/     # ★ Cartridge hardware abstraction layer
│   ├── game/        # SM64 game engine
│   ├── engine/      # Math, surfaces, graph nodes
│   ├── audio/       # Audio engine
│   ├── boot/        # Boot code
│   └── menu/        # Menu system
├── textures/        # Texture assets
├── tools/           # Build tools
├── Makefile         # Primary build system
└── VERSION.txt      # Version string
```

### 1.2 src/mb64/ — File Purposes

| File | Purpose |
|------|---------|
| `structs.h` | Core struct definitions: `mb64_tile`, `mb64_obj`, `mb64_grid_obj`, `mb64_terrain_poly`, `mb64_terrain`, `mb64_tilemat_def`, `mb64_theme`, `mb64_material`, `mb64_object_info`, `mb64_topmaterial`, `mb64_template`, `mb64_custom_theme` |
| `file.h` | Save file structs: `mb64_level_save_header`, `mb64_custom_theme`, `mb64_comptraj`; constants for version, trajectory limits, file paths |
| `file.c` | **Serialization**: `save_level()`, `load_level()`, `mb64_file_init()` — uses FATFS `f_read`/`f_write` directly (NOT libcart serialization APIs) |
| `data.h` | Enums: tile types, material IDs, object types, UI button IDs |
| `data.c` | Data tables: terrain poly definitions, `mb64_mat_table[]`, `mb64_theme_table[]`, `mb64_object_type_list[]`, `mb64_topmat_table[]`, `mb64_render_mode_table[]`, fence/bar/water texture tables, custom theme defaults |
| `gfx.h` | Face culling enums (`mb64_culling_shapes`, `mb64_growth_types`, `mb64_mat_types`), material/theme macros, rendering declarations |
| `gfx.c` | Rendering engine: face culling (`get_faceshape`, `get_side_class`, `should_cull`), terrain display list generation, process_tile pipeline, boundary/water/pole rendering |
| `collision.h` | Collision function declarations |
| `collision.c` | **Collision generation**: `mb64_create_poly`, `generate_block_collision`, `block_floor_collision`, `block_ceil_collision`, `block_wall_collision`, `mb64_get_water_level` — generates surfaces at runtime from terrain polys |
| `display_funcs.h` | Display function declarations |
| `display_funcs.c` | Object display functions (df_star, df_tree, df_boo, df_ktq, df_conveyor, etc.) — per-object-type visual behavior in the editor |
| `main.h` | Level option globals, grid macros (`GRID_TO_POS`, `POS_TO_GRID`, `TILE_SIZE`), direction enum, object flags, SRAM config struct, mode/menu enums |
| `main.c` | Main game loop, mode transitions, level init/play |
| `boundary.h/c` | Level boundary rendering and collision (walls, floors, ceilings around the play area) |
| `trajectory.h/c` | Trajectory system for moving platforms and Koopa the Quick |
| `compatibility.c` | **Version upgrade logic**: `mb64_perform_file_upgrade()` migrates older save files to current format |
| `menu.h/c` | Menu system (toolbox, settings, dialogs) |
| `menu_engine.h/c` | Menu framework |
| `menu_dialog.c` | Dialog boxes |
| `menu_main.c` | Main menu |
| `menu_misc.c` | Miscellaneous menu functions |
| `menu_pause.c` | Pause menu |
| `menu_settings.c` | Settings menu |
| `menu_toolbox.c` | Toolbox palette |
| `painting_frame.c` | Level thumbnail/painting frame |

### 1.3 src/libcart/ — Cartridge Hardware Abstraction

```
src/libcart/
├── include/
│   └── cart.h         # Public API: cart_init, card_rd/wr_dram/cart, etc.
├── src/               # Cartridge backend implementations
│   ├── cart.c         # Dispatch to detected cartridge type
│   ├── ci.c/h         # 64Drive support
│   ├── ed.h, edcard.c # EverDrive-64 V1/V2/V3 support
│   ├── edx.h, edxcard.c # EverDrive-64 X-series support
│   ├── sc.c/h, sd.c/h # SummerCart64 support
│   └── ...            # Individual function implementations per cartridge
├── ff/                # ★ FatFs file system library
│   ├── ff.h           # FATFS API: f_open, f_read, f_write, f_close, f_stat, etc.
│   ├── ff.c           # FatFs core implementation
│   ├── ffconf.h       # FatFs configuration
│   ├── diskio.c/h     # Disk I/O shim (bridges to libcart SD card APIs)
│   └── ...            # Unicode, memory helpers
└── libultra/          # Ultra64 OS shim
```

**Critical distinction**: libcart provides the *hardware abstraction layer* (cartridge detection, SD card sector read/write). The *file-level I/O* is handled by **FatFs** (`ff.h`/`ff.c`). The MB64 save/load code calls FatFs functions directly — `f_open`, `f_read`, `f_write`, `f_close` — not libcart APIs.

### 1.4 Build System Notes

From `Makefile`:

- **Target**: N64 (big-endian, MIPS)
- **GRUCODE**: `f3dzex` by default (F3DEX2-based RSP microcode, used in Animal Crossing/Dōbutsu no Mori)
- **SAVETYPE**: `sram` (256Kbit SRAM)
- **Source directories include**: `src/mb64`, `src/libcart/ff`, `src/libcart/src`
- **Include paths include**: `src/libcart/include`
- The MB64 source files are compiled as part of the main SM64 build, not as a separate library.

---

## 2. .mb64 On-Disk Format

### 2.1 Serialization Method

`.mb64` files are serialized using **FatFs** (`f_open`, `f_read`, `f_write`, `f_close`) directly. The N64 target is **big-endian**, so all multi-byte values are stored in big-endian byte order.

> ⚠️ **Correction**: The prior discovery document `MB64_format.md` incorrectly states that "libcart" handles serialization. libcart only provides the cartridge hardware abstraction (detecting cartridge type, SD card sector I/O). The actual file read/write is performed by FatFs, which is layered on top of libcart's SD card driver via `diskio.c`.

### 2.2 File Magic and Version

The file begins with the string `"MB64-v1.1"` in the `file_header[10]` field of the header struct. This is a version identifier, not a traditional binary magic number. The current version constant is `MB64_VERSION = 1` (defined in `file.h`).

### 2.3 Serialization Order

The file is written in three sequential blocks:

```
┌─────────────────────────────────────┐
│ struct mb64_level_save_header       │  ← sizeof(mb64_level_save_header)
├─────────────────────────────────────┤
│ mb64_tile_data[0..tile_count-1]     │  ← sizeof(mb64_tile) × tile_count
├─────────────────────────────────────┤
│ mb64_object_data[0..object_count-1] │  ← sizeof(mb64_obj) × object_count
└─────────────────────────────────────┘
```

The serialization code in `save_level()` (`file.c`):
```c
f_write(&mb64_file, &mb64_save, sizeof(mb64_save), &bytes_written);
f_write(&mb64_file, &mb64_tile_data, (sizeof(mb64_tile_data[0]) * mb64_tile_count), &bytes_written);
f_write(&mb64_file, &mb64_object_data, (sizeof(mb64_object_data[0]) * mb64_object_count), &bytes_written);
```

The deserialization code in `load_level()` (`file.c`):
```c
f_read(&mb64_file, &mb64_save, sizeof(mb64_save), &bytes_read);
f_read(&mb64_file, &mb64_tile_data, sizeof(mb64_tile_data[0]) * mb64_save.tile_count, &bytes_read);
f_read(&mb64_file, &mb64_object_data, sizeof(mb64_object_data[0]) * mb64_save.object_count, &bytes_read);
```

### 2.4 Header Struct: `mb64_level_save_header`

Defined in `file.h`. The header contains the file magic, author, thumbnail, level options, custom theme, trajectories, and padding.

> **Important**: The comment in `main.h` states: "char file_header[10]; u8 version; char author[31]; u16 piktcher[64][64]; Should always be the first 2 members of the mb64_level_save_header struct no matter what version."

| Field | Type | Size (bytes) | Description |
|-------|------|-------------|-------------|
| `file_header` | `char[10]` | 10 | Version string, always `"MB64-v1.1"` |
| `version` | `u8` | 1 | Save format version (currently `1`) |
| `author` | `char[31]` | 31 | Author username (`MAX_USERNAME_SIZE = 31`) |
| `piktcher` | `u16[64][64]` | 8192 | Level thumbnail in RGBA16 format (5-5-5-1) |
| `costume` | `u8` | 1 | Mario costume selection |
| `seq[5]` | `u8[5]` | 5 | Music sequence indices (seqtype, album, song, + 2 reserved) |
| `envfx` | `u8` | 1 | Environment effects (0=none, 1=ashes, 2=snow, 3=rain, 4=sandstorm) |
| `theme` | `u8` | 1 | Level theme index (see Theme enum, §4.1) |
| `bg` | `u8` | 1 | Background/skybox index |
| `boundary_mat` | `u8` | 1 | Boundary wall material |
| `boundary` | `u8` | 1 | Boundary type (0=void, 1=plain, 2=valley, 3=chasm, 4=plateau, 5=interior) |
| `boundary_height` | `u8` | 1 | Boundary wall height |
| `coinstar` | `u8` | 1 | Coin star threshold |
| `size` | `u8` | 1 | Level size (0=small 32³, 1=medium 48³, 2=large 64³) |
| `waterlevel` | `u8` | 1 | Global water level (grid Y coordinate, 0 = no water) |
| `secret` | `u8` | 1 | Secret/hidden level flag |
| `game` | `u8` | 1 | Game mode (0=vanilla, 1=BTCM) |
| `toolbar[9]` | `u8[9]` | 9 | Toolbar button IDs |
| `toolbar_params[9]` | `u8[9]` | 9 | Toolbar button parameters |
| `tile_count` | `u16` | 2 | Number of tiles following the header |
| `object_count` | `u16` | 2 | Number of objects following the tiles |
| `custom_theme` | `struct mb64_custom_theme` | 34 | Custom theme data (see §4.1.3) |
| `trajectories[20][50]` | `struct mb64_comptraj` | 4000 | Compressed trajectory waypoints |
| `pad` | `u64` | 8 | Padding/alignment |

**Total header size**: ~12320 bytes (exact size depends on compiler alignment on N64 target; `sizeof(mb64_level_save_header)` is used directly in the f_read/f_write calls).

**Approximate field offsets** (calculated, assuming no padding):

| Offset | Field |
|--------|-------|
| 0 | file_header |
| 10 | version |
| 11 | author |
| 42 | piktcher |
| 8234 | costume |
| 8235 | seq |
| 8240 | envfx |
| 8241 | theme |
| 8242 | bg |
| 8243 | boundary_mat |
| 8244 | boundary |
| 8245 | boundary_height |
| 8246 | coinstar |
| 8247 | size |
| 8248 | waterlevel |
| 8249 | secret |
| 8250 | game |
| 8251 | toolbar |
| 8260 | toolbar_params |
| 8270 | tile_count (u16, aligned) |
| 8272 | object_count |
| 8274 | custom_theme (34 bytes) |
| 8308 | trajectories (4000 bytes) |
| 12308 | pad (u64, 8-byte aligned) |

### 2.5 Tile Array: `mb64_tile_data[]`

Each tile is a `struct mb64_tile` — a 4-byte `u32` bitfield:

```c
struct mb64_tile {
    u32 x:6, y:6, z:6, type:5, mat:4, rot:2, waterlogged:1;
};
```

| Bitfield | Width | Range | Description |
|----------|-------|-------|-------------|
| `x` | 6 bits | 0–63 | Grid X coordinate |
| `y` | 6 bits | 0–63 | Grid Y coordinate |
| `z` | 6 bits | 0–63 | Grid Z coordinate |
| `type` | 5 bits | 0–31 | Tile type (see §4.2.1) |
| `mat` | 4 bits | 0–15 | Material index within the active theme (0–9 for normal themes) |
| `rot` | 2 bits | 0–3 | Rotation (0=0°, 1=90°, 2=180°, 3=270°) |
| `waterlogged` | 1 bit | 0–1 | Whether the tile contains water |
| *(unused)* | 2 bits | — | Unused padding |

**Total**: 30 bits used, 2 bits unused, in a `u32` (4 bytes).

> ⚠️ **Bitfield layout on big-endian N64**: C bitfield allocation order is implementation-defined. On the N64 MIPS compiler (GCC for MIPS big-endian), bitfields are allocated from the most significant bit downward. A converter parsing the raw bytes must account for this. The safest approach is to use the same struct definition with the same compiler settings, or to manually mask/shift according to the N64 GCC bitfield layout.

The tile array is sorted by `(type, mat)` for efficient indexed access — `mb64_tile_data_indices[]` stores start offsets for each (type, mat) combination.

### 2.6 Object Array: `mb64_object_data[]`

Each object is a `struct mb64_obj` — 8 bytes, all `u8` fields:

```c
struct mb64_obj {
    u8 bparam;    // Behavior parameter (object-specific)
    u8 x;         // Grid X coordinate
    u8 y;         // Grid Y coordinate
    u8 z;         // Grid Z coordinate
    u8 type;      // Object type index (see §4.4)
    u8 rot;       // Rotation (0–255, object-specific interpretation)
    u8 imbue;     // Imbue type (star, coins, trigger, etc.)
    u8 pad;       // Unused padding
};
```

| Field | Type | Description |
|-------|------|-------------|
| `bparam` | `u8` | Behavior parameter — varies by object type (e.g., exclamation box contents, conveyor shape) |
| `x`, `y`, `z` | `u8` | Grid coordinates (same coordinate space as tile positions) |
| `type` | `u8` | Index into `mb64_object_type_list[]` (see §4.4) |
| `rot` | `u8` | Rotation — for most objects this is a facing angle; for trajectory objects this is the trajectory index |
| `imbue` | `u8` | Imbue type (0=none, see imbue enum in §4.5) |
| `pad` | `u8` | Unused |

### 2.7 Compressed Trajectories: `mb64_comptraj`

```c
struct mb64_comptraj {
    s8 t;    // Flags (-1 = end of trajectory)
    u8 x;    // Grid X
    u8 y;    // Grid Y
    u8 z;    // Grid Z
};
```

Size: 4 bytes per waypoint. Up to `MB64_MAX_TRAJECTORIES = 20` trajectories, each with up to `MB64_TRAJECTORY_LENGTH = 50` waypoints. Total: 20 × 50 × 4 = 4000 bytes.

### 2.8 Version Upgrade System

`compatibility.c` implements `mb64_perform_file_upgrade()`, called by `load_level()` when `mb64_save.version < MB64_VERSION`. The current upgrade path:

- **1.0 → 1.1** (`compat_upgrade_1_0_to_1_1`):
  - Object type 92 (Conveyor) gets `bparam = 1` (full block conveyor)
  - Object type 70 (Moneybag) gets `imbue = IMBUE_THREE_COINS`
  - Object type 58 (Boo) gets `imbue = IMBUE_ONE_COIN`
  - Object type 35 (Badge): Star Radar Badge (bparam==11) replaced with Green Coin; bparam > 11 decremented
  - Tile types >= 12 (Upper Gentle Slope and above) get `type += 2` (two new tile shapes inserted)

---

## 3. In-Memory Level Representation

### 3.1 Grid System

MB64 uses a 3D grid coordinate system:

- **Grid range**: 0–63 on each axis (6-bit coordinates)
- **Grid origin**: `(0,0,0)` maps to world position `(-32 × TILE_SIZE, -32 × TILE_SIZE, -32 × TILE_SIZE)`
- **TILE_SIZE**: 256 world units
- **GRID_TO_POS(g)**: `g * 256 - 32 * 256 + 128` — converts grid coordinate to world position (center of tile)
- **POS_TO_GRID(p)**: `(p + 32 * 256 - 128) / 256` — converts world position to grid coordinate

Active grid range depends on level size:

| `mb64_lopt_size` | Grid Min | Grid Size | World Range |
|-------------------|----------|-----------|-------------|
| 0 (small) | 16 | 32 | 16–47 |
| 1 (medium) | 8 | 48 | 8–55 |
| 2 (large) | 0 | 64 | 0–63 |

The grid data is stored in `mb64_grid_data[64][64][64]` — a 3D array of `mb64_grid_obj` entries.

### 3.2 Grid Object: `mb64_grid_obj`

The runtime grid stores the current state of each cell:

```c
struct mb64_grid_obj {
    u16 type:5, mat:4, rot:2, waterlogged:1;
};
```

| Bitfield | Width | Range | Description |
|----------|-------|-------|-------------|
| `type` | 5 bits | 0–31 | Tile type (same values as `mb64_tile.type`) |
| `mat` | 4 bits | 0–15 | Material index within active theme |
| `rot` | 2 bits | 0–3 | Rotation |
| `waterlogged` | 1 bit | 0–1 | Water presence |

Total: 12 bits used in a `u16` (2 bytes).

During `load_level()`, tiles from `mb64_tile_data[]` are placed into the grid:
```c
place_terrain_data(pos, tile.type, tile.rot, tile.mat);
```

### 3.3 Terrain Poly: `mb64_terrain_poly`

The fundamental rendering/collision primitive:

```c
struct mb64_terrain_poly {
    s8 vtx[4][3];           // 4 vertex positions in local space (0–16 range)
    u8 faceDir;             // Which face direction this poly faces
    u8 faceshape;           // Face shape classification (culling, see §4.2)
    u8 growthType;          // Grass/side decal growth type
    s8 (*altuvs)[][2];      // Alternate UV coordinates (NULL for default)
};
```

| Field | Type | Description |
|-------|------|-------------|
| `vtx[4][3]` | `s8[4][3]` | Quad vertex positions in a 16³ local space. For triangles, only 3 vertices are used (4th ignored). Values range 0–16. |
| `faceDir` | `u8` | Direction enum: `MB64_DIRECTION_UP=0`, `DOWN=1`, `POS_X=2`, `NEG_X=3`, `POS_Z=4`, `NEG_Z=5` |
| `faceshape` | `u8` | Face shape for culling (see `mb64_culling_shapes` enum in §4.2) |
| `growthType` | `u8` | Side texture growth type (see `mb64_growth_types` enum in §4.2) |
| `altuvs` | `s8(*)[][2]` | Pointer to alternate UV table, or NULL for default UVs |

### 3.4 Terrain Definition: `mb64_terrain`

A terrain definition groups quads and tris for a single tile type:

```c
struct mb64_terrain {
    u8 numQuads;                     // Number of quad polys
    u8 numTris;                      // Number of triangle polys
    struct mb64_terrain_poly *quads;  // Array of quad polys
    struct mb64_terrain_poly *tris;   // Array of triangle polys
};
```

Each tile type has a corresponding terrain definition in `data.c`:
- `mb64_terrain_fullblock` — Full cube (6 quads, 0 tris)
- `mb64_terrain_slope` — Upward slope (3 quads, 2 tris)
- `mb64_terrain_dslope` — Downward slope (3 quads, 2 tris)
- `mb64_terrain_slab` — Bottom half slab
- `mb64_terrain_dslab` — Top half slab
- `mb64_terrain_corner` — Corner slope (1 quad, 4 tris)
- `mb64_terrain_dcorner` — Down corner slope
- `mb64_terrain_icorner` — Inner corner
- `mb64_terrain_dicorner` — Down inner corner
- `mb64_terrain_sslope` — Steep slope
- `mb64_terrain_scorner` — Sloped corner
- `mb64_terrain_dscorner` — Down sloped corner
- `mb64_terrain_iscorner` — Inverted sloped corner
- `mb64_terrain_discorner` — Down inverted sloped corner
- `mb64_terrain_ugentle` — Upper gentle slope
- `mb64_terrain_dugentle` — Down upper gentle slope
- `mb64_terrain_lgentle` — Lower gentle slope
- `mb64_terrain_dlgentle` — Down lower gentle slope
- Plus: fence, pole, bars, water variants

Terrain definitions are indexed by `mb64_terrain_info_list[]` (of type `mb64_terrain_info`), which maps tile type indices to their terrain and UI data.

### 3.5 Tile Material Definition: `mb64_tilemat_def`

```c
struct mb64_tilemat_def {
    u8 mat;       // Side/bottom material index into mb64_mat_table[]
    u8 topmat;    // Top material index into mb64_mat_table[]
    char *name;   // Display name for UI
};
```

This is the per-theme slot definition. Each theme has `NUM_MATERIALS_PER_THEME = 10` slots.

### 3.6 Material: `mb64_material`

```c
struct mb64_material {
    Gfx *gfx;         // RDP display list for the material texture
    u8 type;          // Material type enum (MAT_OPAQUE, MAT_DECAL, MAT_CUTOUT, etc.)
    u8 vertical;      // Whether texture UVs prioritize vertical axis
    TerrainData col;  // Collision surface type (SURFACE_DEFAULT, etc.)
    char *name;       // Display name for Custom Theme menu
};
```

The global `mb64_mat_table[]` array in `data.c` contains all materials, indexed by the `MB64_MAT_*` enum values. The enum includes ~100+ materials across categories: Terrain, Stone, Bricks, Tiling, Cut Stone, Wood, Metal, Building, Hazard, Transparent, Retro, and Minecraft.

### 3.7 Top Material: `mb64_topmaterial`

```c
struct mb64_topmaterial {
    u8 mat;         // Side decal material index into mb64_mat_table[]
    Gfx *decaltex;  // RDP display list for the side decal texture
};
```

The global `mb64_topmat_table[19]` maps top materials to their side decal textures. This is used for "grass-side" effects where a top face (e.g., grass) has a different side texture (e.g., dirt with grass edge).

### 3.8 Theme: `mb64_theme`

```c
struct mb64_theme {
    struct mb64_tilemat_def mats[NUM_MATERIALS_PER_THEME]; // 10 material slots
    u8 fence;       // Fence style index
    u8 pole;        // Pole material index into mb64_mat_table[]
    u8 bars;        // Bar style index
    u8 water;       // Water style index
};
```

The global `mb64_theme_table[]` has 12 entries:

| Index | Theme ID | Name |
|-------|----------|------|
| 0 | `MB64_THEME_GENERIC` | Generic (Grass) |
| 1 | `MB64_THEME_SSL` | Desert |
| 2 | `MB64_THEME_RHR` | Lava |
| 3 | `MB64_THEME_HMC` | Cave |
| 4 | `MB64_THEME_CASTLE` | Castle |
| 5 | `MB64_THEME_VIRTUAPLEX` | Virtuaplex |
| 6 | `MB64_THEME_SNOW` | Snow |
| 7 | `MB64_THEME_BBH` | Spooky |
| 8 | `MB64_THEME_JRB` | Water |
| 9 | `MB64_THEME_RETRO` | Retro |
| 10 | `MB64_THEME_CUSTOM` | Custom (user-configurable) |
| 11 | `MB64_THEME_MC` | Minecraft |

### 3.9 Object Info: `mb64_object_info`

```c
typedef void (*DisplayFunc)(s32);

struct mb64_object_info {
    char *name;                        // Display name
    Gfx *btn;                          // Toolbar button material
    const BehaviorScript *behavior;    // SM64 behavior script pointer
    f32 y_offset;                      // Vertical offset for placement
    u16 model_id;                      // Model ID for rendering
    u8 flags;                          // Object flags (billboard, trajectory, imbuable, etc.)
    u8 occupy;                         // Grid occupation (OBJ_OCCUPY_INNER, OBJ_OCCUPY_FULL)
    u8 numCoins;                       // Coins dropped on defeat
    u8 numExtraObjects;                // Extra preview objects spawned
    f32 scale;                         // Model scale
    const struct Animation *const *anim; // Animation table
    DisplayFunc disp_func;             // Editor display function
    u32 soundBits;                     // Preview sound
};
```

The global `mb64_object_type_list[]` maps object type indices to their full definitions. See §4.4 for the complete type listing.

### 3.10 Custom Theme: `mb64_custom_theme`

```c
struct mb64_custom_theme {
    u8 mats[NUM_MATERIALS_PER_THEME];           // 10 material indices into mb64_mat_table[]
    u8 topmats[NUM_MATERIALS_PER_THEME];        // 10 top material indices
    u8 topmatsEnabled[NUM_MATERIALS_PER_THEME]; // 10 flags: 1=topmat differs from mat
    u8 fence;       // Fence style
    u8 pole;        // Pole material
    u8 bars;        // Bar style
    u8 water;       // Water style
};
```

Size: 10 + 10 + 10 + 1 + 1 + 1 + 1 = 34 bytes.

When `mb64_lopt_theme == MB64_THEME_CUSTOM`, the custom theme's `mats[]` and `topmats[]` replace the theme table lookup. The `topmatsEnabled[]` array indicates whether a slot has a distinct top material.

### 3.11 Template: `mb64_template`

```c
struct mb64_template {
    u8 music[2];          // Music indices (vanilla, BTCM)
    u32 envfx:3;          // Environment effects
    u32 bg:4;             // Background
    u32 theme:4;          // Theme
    u32 boundaryMat:4;    // Boundary material
    u32 boundaryHeight:6; // Boundary height
    u32 boundary:3;       // Boundary type
    u32 water:6;          // Water level
    u32 spawnHeight:6;    // Default spawn height
    u32 platform:1;       // Spawn platform flag
    u32 platformmat:4;    // Platform material
};
```

The `mb64_templates[]` array defines 10 starter templates (Grass, Sky, Desert, Snow, Lava, Water, Cave, Spooky, Castle, Retro) with pre-configured level options.

### 3.12 SRAM Config: `mb64_sram_config`

```c
struct mb64_sram_config {
    char author[MAX_USERNAME_SIZE]; // 31 bytes
    u8 option_flags;
    u32 magic;                      // SRAM_MAGIC = 0x0203DD10
    u64 pad;
};
```

Stored in SRAM (not in .mb64 files). Persists the author name across sessions.

---

## 4. MB64-Specific Systems

### 4.1 Tile Theme System

#### 4.1.1 Theme → Material Indirection

The theme system uses a two-level indirection to map a tile's `mat` field to actual material textures:

```
tile.mat (0–9)
    → mb64_theme_table[mb64_lopt_theme].mats[tile.mat]    (struct mb64_tilemat_def)
        → .mat   → mb64_mat_table[mat_idx]                 (side/bottom material)
        → .topmat → mb64_mat_table[topmat_idx]             (top face material)
```

For the top face, the macro `HAS_TOPMAT(matid)` checks whether `topmat != mat`. If true, the top face uses a different texture and the sides may display a decal (grass-over-dirt effect).

#### 4.1.2 Key Macros

```c
#define TILE_MATDEF(matid)  (mb64_theme_table[mb64_lopt_theme].mats[matid])
#define MATERIAL(matid)     (mb64_mat_table[TILE_MATDEF(matid).mat])
#define TOPMAT(matid)       (mb64_mat_table[TILE_MATDEF(matid).topmat])
#define HAS_TOPMAT(matid)   (TILE_MATDEF(matid).topmat != TILE_MATDEF(matid).mat)
```

#### 4.1.3 Custom Theme

When `mb64_lopt_theme == MB64_THEME_CUSTOM` (10), the `mb64_curr_custom_theme` struct provides the material indices directly. The `update_custom_theme()` function (called after loading) builds a virtual theme entry from the custom theme data.

The custom theme is serialized as `mb64_custom_theme` within the header (34 bytes). It stores raw indices into `mb64_mat_table[]` rather than into a theme's slot system.

#### 4.1.4 Material Type Enum

```c
enum mb64_mat_types {
    MAT_OPAQUE,           // Standard opaque surface
    MAT_DECAL,            // Decal (used for VP screen blocks)
    MAT_CUTOUT,           // Alpha-tested cutout (fences, mesh)
    MAT_CUTOUT_NOCULL,    // Cutout that doesn't participate in face culling
    MAT_TRANSPARENT,      // Semi-transparent (water, ice, glass)
    MAT_SCREEN,           // VP screen display
};
```

Material type determines:
1. **Render mode** — which RDP combine mode and Z-buffer settings are used
2. **Face culling class** — how the material interacts with adjacent face culling
3. **Collision behavior** — whether the material generates collision surfaces

### 4.2 Face Culling System

Face culling is **computed at runtime** — it is **NOT** stored in `.mb64` files. The converter must replicate this logic to determine which faces of each tile are visible.

#### 4.2.1 Face Shape Enum: `mb64_culling_shapes`

Defined in `gfx.h`:

```c
enum mb64_culling_shapes {
    MB64_FACESHAPE_FULL,           // 0x00 — Full face (covers entire tile side)
    MB64_FACESHAPE_POLETOP,        // 0x01 — Pole top cap

    MB64_FACESHAPE_TRI_1,          // 0x02 — Triangle half (variant 1)
    MB64_FACESHAPE_TRI_2,          // 0x03 — Triangle half (variant 2, XOR with 1 to flip)
    MB64_FACESHAPE_DOWNTRI_1,      // 0x04 — Downward triangle (variant 1)
    MB64_FACESHAPE_DOWNTRI_2,      // 0x05 — Downward triangle (variant 2)
    MB64_FACESHAPE_HALFSIDE_1,     // 0x06 — Vertical slab half (variant 1)
    MB64_FACESHAPE_HALFSIDE_2,     // 0x07 — Vertical slab half (variant 2)

    MB64_FACESHAPE_TOPTRI,         // 0x08 — Top triangle (steep slope)
    MB64_FACESHAPE_TOPHALF,        // 0x09 — Top half face

    // & 0x10: Bottom slab priority group
    MB64_FACESHAPE_BOTTOMSLAB_PRI = 0x10,
    MB64_FACESHAPE_UPPERGENTLE_1 = 0x10,  // Upper gentle slope side 1
    MB64_FACESHAPE_UPPERGENTLE_2,          // 0x11
    MB64_FACESHAPE_BOTTOMSLAB,             // 0x12
    // 0x13 — empty
    MB64_FACESHAPE_LOWERGENTLE_1 = 0x14,  // 0x14
    MB64_FACESHAPE_LOWERGENTLE_2,          // 0x15

    // & 0x20: Top slab priority group
    MB64_FACESHAPE_TOPSLAB_PRI = 0x20,
    MB64_FACESHAPE_DOWNUPPERGENTLE_1 = 0x20,
    MB64_FACESHAPE_DOWNUPPERGENTLE_2,      // 0x21
    MB64_FACESHAPE_TOPSLAB,                // 0x22
    // 0x23 — empty
    MB64_FACESHAPE_DOWNLOWERGENTLE_1 = 0x24,
    MB64_FACESHAPE_DOWNLOWERGENTLE_2,      // 0x25

    // & 0x40: Empty faces (face exists but does not block adjacent faces)
    MB64_FACESHAPE_EMPTY = 0x40,
    MB64_FACESHAPE_EMPTY_0,                // 0x41 — Rotate UVs variant 0
    MB64_FACESHAPE_EMPTY_1,                // 0x42
    MB64_FACESHAPE_EMPTY_2,                // 0x43
    MB64_FACESHAPE_EMPTY_3,                // 0x44
};
```

Key properties of faceshapes:
- `FULL` faces block all adjacent faces on that side
- `TRI_1`/`TRI_2` and `DOWNTRI_1`/`DOWNTRI_2` are flip pairs (XOR with 1 to get the complementary shape)
- The `0x10` and `0x20` bit groups define priority lists for slab-based shapes — shapes with higher values cull shapes with lower values in the same group
- `EMPTY` faces (0x40+) exist for rendering but do NOT block adjacent faces

#### 4.2.2 Block Side Classifications

Defined in `gfx.c`:

```c
enum BlockSideClassifications {
    CLASS_OPAQUE,               // 0 — Solid opaque material
    CLASS_HOLLOW_TRANSPARENT,   // 1 — Opaque sides with transparent top (e.g., water block)
    CLASS_HOLLOW_CUTOUT,        // 2 — Opaque sides with cutout top (e.g., grass)
    CLASS_TRANSPARENT,          // 3 — Fully transparent
    CLASS_CUTOUT,               // 4 — Alpha-tested cutout
};
```

Lower classification values cull higher values. `get_side_class()` determines the classification based on material type and face direction:
- For the UP direction, the top material type determines the class
- For other directions, the side material type determines the class
- If the side is opaque but the top is cutout/transparent → `HOLLOW_CUTOUT`/`HOLLOW_TRANSPARENT`

#### 4.2.3 Face Culling Algorithm

The culling system has three main functions:

**`get_faceshape(pos, dir)`** — Returns the faceshape of the tile at `pos` on the face facing `dir`:
1. Look up the tile type from the grid
2. Get the terrain definition for that tile type
3. Apply rotation to the direction (`rotate_direction(dir, (4-rot)%4) ^ 1`)
4. Search the terrain's quad and tri lists for a poly with matching `faceDir`
5. Return that poly's `faceshape`, or `MB64_FACESHAPE_EMPTY` if no poly faces that direction

**`should_cull(pos, direction, faceshape, rot)`** — Determines if a face should be culled:
1. If `faceshape & MB64_FACESHAPE_EMPTY`, don't cull
2. If `mb64_render_culling_off`, don't cull (used for custom theme preview)
3. Rotate the direction and compute the adjacent tile position
4. Check ceiling: if at ceiling and direction is UP, cull
5. Check out-of-bounds: cull DOWN if inner floor exists; cull walls if inner walls exist and below boundary height
6. If adjacent tile is `TILE_TYPE_CULL`, always cull
7. If adjacent tile is `TILE_TYPE_TROLL`, don't cull for collision builds
8. If the cutout skip check passes (`cutout_skip_culling_check`), don't cull
9. Get the adjacent tile's faceshape
10. Culling rules:
    - `EMPTY` faces → don't cull
    - `FULL` adjacent → cull
    - `FULL` current but not `FULL` adjacent → don't cull
    - `TOPTRI`/`TOPHALF` → cull only if same shape and same rotation
    - `BOTTOMSLAB`/`TOPSLAB`/`POLETOP` → cull if same shape
    - Flip pairs (`faceshape == other ^ 1`) → cull
    - Priority groups (0x10/0x20 masks) → higher value culls lower value in same group

**`get_side_class(mat, dir)`** — Returns the BlockSideClassification for a material on a given face direction.

#### 4.2.4 Growth Types

```c
enum mb64_growth_types {
    MB64_GROWTH_NONE,              // 0 — No side growth
    MB64_GROWTH_FULL,              // 1 — Full top-face grass growth
    MB64_GROWTH_NORMAL_SIDE,       // 2 — Standard side face
    MB64_GROWTH_HALF_SIDE,         // 3 — Vertical slab side
    MB64_GROWTH_UNDERSLOPE_CORNER, // 4 — Special underslope corner check
    MB64_GROWTH_DIAGONAL_SIDE,     // 5 — Diagonal (steep slope) side
    MB64_GROWTH_VSLAB_SIDE,        // 6 — Vertical slab middle face
    MB64_GROWTH_UNCONDITIONAL,     // 7 — Always render this growth

    // Slope decal types (bit 0: left/right, bit 1: gentle/steep)
    MB64_GROWTH_EXTRADECAL_START = 0x10,
    MB64_GROWTH_SLOPE_SIDE_L = 0x10,    // Steep slope, left
    MB64_GROWTH_SLOPE_SIDE_R,           // Steep slope, right
    MB64_GROWTH_GENTLE_SIDE_L,          // Gentle slope, left
    MB64_GROWTH_GENTLE_SIDE_R,          // Gentle slope, right
};
```

Growth types control how "grass top" decorations extend down the sides of tiles. When a tile has a distinct top material (`HAS_TOPMAT`), the growth type determines which side faces get a grass/side decal.

### 4.3 Tile Type Enum

Defined in `data.h`:

```c
enum {
    TILE_TYPE_EMPTY = 0,
    // Flippable tiles (can be rotated 180° to create "down" variants)
    TILE_TYPE_SLOPE = 2,       // Upward slope
    TILE_TYPE_DSLOPE,          // Downward slope
    TILE_TYPE_SLAB,            // Bottom half slab
    TILE_TYPE_DSLAB,           // Top half slab
    TILE_TYPE_CORNER,          // Corner slope
    TILE_TYPE_DCORNER,         // Down corner
    TILE_TYPE_ICORNER,         // Inner corner
    TILE_TYPE_DICORNER,        // Down inner corner
    TILE_TYPE_SCORNER,         // Sloped corner
    TILE_TYPE_DSCORNER,        // Down sloped corner
    TILE_TYPE_ISCORNER,        // Inverted sloped corner
    TILE_TYPE_DISCORNER,       // Down inverted sloped corner
    TILE_TYPE_UGENTLE,         // Upper gentle slope
    TILE_TYPE_DUGENTLE,        // Down upper gentle
    TILE_TYPE_LGENTLE,         // Lower gentle slope
    TILE_TYPE_DLGENTLE,        // Down lower gentle

    TILE_END_OF_FLIPPABLE = 18,
    TILE_TYPE_BLOCK = TILE_END_OF_FLIPPABLE, // 18 — Full cube
    TILE_TYPE_SSLOPE,          // 19 — Steep slope
    TILE_TYPE_SSLAB,           // 20 — Steep slab (vertical half-slab)
    TILE_TYPE_CULL,            // 21 — Cull marker (forces adjacent faces to be culled)
    TILE_TYPE_TROLL,           // 22 — Troll block (looks solid but has no collision)
    TILE_TYPE_FENCE,           // 23 — Fence (no camera collision)
    TILE_TYPE_POLE,            // 24 — Climbable pole
    TILE_TYPE_BARS,            // 25 — Vertical bars

    TILE_TYPE_WATER,           // 26 — Water-only block
};
```

### 4.4 Object Type System

#### 4.4.1 Object Type Enum and Mapping

The `mb64_obj.type` field indexes into `mb64_object_type_list[]`. Each entry provides the full definition needed to spawn and display the object.

Complete object type listing (from `data.h` and `data.c`):

| Index | Name | Behavior | Model | Flags |
|-------|------|----------|-------|-------|
| 0 | Level Settings | NULL | MODEL_NONE | 0 |
| 1 | (empty) | NULL | MODEL_NONE | 0 |
| 2 | Normal Star | bhvStar | MODEL_STAR | STAR |
| 3 | Red Coin Star | bhvHiddenRedCoinStar | MODEL_TRANSPARENT_STAR | STAR |
| 4 | Goomba | bhvGoomba | MODEL_GOOMBA | IMBUABLE |
| 5 | Big Goomba | bhvBigGoomba | MODEL_GOOMBA | IMBUABLE |
| 6 | Tiny Goomba | bhvTinyGoomba | MODEL_GOOMBA | IMBUABLE |
| 7 | Piranha Plant | bhvPiranhaPlant | MODEL_MAKER_PLANT | IMBUABLE |
| 8 | Big Piranha Plant | bhvFirePiranhaPlantBig | MODEL_MAKER_PLANT | IMBUABLE |
| 9 | Tiny Piranha Plant | bhvFirePiranhaPlant | MODEL_MAKER_PLANT | IMBUABLE |
| 10 | Koopa | bhvScaredKoopa | MODEL_KOOPA_WITH_SHELL | IMBUABLE |
| 11 | Yellow Coin | bhvYellowCoin | MODEL_YELLOW_COIN | BILLBOARD, IMBUABLE_TRIGGER |
| 12 | Green Coin | bhvGreenCoin | MODEL_GREEN_COIN | BILLBOARD, IMBUABLE_TRIGGER |
| 13 | Red Coin | bhvRedCoin | MODEL_RED_COIN | BILLBOARD |
| 14 | Blue Coin | bhvHiddenBlueCoin | MODEL_BLUE_COIN | BILLBOARD, IMBUABLE_TRIGGER |
| 15 | Blue Coin Switch | bhvBlueCoinSwitch | MODEL_BLUE_COIN_SWITCH | IMBUABLE_TRIGGER |
| 16 | Noteblock | bhvNoteblock | MODEL_NOTEBLOCK | 0 |
| 17 | Bob-omb | bhvBobomb | MODEL_BLACK_BOBOMB | IMBUABLE |
| 18 | Chuckya | bhvChuckya | MODEL_CHUCKYA | IMBUABLE |
| 19 | Bully | bhvSmallBully | MODEL_BULLY | IMBUABLE |
| 20 | Chill Bully | bhvSmallBully | MODEL_CHILL_BULLY | IMBUABLE |
| 21 | Bullet Bill | bhvBulletBillCannon | MODEL_BILL_MAKER_2 | 0 |
| 22 | Heave-Ho | bhvHeaveHo | MODEL_MAKER_HEAVEHO | IMBUABLE, IMBUABLE_COINS |
| 23 | Motos | bhvMotos | MODEL_MAKER_MOTOS | IMBUABLE |
| 24 | Tree | bhvTree | MODEL_MAKER_TREE_1 | BILLBOARD |
| 25 | Item Box | bhvExclamationBox | MODEL_EXCLAMATION_BOX | IMBUABLE |
| 26 | Mario Spawn | bhvSpawn | MODEL_SPAWN | 0 |
| 27 | Rex | bhvRex | MODEL_REX | IMBUABLE |
| 28 | Podoboo | bhvPodoboo | MODEL_PODOBOO | 0 |
| 29 | Crablet | bhvCrablet | MODEL_MAKER_CRABLET | IMBUABLE |
| 30 | Hammer Bro | bhvHammerBro | MODEL_HAMMER_BRO | IMBUABLE |
| 31 | Fire Bro | bhvFireBro | MODEL_HAMMER_BRO | IMBUABLE |
| 32 | Chicken | bhvChicken | MODEL_MAKER_CHICKEN | IMBUABLE |
| 33 | Cosmic Phantasm | bhvPhantasm | MODEL_MARIO | IMBUABLE |
| 34 | Warp Pipe | bhvStaticObject | MODEL_MAKER_PIPE | 0 |
| 35 | Badge | bhvBadge | MODEL_BADGE | BILLBOARD, IMBUABLE_TRIGGER |
| 36 | King Bob-omb | bhvKingBobomb | MODEL_KINGBOMB_MAKER | IMBUABLE |
| 37 | King Whomp | bhvWhompKingBoss | MODEL_WHOMP_MAKER | IMBUABLE |
| 38 | Big Boo | bhvBalconyBigBoo | MODEL_MAKER_BOO | IMBUABLE, IMBUABLE_COINS |
| 39 | Big Bully | bhvBigBully | MODEL_BULLY | IMBUABLE |
| 40 | Big Chill Bully | bhvBigBully | MODEL_CHILL_BULLY | IMBUABLE |
| 41 | Wiggler | bhvWigglerHead | MODEL_WIGGLER_HEAD | IMBUABLE |
| 42 | Bowser | bhvBowser | MODEL_MAKER_BOWSER | IMBUABLE |
| 43 | Platform (Track) | bhvPlatformOnTrack | MODEL_CHECKERBOARD_PLATFORM | TRAJECTORY |
| 44 | Platform (Looping) | bhvLoopingPlatform | MODEL_LOOPINGP | TRAJECTORY |
| 45 | Bowling Ball | bhvBobBowlingBallSpawner | MODEL_BOWLING_BALL | BILLBOARD, TRAJECTORY |
| 46 | Koopa the Quick | bhvKoopa | MODEL_KOOPA_WITH_SHELL | TRAJECTORY, STAR |
| 47 | Purple Switch | bhvFloorSwitchHiddenObjects | MODEL_PURPLE_SWITCH | 0 |
| 48 | Timed Box | bhvHiddenObject | MODEL_BREAKABLE_BOX | 0 |
| 49 | Recovery Heart | bhvRecoveryHeart | MODEL_HEART | 0 |
| 50 | Test Mario | NULL | MODEL_MARIO | 0 |
| 51 | Thwomp | bhvThwomp | MODEL_THWOMP_MAKER | 0 |
| 52 | Whomp | bhvSmallWhomp | MODEL_WHOMP_MAKER | IMBUABLE |
| 53 | Grindel | bhvGrindel | MODEL_MAKER_GRINDEL | 0 |
| 54 | Lakitu | bhvEnemyLakitu | MODEL_LAKITU_MAKER | IMBUABLE |
| 55 | Fly Guy | bhvFlyGuy | MODEL_FLYGUY | IMBUABLE |
| 56 | Snufit | bhvSnufit | MODEL_MAKER_SNUFIT | IMBUABLE |
| 57 | Amp | bhvCirclingAmp | MODEL_AMP | 0 |
| 58 | Boo | bhvBoo | MODEL_MAKER_BOO | IMBUABLE, IMBUABLE_COINS |
| 59 | Mr. I | bhvMrI | MODEL_MAKER_MRI | IMBUABLE, BILLBOARD |
| 60 | Scuttlebug | bhvScuttlebug | MODEL_MAKER_SCUTTLEBUG | IMBUABLE |
| 61 | Bowser Bomb | bhvBowserBomb | MODEL_MAKER_BOWSER_BOMB | 0 |
| 62 | Fire Spinner | bhvLllRotatingBlockWithFireBars | MODEL_MAKER_FIREBAR | 0 |
| 63 | Coin Formation | bhvCoinFormation | MODEL_NONE | 0 |
| 64 | Red Flame | bhvFlame | MODEL_RED_FLAME | BILLBOARD |
| 65 | Blue Flame | bhvFlame | MODEL_BLUE_FLAME | BILLBOARD |
| 66 | Fire Spitter | bhvFireSpitter | MODEL_BOWLING_BALL | BILLBOARD |
| 67 | Flamethrower | bhvFlamethrower | MODEL_MAKER_FLAMETHROWER | 0 |
| 68 | Spindrift | bhvSpindrift | MODEL_MAKER_SPINDRIFT | IMBUABLE |
| 69 | Mr. Blizzard | bhvMrBlizzard | MODEL_MAKER_BLIZZARD | IMBUABLE |
| 70 | Moneybag | bhvMoneybagHidden | MODEL_MONEYBAG | IMBUABLE, IMBUABLE_COINS |
| 71 | Skeeter | bhvSkeeter | MODEL_MAKER_SKEETER | IMBUABLE |
| 72 | Pokey | bhvPokey | MODEL_MAKER_POKEY_HEAD | IMBUABLE, BILLBOARD |
| 73 | Small Breakable Box | bhvBreakableBoxSmall | MODEL_BREAKABLE_BOX_SMALL | 0 |
| 74 | Normal Breakable Box | bhvBreakableBox | MODEL_BREAKABLE_BOX | IMBUABLE, IMBUABLE_COINS |
| 75 | Crazy Box | bhvJumpingBox | MODEL_BREAKABLE_BOX_SMALL | 0 |
| 76 | Water Diamond | bhvWaterLevelDiamond | MODEL_MAKER_DIAMOND | 0 |
| 77 | Sign | bhvMessagePanel | MODEL_WOODEN_SIGNPOST | HAS_DIALOG |
| 78 | Bob-omb Buddy | bhvBobombBuddy | MODEL_BOBOMB_BUDDY | HAS_DIALOG |
| 79 | On-Off Button | bhvOnOffButton | MODEL_MAKER_BUTTON | 0 |
| 80 | On-Off Block | bhvOnOffBlock | MODEL_MAKER_BLOCK_OFF | 0 |
| 81 | Wooden Platform | bhvWoodPlat | MODEL_MAKER_WOODPLAT | 0 |
| 82 | Reinforced Box | bhvBreakableBoxRF | MODEL_MAKER_RFBOX | IMBUABLE, IMBUABLE_COINS |
| 83 | Cull Preview | bhvStaticObject | MODEL_CULL_MARKER | BILLBOARD |
| 84 | Showrunner | bhvShowrunner | MODEL_MAKER_SHOWRUNNER | IMBUABLE |
| 85 | Crowbar | bhvCrowbarPower | MODEL_MAKER_CROWBAR | 0 |
| 86 | Bullet Bill Mask | bhvBMask | MODEL_MAKER_MASK | 0 |
| 87 | Toad | bhvMakerToad | MODEL_MAKER_TOAD | HAS_DIALOG |
| 88 | Tuxie | bhvMakerTuxie | MODEL_MAKER_TUXIE | HAS_DIALOG |
| 89 | Ukiki | bhvMakerUkiki | MODEL_MAKER_UKIKI | HAS_DIALOG |
| 90 | Moleman | bhvMoleman | MODEL_MAKER_MOLEMAN | HAS_DIALOG |
| 91 | Cobie | bhvCobie | MODEL_MAKER_COBIE | HAS_DIALOG |
| 92 | Conveyor | bhvConveyor | MODEL_MAKER_CONVEYOR_HALF | 0 |
| 93 | Timed Block | bhvTimedBlock | MODEL_MAKER_BLOCK_OFF | 0 |
| 94 | Star Trigger | bhvStaticObject | MODEL_MAKER_IMBUE_TRIGGER | BILLBOARD |
| 95 | Star Triggers | bhvHiddenStar | MODEL_TRANSPARENT_STAR | STAR |

#### 4.4.2 Object Flags

```c
#define OBJ_TYPE_BILLBOARD       (1 << 0)  // Always faces camera
#define OBJ_TYPE_TRAJECTORY      (1 << 1)  // Uses trajectory system
#define OBJ_TYPE_STAR            (1 << 2)  // Counts as a star
#define OBJ_TYPE_HAS_DIALOG      (1 << 3)  // Has dialog text
#define OBJ_TYPE_IMBUABLE        (1 << 4)  // Can receive imbue effects
#define OBJ_TYPE_IMBUABLE_COINS  (1 << 5)  // Imbue adds coins instead of replacing
#define OBJ_TYPE_IMBUABLE_TRIGGER (1 << 6) // Imbue activates trigger
```

#### 4.4.3 MB64-Specific Object Types (not in stock SM64)

Many object types reference custom behaviors and models that exist only in MB64:

- **Rex** (27) — `bhvRex`, `MODEL_REX`
- **Podoboo** (28) — `bhvPodoboo`, `MODEL_PODOBOO`
- **Crablet** (29) — `bhvCrablet`, `MODEL_MAKER_CRABLET`
- **Hammer Bro / Fire Bro** (30/31) — `bhvHammerBro`/`bhvFireBro`, `MODEL_HAMMER_BRO`
- **Chicken** (32) — `bhvChicken`, `MODEL_MAKER_CHICKEN`
- **Cosmic Phantasm** (33) — `bhvPhantasm`, `MODEL_MARIO` (dark Mario clone)
- **Motos** (23) — `bhvMotos`, `MODEL_MAKER_MOTOS`
- **Showrunner** (84) — `bhvShowrunner`, `MODEL_MAKER_SHOWRUNNER`
- **Crowbar** (85) — `bhvCrowbarPower`, `MODEL_MAKER_CROWBAR`
- **Bullet Bill Mask** (86) — `bhvBMask`, `MODEL_MAKER_MASK`
- **Conveyor** (92) — `bhvConveyor`, `MODEL_MAKER_CONVEYOR_HALF`
- **Timed Block** (93) — `bhvTimedBlock`, `MODEL_MAKER_BLOCK_OFF`
- **NPCs**: Toad (87), Tuxie (88), Ukiki (89), Moleman (90), Cobie (91)

Additionally, many existing SM64 enemies use **MB64-specific models** (prefixed `MODEL_MAKER_*`) that may have different geometry or textures from the vanilla counterparts.

### 4.5 Imbue System

Objects can receive "imbue" effects that modify their behavior:

```c
enum imbue {
    IMBUE_NONE,           // 0 — No imbue
    IMBUE_STAR,           // 1 — Drops a star when defeated
    IMBUE_THREE_COINS,    // 2 — Drops 3 coins
    IMBUE_ONE_COIN,       // 3 — Drops 1 coin
    IMBUE_GREEN_COIN,     // 4 — Drops a green coin (3 coin value)
    IMBUE_BLUE_COIN,      // 5 — Drops a blue coin (5 coin value)
    IMBUE_RED_SWITCH,     // 6 — Activates red switch
    IMBUE_BLUE_SWITCH,    // 7 — Activates blue switch
    IMBUE_RED_COIN,       // 8 — Drops a red coin (2 coin value)
    IMBUE_TRIGGER,        // 9 — Activates star trigger
    IMBUE_CROWBAR,        // 10 — Gives crowbar powerup
    IMBUE_BULLET_MASK,    // 11 — Gives Bullet Bill mask
    IMBUE_BADGE_BASE,     // 12 — Badge imbue
};
```

The imbue data table (`imbue_table[]` in `data.c`) maps each imbue type to coin count, display model, and color.

### 4.6 Collision Generation System

#### 4.6.1 Overview

Collision surfaces are **generated at runtime** from the terrain poly definitions — they are **NOT** stored in `.mb64` files. The collision system creates SM64 `Surface` structs on demand when Mario interacts with the level geometry.

#### 4.6.2 Key Functions

| Function | File | Description |
|----------|------|-------------|
| `mb64_create_surface(v1, v2, v3, isStatic)` | collision.c | Creates a new `Surface` struct with 3 vertices and the current collision type |
| `mb64_create_poly(poly, pos, rot)` | collision.c | Creates collision surfaces from a terrain poly; handles vertex transformation and quad→2-triangle splitting |
| `generate_block_collision(pos)` | collision.c | Generates collision for all faces of the tile at `pos` |
| `block_floor_collision(x, y, z)` | collision.c | Generates floor collision on demand (called when Mario needs floor data) |
| `block_ceil_collision(x, y, z)` | collision.c | Generates ceiling collision on demand |
| `block_wall_collision(x, y, f, z, r)` | collision.c | Generates wall collision on demand within radius `r` |
| `mb64_get_water_level(x, y, z)` | collision.c | Returns water surface height at world coordinates |
| `check_poles(m)` | collision.c | Checks if Mario is near a climbable pole |

#### 4.6.3 On-Demand Collision

Unlike vanilla SM64 which pre-builds all collision surfaces, MB64 generates collision **on demand** using a separate "block surface" pool. When the engine needs floor/ceiling/wall data:

1. Convert world position to grid coordinates
2. Allocate from the block surface pool (separate from the main surface pool)
3. Call `generate_block_collision()` for the relevant grid cells
4. After the collision check completes, the block surfaces are discarded (the pool is reset)

The `mb64_build_collision_type` variable controls which face directions are processed:
- 1 = floors only (UP-facing polys)
- 2 = ceilings only (DOWN-facing polys)
- 3 = walls only (horizontal-facing polys)

#### 4.6.4 Vertex Transformation

`mb64_create_poly()` transforms terrain poly vertices from local 16³ space to world coordinates:

```c
colVtxs[k][0] = GRID_TO_POS(pos[0]) + ((newVtx[k][0] - 8) * (TILE_SIZE/16));
colVtxs[k][1] = GRID_TO_POS(pos[1]) + ((newVtx[k][1] - 8) * (TILE_SIZE/16));
colVtxs[k][2] = GRID_TO_POS(pos[2]) + ((newVtx[k][2] - 8) * (TILE_SIZE/16));
```

Where `newVtx` is the poly's local vertices after rotation via `mb64_transform_vtx_with_rot()`. The `(v - 8) * 16` conversion maps the 0–16 local range to -128 to +128 world-unit offsets from the tile center.

#### 4.6.5 Collision Surface Types

The collision type (`mb64_curr_coltype`) is set based on the material:
- For floors: uses `TOPMAT(mat).col` (top material's collision type)
- For walls/ceilings: uses `MATERIAL(mat).col` (side material's collision type)
- Fences: `SURFACE_NO_CAM_COLLISION`
- Bars: `SURFACE_VANISH_CAP_WALLS`

#### 4.6.6 Water Level

`mb64_get_water_level()` determines the water surface height at a given position:

1. Check global water level (`mb64_lopt_waterlevel`)
2. Convert world coordinates to grid coordinates
3. If the grid cell is waterlogged, scan upward to find the topmost waterlogged cell
4. If the grid cell is not waterlogged, scan downward to find the nearest waterlogged cell
5. Determine if the water block is a "full block" (opaque top material) or partial
6. Return the water surface height, clamped to at least the global water level

---

## 5. Renderer Divergence

### 5.1 Microcode

MB64 targets the N64 RDP/RSP with the **F3DZEX** microcode (a variant of F3DEX2, from Animal Crossing/Dōbutsu no Mori). This is configured in the Makefile as `GRUCODE ?= f3dzex`.

The F3DEX2/F3DZEX microcode defines:
- **Display list commands** (`Gfx` struct) — RDP command packets
- **Vertex format** (`Vtx` struct) — 16-byte vertices with position, texture coordinates, color/normal
- **Render modes** — Z-buffered, anti-aliased, opaque/transparent combinations
- **Triangle/quad primitives** — up to 2 triangles per command (quads are split into 2 triangles)

### 5.2 Render Mode Table

MB64 defines 6 render modes corresponding to the material type enum:

```c
u32 mb64_render_mode_table[] = {
    /* MAT_OPAQUE */        G_RM_ZB_OPA_SURF    | G_RM_ZB_OPA_SURF2,
    /* MAT_DECAL */         G_RM_TEX_EDGE_DECAL | G_RM_TEX_EDGE_DECAL2,
    /* MAT_CUTOUT */        G_RM_AA_ZB_TEX_EDGE | G_RM_AA_ZB_TEX_EDGE2,
    /* MAT_CUTOUT_NOCULL */ G_RM_AA_ZB_TEX_EDGE | G_RM_AA_ZB_TEX_EDGE2,
    /* MAT_TRANSPARENT */   G_RM_AA_ZB_XLU_SURF | G_RM_AA_ZB_XLU_SURF2,
    /* MAT_SCREEN */        G_RM_VPLEX_SCREEN   | G_RM_VPLEX_SCREEN2,
};
```

### 5.3 Rendering Pipeline

The MB64 terrain rendering pipeline (`generate_terrain_gfx()` in `gfx.c`):

1. Sort tiles by `(type, mat)` index using `mb64_tile_data_indices[]`
2. For each material group, set the render mode and material texture
3. For each tile in the group, call `process_tile()` which:
   a. Gets the terrain definition for the tile type
   b. For each poly in the terrain, checks `should_cull()` to skip hidden faces
   c. For visible faces, emits vertices and triangle commands into the display list
   d. Handles growth (grass-side decals) based on `growthType` and `HAS_TOPMAT`
4. After all opaque tiles, render transparent tiles (water, ice, etc.)
5. Render special elements: fences, poles, bars, water plane, boundaries

### 5.4 Key Rendering Globals

| Variable | Type | Description |
|----------|------|-------------|
| `mb64_terrain_gfx[]` | `Gfx[]` | Display list buffer (MB64_GFX_SIZE = 20000 commands) |
| `mb64_terrain_vtx[]` | `Vtx[]` | Vertex buffer (MB64_VTX_SIZE = 50000 vertices) |
| `mb64_curr_gfx` | `Gfx*` | Current display list write pointer |
| `mb64_curr_vtx` | `Vtx*` | Current vertex write pointer |
| `mb64_gfx_index` | `u16` | Current command index |
| `mb64_uv_offset` | `s8` | UV offset for retro/MC point filtering (default -16) |
| `mb64_render_flip_normals` | `u8` | Flip normals (used for water tiles) |
| `mb64_render_vertical` | `u8` | Prioritize vertical UVs |
| `mb64_render_culling_off` | `u8` | Disable culling (custom theme preview) |
| `mb64_growth_render_type` | `u8` | Current growth rendering mode |
| `mb64_curr_poly_vert_count` | `u8` | 3 for triangles, 4 for quads |

### 5.5 Incompatibility with coopdx

The MB64 renderer and the coopdx renderer are **fundamentally incompatible**:

| Aspect | MB64 (N64) | coopdx (PC) |
|--------|------------|-------------|
| Graphics API | N64 RDP display lists (Gfx commands) | OpenGL / DirectX / Vulkan |
| Vertex format | `Vtx` (16 bytes: s16 pos[3], s16 tc[2], u8 col[4]) | GPU-native (float32 pos, UV, normals) |
| Textures | RDP tile descriptors, 4-bit/8-bit/16-bit TI formats | Standard image formats (PNG, DDS) |
| Microcode | F3DZEX (F3DEX2 variant) | N/A |
| Display list | Sequential Gfx command buffer | Modern GPU draw calls |
| Render modes | N64-specific combine modes | Shader-based rendering |
| Triangle output | 1-2 triangles per G_SP1Triangle/G_SP2Triangles | Indexed triangle buffers |

**The converter cannot reuse MB64's display lists.** It must decompose the level data into coopdx-native equivalents.

---

## 6. Converter Implications

### 6.1 Face Culling Replication

Since face culling is computed at runtime and not stored in `.mb64` files, the converter **must replicate the culling algorithm** to determine which faces to render. The algorithm depends on:

1. **Terrain poly definitions** — Each tile type has a fixed set of polys with faceshapes
2. **Grid adjacency** — Which tile occupies each neighboring cell
3. **Material classification** — The `BlockSideClassifications` of each material determines which faces can cull others
4. **Rotation** — Direction rotation must be applied correctly

The converter should:
1. Build the 3D grid from the tile array
2. For each tile, iterate over its terrain polys
3. For each poly, run `should_cull()` against the adjacent cell
4. Only emit geometry for non-culled faces

### 6.2 Theme Material Translation

The two-level material indirection must be resolved:

1. Read `mb64_lopt_theme` from the header
2. For each tile's `mat` field (0–9):
   a. Look up `mb64_theme_table[theme].mats[mat]` to get `mat_idx` and `topmat_idx`
   b. Look up `mb64_mat_table[mat_idx]` for side/bottom material (texture name, type, collision)
   c. Look up `mb64_mat_table[topmat_idx]` for top face material
3. For custom themes (`MB64_THEME_CUSTOM`):
   a. Use `mb64_custom_theme.mats[mat]` and `topmats[mat]` directly
   b. Check `topmatsEnabled[mat]` to determine if top material differs

The converter must maintain its own copy of the material table and theme table (or equivalent mappings) since these reference N64-specific RDP display lists (`Gfx*`) that are meaningless on PC.

### 6.3 Object Type Mapping

The converter must map MB64 object types to coopdx equivalents. The mapping falls into three categories:

**Category A — Direct equivalents** (exist in both MB64 and stock SM64/coopdx):
- Goomba, Bob-omb, Bully, Koopa, Red Coin, Blue Coin, etc.
- These can be mapped to standard coopdx behavior scripts

**Category B — MB64-specific behaviors** (exist only in MB64):
- Rex, Chicken, Crablet, Motos, Showrunner, Hammer Bro, Fire Bro, Cosmic Phantasm
- Conveyor, On-Off Button/Block, Timed Block, Crowbar, Bullet Bill Mask
- MB64-specific NPCs (Toad, Tuxie, Ukiki, Moleman, Cobie)
- These require porting the MB64 behavior scripts and models as coopdx mod assets

**Category C — MB64-specific models for existing behaviors**:
- Many objects use `MODEL_MAKER_*` models that differ from vanilla SM64
- The converter should either use the MB64 models (ported as mod assets) or fall back to vanilla models

### 6.4 Collision Surface Generation

The converter must generate collision data for the coopdx level format. Since MB64 generates collision on demand, the converter must:

1. Pre-generate all collision surfaces for the entire level
2. Use the same vertex transformation formula as `mb64_create_poly()`
3. Assign the correct surface types from the material's `col` field
4. Handle special cases:
   - Fences: `SURFACE_NO_CAM_COLLISION`
   - Bars: `SURFACE_VANISH_CAP_WALLS`
   - Troll blocks: visible but no collision
   - Water blocks: collision depends on `is_water_fullblock()`
   - Cull markers: no collision, no rendering

### 6.5 Trajectory Handling

Trajectories are stored as compressed waypoints (`mb64_comptraj`) in the header. The converter must:

1. Decompress trajectories by converting grid coordinates back to world positions
2. Map trajectory-dependent objects (Platform on Track, Koopa the Quick, Bowling Ball) to their trajectories
3. Emit trajectories in the coopdx level format (likely as a list of waypoints)

### 6.6 Boundary and Water

The converter must handle:

- **Boundaries**: 6 types (void, plain, valley, chasm, plateau, interior) with varying combinations of inner floor, outer floor, inner walls, outer walls, and ceiling
- **Global water level**: Stored as grid Y coordinate in `mb64_lopt_waterlevel`
- **Per-tile waterlogging**: Individual tiles can be waterlogged, creating local water volumes above the global water level
- **Water surface height**: Computed by `mb64_get_water_level()`, which considers both the global level and waterlogged tiles

### 6.7 Summary of Data Flow for Converter

```
.mb64 file
    │
    ├── mb64_level_save_header
    │   ├── theme index → resolve theme table
    │   ├── custom theme → override material indices
    │   ├── level options → boundary, water, background
    │   └── trajectories → decompress to world coordinates
    │
    ├── mb64_tile_data[]
    │   ├── x, y, z → grid position
    │   ├── type → terrain poly definition
    │   ├── mat → theme slot → material texture + collision type
    │   ├── rot → rotate terrain polys
    │   └── waterlogged → water volume data
    │
    └── mb64_object_data[]
        ├── type → mb64_object_type_list[] → behavior, model, flags
        ├── x, y, z → grid position → world position
        ├── rot → facing angle / trajectory index
        ├── bparam → behavior parameter
        └── imbue → imbue effect type
```

### 6.8 Resolution of Prior Unknowns

The following TODO items from `MB64_format.md` are now resolved:

| Unknown | Resolution |
|---------|------------|
| Exact struct layout for header, geometry, object list | Fully documented in §2.4–2.6 |
| Whether binary format includes magic/version | Yes: `file_header[10] = "MB64-v1.1"`, `version = 1` |
| How tile theme data is serialized | As `mb64_custom_theme` in header (34 bytes); themes are not serialized per-tile — only the theme index is stored |
| Whether face culling data is embedded in .mb64 | **No** — face culling is computed at runtime from terrain polys + grid adjacency |

The following TODO items from `MB64_memory_representation.md` are now resolved:

| Unknown | Resolution |
|---------|------------|
| Exact struct names and field layouts | Fully documented in §3 |
| How face culling is implemented | Per-block comparison using `should_cull()`, `get_faceshape()`, and `get_side_class()` — documented in §4.2 |
| What texture descriptor format MB64 uses | Materials are `mb64_material` structs with `Gfx *gfx` (RDP display list pointer), `u8 type`, `TerrainData col` — §3.6 |
| How object spawn data is structured | `mb64_obj` with type→`mb64_object_type_list[]` mapping — §2.6, §4.4 |
| Whether MB64 uses compressed/RLE geometry | **No** — raw tile array with `(type, mat)` sorting; collision is generated on demand, not stored |
| How custom behaviors are stored | Not stored in .mb64 — they are compiled into the ROM. Object `type` field indexes into the hardcoded `mb64_object_type_list[]` |
| How behavior IDs are assigned | Sequential enum values in `data.h`; no collision with coopdx's registry since these are separate binaries |
| List of known MB64-specific behavior scripts | Documented in §4.4.3 |
