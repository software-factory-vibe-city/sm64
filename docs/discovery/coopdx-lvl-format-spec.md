# coopdx `.lvl` Target Format Specification

This document specifies the exact binary format of coopdx (sm64ex-coop with DynOS modding support) `.lvl` files. It is the contract that a converter must produce for output `.lvl` files to be compatible with the coopdx runtime.

---

## 1. File Container — Compression

### 1.1 Compressed `.lvl` Format (Standard)

On disk a `.lvl` file is zlib-compressed with an 16-byte header preceding the compressed payload:

| Offset | Size | Content |
|--------|------|---------|
| `0x00` | 8    | **Magic**: `0x4E4942534F4E5944` (little-endian u64). Bytes: `44 59 4F 4E 53 42 49 4E` — ASCII `"DYOSBIN\0"` |
| `0x08` | 8    | **Uncompressed size** (little-endian `u64`) |
| `0x10` | *var* | zlib-compressed data (compression level: `Z_BEST_COMPRESSION = 9`) |

To decompress: read magic → read uncompressed size → `uncompress()` the remainder. The result is a raw byte buffer containing the typed chunk data (Section 2).

### 1.2 Uncompressed Fallback

If the first 8 bytes do **not** match the magic constant, the file is read as raw uncompressed data directly starting at offset `0x00`. The entire file contents are treated as the decompressed chunk stream.

### 1.3 Magic Constant in Code

```c
// dynos_bin_compress.cpp
static const u64 DYNOS_BIN_COMPRESS_MAGIC = 0x4E4942534F4E5944llu;
```

---

## 2. Chunk Stream Format (Decompressed Buffer)

The buffer after decompression is a stream of **chunks** concatenated back-to-back:

```
[u8 type][type-specific data...][u8 type][type-specific data...] ...
```

Each chunk begins with a 1-byte `DATA_TYPE_*` tag. The parser reads chunks sequentially and stops when it encounters `DATA_TYPE_NONE` (0) or an unrecognized type value.

### 2.1 String Encoding

Every chunk has a name field serialized with the `String` class encoding:

| Bytes | Content |
|-------|---------|
| 1     | **Length** (`u8`, 0–255) |
| N     | **Characters** — raw bytes, no null terminator |

Example: `"arena"` → `<05> 61 72 65 6E 61`

---

## 3. DATA_TYPE Enum

Defined in `data/dynos.cpp.h` as an implicitly enumerated C++ enum starting at 0:

| Value | Name | Relevance |
|-------|------|-----------|
| 0 | `DATA_TYPE_NONE` | Terminates chunk stream |
| 1 | `DATA_TYPE_LIGHT` | Standard 3-light structs |
| 2 | `DATA_TYPE_TEXTURE` | PNG or raw texture data |
| 3 | `DATA_TYPE_VERTEX` | Vertex buffers (Vtx[]) |
| 4 | `DATA_TYPE_DISPLAY_LIST` | Gfx command buffers |
| 5 | `DATA_TYPE_GEO_LAYOUT` | Geo layout command arrays |
| 6 | `DATA_TYPE_ANIMATION_VALUE` | Animation data (not needed for basic levels) |
| 7 | `DATA_TYPE_ANIMATION_INDEX` | Animation data (not needed for basic levels) |
| 8 | `DATA_TYPE_ANIMATION` | Animation data (not needed for basic levels) |
| 9 | `DATA_TYPE_ANIMATION_TABLE` | Animation data (not needed for basic levels) |
| 10 | `DATA_TYPE_GFXDYNCMD` | Dynamic gfx commands (not needed for basic levels) |
| 11 | `DATA_TYPE_COLLISION` | Collision data |
| 12 | `DATA_TYPE_LEVEL_SCRIPT` | Level script (entry script) |
| 13 | `DATA_TYPE_MACRO_OBJECT` | Macro objects (coins, enemies, etc.) |
| 14 | `DATA_TYPE_TRAJECTORY` | Trajectory / path data |
| 15 | `DATA_TYPE_MOVTEX` | Moving texture data |
| 16 | `DATA_TYPE_MOVTEXQC` | Moving texture quad collections |
| 17 | `DATA_TYPE_ROOMS` | Room surface data |
| 18 | `DATA_TYPE_LIGHT_T` | Colored/directional light |
| 19 | `DATA_TYPE_AMBIENT_T` | Ambient light color table |
| 20 | `DATA_TYPE_TEXTURE_LIST` | Texture references |
| 21 | `DATA_TYPE_TEXTURE_RAW` | Raw pixel texture data |
| 22 | `DATA_TYPE_BEHAVIOR_SCRIPT` | Behavior scripts (.bhv files only) |
| 23 | `DATA_TYPE_UNUSED` | Reserved |
| 24 | `DATA_TYPE_LIGHT_0` | Ambient-only light |

---

## 4. Pointer Encoding

Pointer fields in level scripts, display lists, and geo layouts can contain special magic codes instead of raw address values.

### 4.1 Magic Constants

```c
#define FUNCTION_CODE   (u32) 0x434E5546  // "FUNC" — function index
#define POINTER_CODE    (u32) 0x52544E50  // "PNTR" — named chunk reference
#define LUA_VAR_CODE    (u32) 0x5641554C  // "LUAV" — Lua variable reference
#define TEX_REF_CODE    (u32) 0x52584554  // "TEXR" — texture duplicate reference
```

### 4.2 Encoding Layouts

**FUNCTION_CODE** (`0x434E5546`):
```
u32  FUNCTION_CODE
s32  function_index   // resolved via DynOS_Builtin_Func_GetFromIndex()
```

**POINTER_CODE** (`0x52544E50`):
```
u32  POINTER_CODE
String  chunk_name    // name of the referenced chunk
s32   offset_index    // byte offset into the chunk data
```

**LUA_VAR_CODE** (`0x5641554C`):
```
u32  LUA_VAR_CODE
String  token_name   // Lua variable name
```

**TEX_REF_CODE** (`0x52584554`) — only in texture chunks:
```
u32  TEX_REF_CODE
String  original_texture_name  // name of the original (non-duplicate) texture
```

### 4.3 Raw Values

If a u32 value does **not** match any of the four codes above, it is treated as a raw/literal value (e.g. a direct number, not a pointer).

---

## 5. Chunk Format Specifications

Each chunk format below shows the exact binary layout after the `u8 type` tag. All multi-byte values are little-endian.

### 5.1 `DATA_TYPE_LIGHT` (1)

```
u8       type = 1
String   name
Lights1  data
```

`Lights1` is 3 consecutive `Light` structs (directional light + ambient light + fill light). Each `Light` struct:

| Offset | Size | Field |
|--------|------|-------|
| 0x00   | 3    | `col[3]` — RGB color (u8 each) |
| 0x03   | 1    | padding |
| 0x04   | 3    | `dir[3]` — direction vector (s8 each) |
| 0x07   | 1    | padding |

Total: 3 × 8 = 24 bytes for a `Lights1`.

### 5.2 `DATA_TYPE_LIGHT_T` (18)

```
u8       type = 18
String   name
Light_t  data   // raw binary struct copy (Write<Light_t> / Read<Light_t>)
```

`Light_t` contains color and direction data as raw binary.

### 5.3 `DATA_TYPE_AMBIENT_T` (19)

```
u8         type = 19
String     name
Ambient_t  data   // raw binary struct copy
```

`Ambient_t` contains two RGB ambient colors as raw binary.

**Note**: At load time the parser allocates `sizeof(Light_t)` (not `sizeof(Ambient_t)`) due to a PC port quirk (`// HACK: allocate for Light_t size`), but the data read is `sizeof(Ambient_t)`.

### 5.4 `DATA_TYPE_LIGHT_0` (24)

```
u8       type = 24
String   name
Lights0  data   // raw binary struct copy
```

### 5.5 `DATA_TYPE_TEXTURE` (2)

```
u8     type = 2
String name
// --- variant A: PNG data ---
s32    pngDataCount  // Array<u8>.Count() serialized as s32; -1 means empty
u8[]   png_data[pngDataCount]  // only if count > 0

// --- variant B: texture duplicate ---
u32    TEX_REF_CODE  // 0x52584554
String original_texture_name
```

When the loader reads the first `u32` after the name and finds `TEX_REF_CODE`, it treats the chunk as a duplicate, looks up the original texture by name, and copies its data.

### 5.6 `DATA_TYPE_TEXTURE_RAW` (21)

```
u8     type = 21
String name
s32    rawFormat   // e.g. G_IM_FMT_RGBA
s32    rawSize     // e.g. G_IM_SIZ_32b
s32    rawWidth
s32    rawHeight
u8[]   raw_data    // Array<u8> serialization: s32 count + bytes[count]
```

### 5.7 `DATA_TYPE_TEXTURE_LIST` (20)

```
u8     type = 20
String name
// Pointer references to textures (same pointer encoding: POINTER_CODE or TEXT_REF_CODE)
```

### 5.8 `DATA_TYPE_VERTEX` (3)

```
u8     type = 3
String name
u32    count    // number of Vtx elements (see f32 sentinel caveat below)
// [Vtx entries follow based on mode]
```

**s16 mode (default)** — each Vtx is **16 bytes**:

| Offset | Type | Size | Field |
|--------|------|------|-------|
| 0x00   | s16  | 2    | `ob[0]` — position X |
| 0x02   | s16  | 2    | `ob[1]` — position Y |
| 0x04   | s16  | 2    | `ob[2]` — position Z |
| 0x06   | s16  | 2    | `flag` |
| 0x08   | s16  | 2    | `tc[0]` — texture U |
| 0x0A   | s16  | 2    | `tc[1]` — texture V |
| 0x0C   | s8   | 1    | `n[0]` — normal X |
| 0x0D   | s8   | 1    | `n[1]` — normal Y |
| 0x0E   | s8   | 1    | `n[2]` — normal Z |
| 0x0F   | u8   | 1    | `a` — alpha |

**f32 mode** — detected at load time by reading the first vertex's position:

```
s32 sentinel_0 = 0x00003346  // written as 33 46 in s16 positions
s32 sentinel_1 = 0x00005632  // written as 56 32
s32 sentinel_2 = 0x00005854  // written as 58 54
```

When `ob = (0x3346, 0x5632, 0x5854)` is detected:
1. Subtract 1 from `count`
2. Switch to f32 mode for all subsequent vertices

In f32 mode, each Vtx is **28 bytes**:

| Offset | Type | Size | Field |
|--------|------|------|-------|
| 0x00   | f32  | 4    | `ob[0]` — position X |
| 0x04   | f32  | 4    | `ob[1]` — position Y |
| 0x08   | f32  | 4    | `ob[2]` — position Z |
| 0x0C   | s16  | 2    | `flag` |
| 0x0E   | s16  | 2    | `tc[0]` |
| 0x10   | s16  | 2    | `tc[1]` |
| 0x12   | s8   | 1    | `n[0]` |
| 0x13   | s8   | 1    | `n[1]` |
| 0x14   | s8   | 1    | `n[2]` |
| 0x15   | u8   | 1    | `a` |

F32 mode is used when vertex positions exceed the s16 range (−32767 to +32767).

### 5.9 `DATA_TYPE_DISPLAY_LIST` (4)

```
u8     type = 4
String name
u32    count   // number of Gfx elements
// [Gfx entries follow]
```

Each Gfx entry is stored as two u32 words:

```
u32  words.w0   // raw command bytes
u32  words.w1   // either raw data or pointer encoded (see Section 4)
```

Total per entry: 8 bytes.

The pointer encoding applies when `w1` references another chunk (e.g. vertex buffer, texture, or display list). The loader checks `w1` against the magic codes.

### 5.10 `DATA_TYPE_GEO_LAYOUT` (5)

```
u8     type = 5
String name
u32    count   // number of GeoLayout elements
// [GeoLayout entries follow]
```

Each GeoLayout entry is a single `u32` (4 bytes). When the value matches a pointer code, the loader reads additional data to resolve the pointer (FUNCTION_CODE → function index, POINTER_CODE → chunk name + offset).

### 5.11 `DATA_TYPE_COLLISION` (11)

```
u8        type = 11
String    name
u32       count   // number of Collision elements (s16 each)
Collision data[count]   // array of s16 values
```

#### Collision Command Sequence (s16 values)

Collision data is a sequence of `s16` tokens forming structured commands:

| Command | Tokens | Description |
|---------|--------|-------------|
| `COL_INIT()` | `0` | Begin collision data |
| `COL_VERTEX_INIT(n)` | `n` | Allocate n vertices |
| `COL_VERTEX(x, y, z)` | `n` per vertex | × n, each vertex has 3 s16 values |
| `COL_TRI_INIT(surface_type, n)` | `surface_type`, `n` | Begin triangles |
| `COL_TRI(v0, v1, v2)` | `3` per triangle | × n triangles |
| `COL_TRI_STOP()` | `0` | End triangle section |
| `COL_SPECIAL_INIT(n)` | `n` | Begin special objects (optional) |
| `SPECIAL_OBJECT(id, x, y, z)` | `4` | × n special objects |
| `SPECIAL_OBJECT_WITH_YAW(id, x, y, z, yaw)` | `5` | With yaw |
| `SPECIAL_OBJECT_WITH_YAW_AND_PARAM(id, x, y, z, yaw, param)` | `6` | With yaw and extra param |
| `COL_WATER_BOX_INIT(n)` | `n` | Begin water boxes (optional) |
| `COL_WATER_BOX(id, left, right, front, back, y)` | `6` | × n water boxes |
| `COL_END()` | `0` | Terminator |

### 5.12 `DATA_TYPE_LEVEL_SCRIPT` (12)

```
u8     type = 12
String name
u32    count   // number of LevelScript elements (u32 each)
u32    data[count]
```

Each element is a `u32`. See Section 6 for the level script command format.

### 5.13 `DATA_TYPE_MACRO_OBJECT` (13)

```
u8            type = 13
String        name
u32           count   // number of MacroObject elements
MacroObject   data[count]  // s16 values each
```

Macro objects use `MACRO_OBJECT()` and `MACRO_OBJECT_WITH_BEH_PARAM()` commands, terminated by `MACRO_OBJECT_END()`.

### 5.14 `DATA_TYPE_TRAJECTORY` (14)

```
u8         type = 14
String     name
u32        count
Trajectory data[count]  // s16 values each
```

Trajectory points use `TRAJECTORY_POS(id, x, y, z)` commands, terminated by `TRAJECTORY_END()`.

### 5.15 `DATA_TYPE_MOVTEX` (15)

```
u8     type = 15
String name
u32    count
Movtex data[count]  // s16 values each
```

Moving texture commands include `MOV_TEX_INIT_LOAD`, `MOV_TEX_4_BOX_TRIS`, `MOV_TEX_DEFINE`, `MOV_TEX_SPD`, `MOV_TEX_TRIS`, `MOV_TEX_LIGHT_TRIS`, and end with `MOV_TEX_END()` or `MOV_TEX_ROT_END()`.

### 5.16 `DATA_TYPE_MOVTEXQC` (16)

```
u8     type = 16
String name
u32    count   // number of s16 elements
s16    data[count]
```

### 5.17 `DATA_TYPE_ROOMS` (17)

```
u8     type = 17
String name
u32    count   // number of u8 elements
u8     data[count]  // raw room surface bytes
```

### 5.18 `DATA_TYPE_BEHAVIOR_SCRIPT` (22) — `.bhv` files only

```
u8     type = 22
String name
u8     majorVersion  // 1
u8     minorVersion  // 0
u8     patchVersion  // 1
u32    count         // number of BehaviorScript elements
u32    data[count]   // raw or pointer-encoded values
```

Behavior script chunks are **NOT** stored inside `.lvl` files. They are loaded separately from `mods/*/` folders as `.bhv` files.

### 5.19 `DATA_TYPE_GFXDYNCMD` (10)

```
u8        type = 10
String    name
u32       count
GfxDynCmd data[count]  // s32 values each
```

Used for dynamic gfx commands generated at runtime.

---

## 6. Level Script Chunk Format

### 6.1 Command Binary Layout

A `DATA_TYPE_LEVEL_SCRIPT` chunk contains an array of `u32` words forming level commands. Each command is encoded as:

- **Byte 0** (bits 0–7 of word 0): command size in bytes
- **Byte 1** (bits 8–15 of word 0): opcode
- **Bytes 2–3** (bits 16–31 of word 0): command-specific data (often arg0)

Subsequent words contain further arguments. The command size determines how many total u32 words the command occupies.

**Important**: In `.lvl` binary files (co-opdx DynOS format), the layout is:

```
u32 word0:  (arg0 << 16) | (opcode << 8) | size
```

This is the standard SM64 `LevelScript` encoding where:
- `size` is in the lowest 8 bits
- `opcode` is in bits 8–15
- Remaining 16 bits are arg0

For commands longer than 1 word, arguments follow as additional u32 values. Pointer arguments are encoded using the pointer encoding (Section 4).

### 6.2 Level Command Opcodes

| Opcode | Command | Size (bytes) | Words | Description |
|--------|---------|-------------:|------:|-------------|
| 0x00 | `EXECUTE` | 16 | 4 | Execute another script in MIO0/segment |
| 0x01 | `EXIT_AND_EXECUTE` | 16 | 4 | Current script exit + execute another |
| 0x02 | `EXIT` | 4 | 1 | Exit current script |
| 0x03 | `SLEEP` | 4 | 1 | Sleep for N frames |
| 0x04 | `SLEEP_BEFORE_EXIT` | 4 | 1 | Sleep N frames then exit |
| 0x05 | `JUMP` | 8 | 2 | Jump to script pointer (4-byte arg) |
| 0x06 | `JUMP_LINK` | 8 | 2 | Jump + save return address |
| 0x07 | `RETURN` | 4 | 1 | Return from jump link |
| 0x08 | `JUMP_LINK_PUSH_ARG` | 4 | 1 | Push args for jump link |
| 0x09 | `JUMP_N_TIMES` | 4 | 1 | Pop arg, jump if N > 0 |
| 0x0A | `LOOP_BEGIN` | 4 | 1 | Begin loop |
| 0x0B | `LOOP_UNTIL` | 8 | 2 | End loop condition |
| 0x0C | `JUMP_IF` | 12 | 3 | Conditional jump |
| 0x0E | `SKIP_IF` | 8 | 2 | Conditional skip |
| 0x0F | `SKIP` | 4 | 1 | Skip N commands |
| 0x11 | `CALL` | 8 | 2 | Call subroutine |
| 0x13 | `SET_REG` | 4 | 1 | Set return register |
| **0x1B** | **INIT_LEVEL** | **4** | **1** | **Initialize level (REQUIRED)** |
| 0x1C | `CLEAR_LEVEL` | 4 | 1 | Clear level (optional cleanup) |
| **0x1D** | **ALLOC_LEVEL_POOL** | **4** | **1** | **Allocate level pool (REQUIRED)** |
| **0x1E** | **FREE_LEVEL_POOL** | **4** | **1** | **Free level pool (REQUIRED)** |
| 0x18 | `LOAD_MIO0` | 8 or 12 | 2–3 | Load MIO0 segment |
| 0x19 | `LOAD_RAW` | 8 or 12 | 2–3 | Load raw segment |
| **0x1F** | **AREA** | **8** | **2** | **Begin area definition** |
| **0x20** | **END_AREA** | **4** | **1** | **End area definition** |
| 0x21 | `LOAD_MODEL_FROM_DL` | 8 | 2 | Load model from display list |
| **0x22** | **LOAD_MODEL_FROM_GEO** | **8** | **2** | **Load model from geo layout** |
| 0x24 | `OBJECT_WITH_ACTS` | 24 | 6 | Spawn object with act mask |
| **0x25** | **MARIO** | **12** | **3** | **Mario object spawn** |
| 0x26 | `WARP_NODE` | 8 | 2 | Define warp node |
| 0x27 | `PAINTING_WARP_NODE` | 8 | 2 | Painting warp |
| 0x28 | `INSTANT_WARP` | 12 | 3 | Instant warp offset |
| **0x29** | **LOAD_AREA** | **4** | **1** | **Load area** |
| 0x2A | `LOAD_COLLISION_DATA` | 8 | 2 | Load collision pointer |
| 0x2B | **MARIO_POS** | **12** | **3** | **Mario start position** |
| 0x2C | `SET_TERRAIN_DATA` | 8 | 2 | Set terrain (alias for TERRAIN) |
| **0x2E** | **TERRAIN** | **8** | **2** | **Set terrain/collision data** |
| 0x2F | `ROOMS` | 8 | 2 | Set room data pointer |
| 0x30 | `SHOW_DIALOG` | 4 | 1 | Show dialog index |
| 0x36 | `SET_BACKGROUND_MUSIC` | 8 | 2 | Set music preset + sequence |
| **0x39** | **MACRO_OBJECTS** | **8** | **2** | **Set macro object data** |
| 0x3A | `SET_AREA_MODEL` | 4 | 1 | Set area model |

#### Coopdx Extensions

| Opcode | Command | Description |
|--------|---------|-------------|
| 0x41 | `LOAD_MODEL_FROM_GEO_EXT` | Loads model with coopdx extension |
| 0x42 | `JUMP_AREA_EXT` | Jumps to area with extension |

### 6.3 Binary Encoding Examples

**`INIT_LEVEL()`** — size=4, opcode=0x1B:
```
u32  0x001B0004   // size=4, opcode=0x1B, arg0=0
```

**`SLEEP(2)`** — size=4, opcode=0x03, arg0=2:
```
u32  0x00030004 | (2 << 16)   // 0x00020304 (but actually: arg0<<16 | opcode<<8 | size)
                                // = 0x00020304
```

Wait — let me re-derive the binary encoding precisely from the macros:

From `level_commands.h` macros:
```c
#define INIT_LEVEL() 0x1B, 0x04
```

These are emitted as raw s16 values when parsed. In the source C code, `LevelScript` is an `s32` array. The macros expand to individual bytes in the script array. When compiled to binary, each command entry is stored as `s32` values.

The actual encoding in the `.lvl` file (u32 per element) uses the standard SM64 layout:

```c
// Each LevelScript entry is s32 (4 bytes)
// The first word contains:
//   bits 0-7:   size (bytes)
//   bits 8-15:  opcode
//   bits 16-31: arg0 value
```

For `INIT_LEVEL()` where the source is just `{0x04, 0x1B}`:
- size = 0x04
- opcode = 0x1B
- arg0 = 0 (no arguments)
- **Binary**: `(0 << 16) | (0x1B << 8) | 0x04` = `0x00001B04`

For `SLEEP(2)` where source is `{0x04, 0x03, 0x00, 0x02}`:
- size = 0x04
- opcode = 0x03
- arg0 = 2
- **Binary**: `(2 << 16) | (0x03 << 8) | 0x04` = `0x00020304`

For `LOAD_MODEL_FROM_GEO(1, geo_ptr)` where source is `{0x08, 0x22, 0x00, 0x01, geo_ptr}`:
- Word 0: `(1 << 16) | (0x22 << 8) | 0x08` = `0x00012208`
- Word 1: pointer to geo layout (raw or POINTER_CODE encoded)

---

## 7. Minimum Working Level Requirements

### 7.1 Required Chunks

A `.lvl` file that produces a playable custom level **must** contain:

| # | Chunk Type | Purpose |
|---|-----------|---------|
| 1 | `DATA_TYPE_LEVEL_SCRIPT` | Entry script with INIT/ALLOC/AREA/MARIO/TERRAIN/END_AREA/FREE sequence |
| 2 | `DATA_TYPE_COLLISION` | At least one collision chunk referenced by the TERRAIN command |
| 3 | `DATA_TYPE_GEO_LAYOUT` | At least one geo layout for the area and for loaded models |
| 4 | `DATA_TYPE_DISPLAY_LIST` | Display lists referenced by model geo commands |
| 5 | `DATA_TYPE_TEXTURE` | Textures for all display lists (or raw textures via `DATA_TYPE_TEXTURE_RAW`) |
| 6 | `DATA_TYPE_VERTEX` | Vertex buffers used by display lists |

### 7.2 Required Level Script Sequence

The entry script (`DATA_TYPE_LEVEL_SCRIPT`) must contain at minimum:

```
INIT_LEVEL()                    // Initialize the level
ALLOC_LEVEL_POOL()              // Allocate memory pool

AREA(1, area_geo_layout)        // Begin area 1 with geo layout
    LOAD_MODEL_FROM_GEO(model_id, model_geo)   // At least one visible model
    MARIO(actor_slot, beh_arg, beh_ptr)          // Mario spawn object
    MARIO_POS(1, yaw, x, y, z)                    // Mario starting position
    LOAD_AREA(1)                                   // Actually load the area
    TERRAIN(collision_data_ptr)                    // Set collision data
    // Optional but typical:
    WARP_NODE(id, destLevel, destArea, destNode, flags)
END_AREA()                      // End area definition

FREE_LEVEL_POOL()               // Free the memory pool
```

Commands marked with **bold** in Section 6.2 are mandatory.

### 7.3 Pointer Dependencies

All pointer references in the level script must resolve to chunks within the same `.lvl` file:

- `TERRAIN(collision_ptr)` → named pointer to a `DATA_TYPE_COLLISION` chunk
- `LOAD_MODEL_FROM_GEO(model_id, geo_ptr)` → pointer to a `DATA_TYPE_GEO_LAYOUT` chunk
- `MARIO(..., beh_ptr)` → pointer to a behavior script (typically loaded externally as `.bhv`)
- `MACRO_OBJECTS(macro_ptr)` → pointer to a `DATA_TYPE_MACRO_OBJECT` chunk
- Geo layout commands referencing display lists → pointers to `DATA_TYPE_DISPLAY_LIST` chunks

---

## 8. Companion File Formats

### 8.1 `.col` Files (Standalone Collision)

`.col` files are standalone collision data, loaded separately from `.lvl` files. They have the same compression format (Section 1) and contain exactly one chunk:

```
// File: <name>.col
// Decompressed:
u8          type = DATA_TYPE_COLLISION (11)
String      name        // collision identifier name
u32         count       // number of s16 collision elements
s16         data[count] // collision commands (COL_INIT, COL_VERTEX_*, etc.)
```

A `.col` file can be either compressed (with magic header) or uncompressed.

### 8.2 `.bhv` Files (Behavior Scripts)

`.bhv` files contain behavior script data loaded separately from `.lvl` files:

```
// File: <name>.bhv
// Decompressed:
u8          type = DATA_TYPE_BEHAVIOR_SCRIPT (22)
String      name
u8          majorVersion   // currently 1
u8          minorVersion   // currently 0
u8          patchVersion   // currently 1
u32         count          // number of script elements
u32         data[count]    // behavior commands (raw or pointer-encoded)
```

Behavior scripts define object AI, interactions, and animations. They are pointed to by `MARIO`, `OBJECT`, and `OBJECT_WITH_ACTS` commands in the level script.

---

## 9. `.lvl` ↔ `level_register()` Relationship

### 9.1 Registration

Custom levels are registered via the Lua `level_register()` function:

```lua
local level_id = level_register(scriptEntryName, courseNum, fullName, shortName,
                                 acousticReach, echo1, echo2, echo3)
```

### 9.2 Script Lookup

When `level_register` is called, the game:

1. Calls `dynos_get_level_script(scriptEntryName)` which maps to `DynOS_Lvl_GetScript()`
2. Searches all loaded DynOS packs for a `DATA_TYPE_LEVEL_SCRIPT` chunk whose **name** matches `scriptEntryName` exactly (string comparison)
3. Returns a pointer to the script data

### 9.3 File Naming Convention

By convention the `.lvl` filename matches the script entry name:

```
File:  mods/<mod_name>/levels/<scriptEntryName>.lvl
```

**The name inside the LEVEL_SCRIPT chunk must exactly match the `scriptEntryName` string passed to `level_register()`.**

### 9.4 Example

```lua
level_register('level_arena_origin_entry', COURSE_NONE, 'Origin', 'origin',
               28000, 0x08, 0x08, 0x08)
```

- File: `mods/arena/levels/level_arena_origin_entry.lvl`
- Inside the file, a chunk with `type=12 (LEVEL_SCRIPT)` and `name="level_arena_origin_entry"`

---

## 10. Cross-Chunk References

### 10.1 Pointer Resolution

Pointer codes (`POINTER_CODE`) in level scripts and display lists reference other chunks by name. The format is:

```
u32     0x52544E50  (POINTER_CODE)
String  target_chunk_name
s32     byte_offset_into_target   // typically 0 for the start of the chunk's data
```

### 10.2 Geo Layout Pointers

In geo layout chunks, `FUNCTION_CODE` references built-in geo functions, and `POINTER_CODE` references display lists:

```
POINTER_CODE → "dl_name" + 0   // references a DISPLAY_LIST chunk named "dl_name"
FUNCTION_CODE → function_index  // references a built-in geo function
```

### 10.3 Display List Pointers

In display list chunks, `w1` can contain:

```
POINTER_CODE → "vtx_name" + 0  // references a VERTEX chunk named "vtx_name"
POINTER_CODE → "tex_name" + 0  // references a TEXTURE chunk named "tex_name"
POINTER_CODE → "dl_name" + 0   // references another DISPLAY_LIST chunk
FUNCTION_CODE → function_index  // references a built-in gfx function
```

---

## 11. Endianness Summary

| Value | Endianness |
|-------|-----------|
| Magic header u64 | Little-endian |
| Uncompressed size u64 | Little-endian |
| String length u8 | N/A |
| Chunk type u8 | N/A |
| All counts (u32, s32, u16, s16) | Little-endian |
| All chunk data (u32, s32, f32, u16, s16, u8) | Little-endian |

## 12. Implementation Notes for Converter

1. **Compression is mandatory for the final `.lvl` file.** While the loader accepts uncompressed files, all shipped `.lvl` files in the arena mod are compressed. The converter must compress with zlib at level 9.

2. **String encoding must be length-prefixed.** Never use null-terminated strings.

3. **POINTER_CODE encoding is required for cross-chunk references.** Raw pointer values are meaningless across loads — always use the named reference format.

4. **Chunk ordering does not matter** for loading (chunks are sorted by `mLoadIndex` at generation time), but all chunks must be present in the final file.

5. **The entry script name is critical.** A mismatch between the chunk name and the `level_register()` argument means the level will fail to load.

6. **Collision data must end with COL_END().** The parser validates this and will error if missing.
