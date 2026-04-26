# SM64ex-coop (coopdx): Notes and Annotations

This document is a comprehensive technical reference for the `sm64ex-coop` (a.k.a. **sm64coopdx**, hereafter "coopdx") source tree, produced by direct reading of the codebase. It is the companion to [`sm64-mb64-notes-and-annotations.md`](sm64-mb64-notes-and-annotations.md) and intended to support development of the converter that translates `.mb64` level files into coopdx-loadable mod assets (Strategy B).

All claims below are traceable to specific source paths. File:line references are written like `data/dynos_bin_compress.cpp:8`. Items still unresolved are flagged in [§8 — Open Questions / TODO](#8-open-questions--todo).

---

## Table of Contents

1. [File Layout](#1-file-layout)
2. [DynOS — Dynamic Asset Loading System](#2-dynos--dynamic-asset-loading-system)
3. [Lua API Surface](#3-lua-api-surface)
4. [Mod Activation Flow](#4-mod-activation-flow)
5. [Object / Behavior Registration](#5-object--behavior-registration)
6. [Divergence from Stock SM64 / sm64ex / sm64-port](#6-divergence-from-stock-sm64--sm64ex--sm64-port)
7. [The Arena Mod as a Working Reference](#7-the-arena-mod-as-a-working-reference)
8. [Open Questions / TODO](#8-open-questions--todo)

---

## 1. File Layout

### 1.1 Top-Level Directory Structure

From `ls sm64ex-coop/`:

```
sm64ex-coop/
├── actors/              # Vanilla and ported actor model assets
├── assets/              # Processed asset blobs
├── autogen/             # Generated bindings and constants
├── bin/                 # Built/working binary artifacts
├── data/                # ★ DynOS C++ implementation (binary asset loaders, managers, compress/decompress, level overrides)
├── developer/           # Developer-only tooling
├── docs/                # User-facing docs (Lua reference, ModFS guide, etc.)
├── dynos/packs/         # Ship-with-game DynOS asset packs (e.g. "Coop Cafe Pipe")
├── include/             # Shared headers
├── lang/                # Localization
├── levels/              # Vanilla level scripts and level data
├── lib/                 # Third-party libs (Lua, zlib, etc.)
├── mods/                # ★ Example mods that ship with coopdx (arena, sm74, star-road, character-select-coop, ...)
├── palettes/            # Color palettes (for character costumes)
├── res/                 # Resources (icons, fonts)
├── sound/               # Audio sequences and samples
├── src/                 # ★ C source code
│   ├── pc/              # PC-specific code (entry point, controllers, mod loader, Lua bindings, file system)
│   │   ├── lua/         # Lua VM bindings (★ smlua_*.c, utils/smlua_*_utils.{c,h})
│   │   ├── mods/        # ★ Mod loading and activation (mod.c, mods.c, mod_fs.cpp, mod_cache.c)
│   │   ├── network/     # Multiplayer netcode
│   │   ├── djui/        # On-screen UI / pause menu
│   │   ├── fs/          # File system shims
│   │   └── ...
│   ├── audio/           # Audio engine (mostly inherited)
│   ├── engine/          # Math, surfaces, graph nodes (mostly inherited)
│   ├── game/            # SM64 game logic (mostly inherited)
│   └── menu/            # Main menu
├── textures/            # Texture assets
├── tools/               # Build tools
├── Makefile             # Primary build system
└── *.sha1               # ROM hashes for asset extraction
```

The two directories that matter most for the converter are `data/` (DynOS, the asset loader the converter outputs *for*) and `src/pc/` (the runtime that consumes those assets — Lua bindings, mod loader, file system).

### 1.2 `data/` — DynOS C++ Layer

DynOS is the binary-asset loading subsystem layered on top of the SM64 game engine. It is implemented in C++ and exposes a C API for the rest of the engine. Key files:

| File | Purpose |
|------|---------|
| `data/dynos.h` | Public C/C++ shared header (paths, version, `ModelPool` enum, error codes). See `data/dynos.h:33-47`. |
| `data/dynos.c.h` | C-callable API shim. Declares `dynos_add_level`, `dynos_add_actor_custom`, `dynos_add_behavior`, `dynos_add_collision`, `dynos_add_texture`, `dynos_get_level_script`, `dynos_warp_to_level`, `dynos_collision_get`, etc. See `data/dynos.c.h:1-116`. |
| `data/dynos.cpp.h` | C++ internals. `BinFile` class, the `DATA_TYPE_*` enum (see §2.1), `GfxData` struct, declarations of all `DynOS_*_Load` chunk readers. |
| `data/dynos_main.cpp` | Frame-tick entry points: `DynOS_SwapCmd`, `DynOS_UpdateCmd`, `DynOS_UpdateGfx`, `DynOS_Mod_Update`/`Shutdown`. See `data/dynos_main.cpp:13-54`. |
| `data/dynos_bin_compress.cpp` | zlib compression and decompression with the `DYNOS_BIN_COMPRESS_MAGIC` (§2.2). Handles both regular files and ModFS URIs. |
| `data/dynos_bin_lvl.cpp` | `.lvl` file parser; `DynOS_Lvl_LoadFromBinary` chunk dispatcher (§2.4). |
| `data/dynos_bin_behavior.cpp` | `.bhv` file parser; `DynOS_Bhv_LoadFromBinary` (§5.2). |
| `data/dynos_bin_col.cpp` | `.col` file parser; `DynOS_Col_LoadFromBinary` (§2.5). |
| `data/dynos_bin_read.cpp` | Pointer/string read helpers used by all chunk readers. |
| `data/dynos_bin_*.cpp` | One file per `DATA_TYPE_*` chunk: `lights`, `light_t`, `ambient_t`, `light0`, `tex`, `texlist`, `vtx`, `gfx`, `geo`, `animation`, `collision`, `macro_object`, `trajectory`, `movtex`, `movtexqc`, `rooms`, `behavior`, `pointer`, `gfxdyncmd`. |
| `data/dynos_mgr_lvl.cpp` | Manager: registers custom levels, overrides vanilla level scripts, exposes `DynOS_Lvl_GetScript(name)` (§2.7). |
| `data/dynos_mgr_bhv.cpp` | Manager: registers custom behaviors, exposes `DynOS_Bhv_HookAllCustomBehaviors()` which feeds the Lua hook system (§5.4). |
| `data/dynos_mgr_actor.cpp` / `dynos_mgr_col.cpp` / `dynos_mgr_tex.cpp` / `dynos_mgr_models.cpp` / `dynos_mgr_anim.cpp` / `dynos_mgr_movtexqc.cpp` / `dynos_mgr_pack.cpp` / `dynos_mgr_moddata.cpp` / `dynos_mgr_builtin.cpp` | Per-asset-type managers. |
| `data/dynos_warps.cpp` | Implements `dynos_warp_to_level`, `dynos_warp_to_warpnode`, `dynos_warp_to_castle`, `dynos_warp_exit_level`. See `data/dynos_warps.cpp:38-138`. |
| `data/dynos_level.cpp` | Vanilla level script parsing and override mechanism. |
| `data/dynos_misc.cpp` | Misc utilities (e.g., `DynOS_Add_Scroll_Target`). |

### 1.3 `src/pc/` — PC-Specific Code

`src/pc/` is the layer that does not exist upstream of `sm64-port` — it implements the PC-native runtime. Selected subdirectories:

| Path | Purpose |
|------|---------|
| `src/pc/pc_main.c` | Process entry point. |
| `src/pc/lua/` | Lua VM hosting and binding layer. |
| `src/pc/lua/smlua.c` | VM init, mod-script execution loop, hook dispatch. See §3.1, §4.3. |
| `src/pc/lua/smlua_hooks.{c,h}` | The 50+ `HOOK_*` event types and behavior hooking. See `src/pc/lua/smlua_hooks.h:16-78`. |
| `src/pc/lua/smlua_functions{,_autogen}.c` | Manually- and auto-generated function bindings. |
| `src/pc/lua/utils/smlua_level_utils.{c,h}` | `level_register()`, `warp_to_level()`, `CustomLevelInfo` struct. |
| `src/pc/lua/utils/smlua_model_utils.{c,h}` | `smlua_model_util_get_id()`, `ModelExtendedId` enum. |
| `src/pc/lua/utils/smlua_collision_utils.{c,h}` | `smlua_collision_util_get()`, ray-cast helpers. |
| `src/pc/lua/utils/smlua_obj_utils.{c,h}` | `spawn_sync_object`, `spawn_non_sync_object`, object iteration helpers. |
| `src/pc/mods/mod.{c,h}` | Per-mod loader: file scan by extension, field extraction from `main.lua` header comments, `mod_activate()`. |
| `src/pc/mods/mods.{c,h}` | Top-level mod registry: `gLocalMods`, `gActiveMods`, `mods_init`, `mods_refresh_local`, `mods_activate`. |
| `src/pc/mods/mod_fs.{cpp,h}` | ModFS — sandboxed per-mod file system stored as a `.modfs` ZIP. |
| `src/pc/network/` | Multiplayer netcode (sm64ex-coop's headline addition). |
| `src/pc/djui/` | On-screen UI and pause menu. |
| `src/pc/fs/` | File system abstractions (`f_open`, etc.). |

### 1.4 Build System Notes

From `Makefile:26-93`:

| Variable | Default | Notes |
|----------|---------|-------|
| `TARGET_N64` | `0` | **Always 0.** coopdx is not an N64 target. |
| `TARGET_RPI` | `0` | Raspberry Pi |
| `TARGET_RK3588` | `0` | RK3588 ARM SoC |
| `TARGET_ARCH` | `native` | Compile for the host arch by default. |
| `RENDER_API` | `GL` | OpenGL renderer; not RDP/F3DEX2 microcode. |
| `WINDOW_API` | `SDL2` | SDL2 windowing |
| `AUDIO_API` | `SDL2` | SDL2 audio |
| `WINDOWS_BUILD` | `0` | Windows build flag |

Final binary name from `Makefile:335`: `TARGET := sm64.$(VERSION)`. The build produces a native PC executable, not an N64 ROM. This is the central reason the MB64 → coopdx data flow cannot reuse any RDP-side artifacts.

---

## 2. DynOS — Dynamic Asset Loading System

DynOS is the load-time machinery that lets coopdx ingest custom geometry, collision, textures, behaviors, and level scripts from mods without recompiling the engine. Strategy B's converter emits files that DynOS consumes.

### 2.1 The DATA_TYPE Enum

Defined in `data/dynos.cpp.h:31-57`:

```c
enum {
    DATA_TYPE_NONE = 0,            //  0
    DATA_TYPE_LIGHT,               //  1
    DATA_TYPE_TEXTURE,             //  2
    DATA_TYPE_VERTEX,              //  3
    DATA_TYPE_DISPLAY_LIST,        //  4
    DATA_TYPE_GEO_LAYOUT,          //  5
    DATA_TYPE_ANIMATION_VALUE,     //  6
    DATA_TYPE_ANIMATION_INDEX,     //  7
    DATA_TYPE_ANIMATION,           //  8
    DATA_TYPE_ANIMATION_TABLE,     //  9
    DATA_TYPE_GFXDYNCMD,           // 10
    DATA_TYPE_COLLISION,           // 11
    DATA_TYPE_LEVEL_SCRIPT,        // 12
    DATA_TYPE_MACRO_OBJECT,        // 13
    DATA_TYPE_TRAJECTORY,          // 14
    DATA_TYPE_MOVTEX,              // 15
    DATA_TYPE_MOVTEXQC,            // 16
    DATA_TYPE_ROOMS,               // 17
    DATA_TYPE_LIGHT_T,             // 18
    DATA_TYPE_AMBIENT_T,           // 19
    DATA_TYPE_TEXTURE_LIST,        // 20
    DATA_TYPE_TEXTURE_RAW,         // 21
    DATA_TYPE_BEHAVIOR_SCRIPT,     // 22
    DATA_TYPE_UNUSED,              // 23
    DATA_TYPE_LIGHT_0,             // 24
};
```

The full byte-level layout of each chunk is documented in [`coopdx-lvl-format-spec.md`](coopdx-lvl-format-spec.md). This document focuses on the loader behavior.

### 2.2 Compression Header (`DYNOS_BIN_COMPRESS_MAGIC`)

Defined in `data/dynos_bin_compress.cpp:8`:

```cpp
static const u64 DYNOS_BIN_COMPRESS_MAGIC = 0x4E4942534F4E5944llu;
```

As a little-endian `u64`, the bytes on disk are:

```
44 59 4E 4F 53 42 49 4E   →   "DYNOSBIN"
```

> ⚠️ **Spec correction**: an earlier version of [`coopdx-lvl-format-spec.md`](coopdx-lvl-format-spec.md) decoded this as `"DYOSBIN\0"` with bytes `44 59 4F 4E 53 42 49 4E` ("DYONSBIN"). Both the byte sequence and the ASCII string in that spec are wrong; the correct decoding is `"DYNOSBIN"` (DynOS bin), as confirmed by `data/dynos_bin_compress.cpp:8` and the read sequence at `dynos_bin_compress.cpp:237-247`.

The compressed file structure (`data/dynos_bin_compress.cpp:131-152`):

```
+-------------------------------------+
| u64 DYNOS_BIN_COMPRESS_MAGIC        |  bytes 0..7
+-------------------------------------+
| u64 uncompressed_size               |  bytes 8..15
+-------------------------------------+
| zlib-compressed payload             |  bytes 16..end
+-------------------------------------+
```

Compression level: `Z_BEST_COMPRESSION` (`= 9`), `data/dynos_bin_compress.cpp:119`.

### 2.3 Compressed/Uncompressed Detection

`DynOS_Bin_Decompress(filename)` at `data/dynos_bin_compress.cpp:222-306` reads the first 8 bytes:
- If they match `DYNOS_BIN_COMPRESS_MAGIC`, it allocates the uncompressed buffer and zlib-decompresses (`uncompress()`).
- If they do not match, the file is treated as already-uncompressed and opened raw via `BinFile::OpenR()` (`dynos_bin_compress.cpp:247`).

A separate path `DynOS_Bin_Decompress_ModFs` (`dynos_bin_compress.cpp:161-220`) handles ModFS URIs (filenames beginning with `modfs:/`). It calls `mod_fs_read_file_from_uri()` to materialize the file bytes, then performs the same magic check.

This means: **the converter may emit either compressed or uncompressed `.lvl`/`.col`/`.bhv` files; both are accepted at runtime.** Stock-shipped files in `mods/arena/` and `dynos/packs/` are compressed.

### 2.4 Level Binary Loading (`.lvl`)

Entry point: `DynOS_Lvl_LoadFromBinary(filename, levelName)` at `data/dynos_bin_lvl.cpp:1091`:

```cpp
GfxData *DynOS_Lvl_LoadFromBinary(const SysPath &aFilename, const char *aLevelName) {
    GfxData *_GfxData = NULL;
    BinFile *_File = DynOS_Bin_Decompress(aFilename);
    if (_File) {
        _GfxData = New<GfxData>();
        for (bool _Done = false; !_Done;) {
            switch (_File->Read<u8>()) {
                case DATA_TYPE_LIGHT:           DynOS_Lights_Load     (_File, _GfxData); break;
                case DATA_TYPE_LIGHT_0:         DynOS_Light0_Load     (_File, _GfxData); break;
                case DATA_TYPE_LIGHT_T:         DynOS_LightT_Load     (_File, _GfxData); break;
                case DATA_TYPE_AMBIENT_T:       DynOS_AmbientT_Load   (_File, _GfxData); break;
                case DATA_TYPE_TEXTURE:         DynOS_Tex_Load        (_File, _GfxData); break;
                case DATA_TYPE_TEXTURE_LIST:    DynOS_TexList_Load    (_File, _GfxData); break;
                case DATA_TYPE_VERTEX:          DynOS_Vtx_Load        (_File, _GfxData); break;
                case DATA_TYPE_DISPLAY_LIST:    DynOS_Gfx_Load        (_File, _GfxData); break;
                case DATA_TYPE_GEO_LAYOUT:      DynOS_Geo_Load        (_File, _GfxData); break;
                case DATA_TYPE_ANIMATION:       DynOS_Anim_Load       (_File, _GfxData); break;
                case DATA_TYPE_ANIMATION_TABLE: DynOS_Anim_Table_Load (_File, _GfxData); break;
                case DATA_TYPE_GFXDYNCMD:       DynOS_GfxDynCmd_Load  (_File, _GfxData); break;
                case DATA_TYPE_COLLISION:       DynOS_Col_Load        (_File, _GfxData); break;
                case DATA_TYPE_LEVEL_SCRIPT:    DynOS_Lvl_Load        (_File, _GfxData); break;
                case DATA_TYPE_MACRO_OBJECT:    DynOS_MacroObject_Load(_File, _GfxData); break;
                case DATA_TYPE_TRAJECTORY:      DynOS_Trajectory_Load (_File, _GfxData); break;
                case DATA_TYPE_MOVTEX:          DynOS_Movtex_Load     (_File, _GfxData); break;
                case DATA_TYPE_MOVTEXQC:        DynOS_MovtexQC_Load   (_File, _GfxData); break;
                case DATA_TYPE_ROOMS:           DynOS_Rooms_Load      (_File, _GfxData); break;
                default:                        _Done = true;          break;
            }
        }
        BinFile::Close(_File);
    }
    return _GfxData;
}
```

Key observations for the converter:
- Chunks may appear in any order. The loop is a `switch` on a single-byte tag, terminating on any unrecognized value.
- A `.lvl` file may legitimately contain *every* chunk type listed above (geometry, collision, scripts, textures, etc.); a `.col` file in practice contains only `DATA_TYPE_COLLISION`; a `.bhv` file contains only `DATA_TYPE_BEHAVIOR_SCRIPT`.
- Note that `DATA_TYPE_BEHAVIOR_SCRIPT` is **not** handled in the level loader's switch. Behavior scripts must be in standalone `.bhv` files (§2.6).

### 2.5 Collision Binary Loading (`.col`)

Entry point: `DynOS_Col_LoadFromBinary(filename, collisionName)` at `data/dynos_bin_col.cpp:665`. Standalone `.col` files contain a single `DATA_TYPE_COLLISION` chunk. The collision-specific binary command sequence (`COL_INIT`, `COL_VERTEX_INIT`, `COL_VERTEX`, `COL_TRI_INIT`, `COL_TRI`, `COL_TRI_STOP`, `COL_SPECIAL_INIT`, `COL_WATER_BOX_INIT`, `COL_END`) is documented in [`coopdx-lvl-format-spec.md` §5.11](coopdx-lvl-format-spec.md).

Validation logic in `dynos_bin_col.cpp` (sections at top of file, lines 21-50) uses a state machine over `COL_SECTION_VTX → COL_SECTION_TRI → COL_SECTION_SPECIAL → COL_SECTION_WATER_BOX → COL_SECTION_END` and prints data errors on mismatched vertex/triangle counts. **The converter must emit exact counts** matching the `_INIT` declarations or the loader will reject the file.

### 2.6 Behavior Binary Loading (`.bhv`)

Entry point: `DynOS_Bhv_LoadFromBinary(filename, behaviorName)` at `data/dynos_bin_behavior.cpp:2603`:

```cpp
GfxData *DynOS_Bhv_LoadFromBinary(const SysPath &aFilename, const char *aBehaviorName) {
    // ...
    for (bool _Done = false; !_Done;) {
        switch (_File->Read<u8>()) {
            case DATA_TYPE_BEHAVIOR_SCRIPT: DynOS_Bhv_Load(_File, _GfxData); break;
            // ... + minor types ...
            default: _Done = true; break;
        }
    }
}
```

The `.bhv` chunk format includes a 3-byte version prefix (`majorVersion`, `minorVersion`, `patchVersion`) before `count`/`data`, currently `1.0.1` — see [`coopdx-lvl-format-spec.md` §5.18](coopdx-lvl-format-spec.md).

### 2.7 Level Script Lookup — `DynOS_Lvl_GetScript`

The bridge between a Lua mod's `level_register("name", ...)` call and the in-binary `DATA_TYPE_LEVEL_SCRIPT` chunk is `DynOS_Lvl_GetScript()` at `data/dynos_mgr_lvl.cpp:24-35`:

```cpp
LevelScript* DynOS_Lvl_GetScript(const char* aScriptEntryName) {
    auto& _CustomLevelScripts = DynOS_Lvl_GetArray();
    for (size_t i = 0; i < _CustomLevelScripts.size(); ++i) {
        auto& pair = _CustomLevelScripts[i];
        if (pair.first == aScriptEntryName) {
            auto& newScripts = pair.second->mLevelScripts;
            auto& newScriptNode = newScripts[newScripts.Count() - 1];
            return newScriptNode->mData;
        }
    }
    return NULL;
}
```

This is a **literal name match**. The chunk's `name` field (the length-prefixed string immediately after the `u8 type` tag) must exactly equal the `scriptEntryName` passed to `level_register()`. Mismatch → `level_register` returns 0 and the level fails to load.

### 2.8 Level Script Activation

`DynOS_Lvl_Activate(modIndex, filename, levelName)` at `data/dynos_mgr_lvl.cpp:53-96`:
1. Calls `DynOS_Level_Init()` to ensure vanilla scripts are parsed.
2. Skips if a custom level with the same name is already registered.
3. Calls `DynOS_Lvl_LoadFromBinary()` (§2.4).
4. Looks up `DynOS_Builtin_ScriptPtr_GetFromName(name)` — if the level name matches an existing vanilla script, the new script *overrides* the vanilla one via `DynOS_Level_Override()`. Otherwise the script is registered as a brand-new custom level.
5. Stores `(name, GfxData*)` in `sDynosCustomLevelScripts` so `DynOS_Lvl_GetScript()` can find it later.

This is invoked from the C-API entry point `dynos_add_level()` (declared at `data/dynos.c.h:63`), which is in turn called by `mod_activate_lvl()` (§4.2).

### 2.9 Other DynOS C-API Entry Points

For Strategy B, these are the public C functions the converter's runtime relies on:

| Function | Source | Purpose |
|----------|--------|---------|
| `dynos_add_level(modIndex, path, name)` | `dynos.c.h:63` | Register a `.lvl` file. |
| `dynos_add_actor_custom(modIndex, fileIdx, path, geoName)` | `dynos.c.h:40` | Register a `.bin` file as a custom actor/model. |
| `dynos_add_collision(path, name)` | `dynos.c.h:46` | Register a `.col` file as a named collision asset. |
| `dynos_add_texture(path, name)` | `dynos.c.h:50` | Register a `.tex`/`.png` as a named texture. |
| `dynos_add_behavior(modIndex, path, name)` | `dynos.c.h:76` | Register a `.bhv` file as a custom behavior. |
| `dynos_collision_get(name)` | `dynos.c.h:47` | Look up a registered collision by name. Used by `smlua_collision_util_get`. |
| `dynos_geolayout_get(name)` | `dynos.c.h:41` | Look up a registered geo layout by name. |
| `dynos_get_level_script(name)` | `dynos.c.h:20` | Wrapper around `DynOS_Lvl_GetScript` — used by `level_register`. |
| `dynos_warp_to_level(level, area, act)` | `dynos.c.h:22` | Warp to a registered level by ID. |
| `dynos_warp_to_warpnode(level, area, act, warpId)` | `dynos.c.h:21` | Warp to a specific node. |
| `dynos_behavior_hook_all_custom_behaviors()` | `dynos.c.h:79` | Feeds custom behaviors into the Lua hook system (§5.4). |

---

## 3. Lua API Surface

coopdx exposes a Lua scripting API to mods. Mods are pure-data + Lua; they do not link against coopdx's C code. The relevant headers are `src/pc/lua/utils/smlua_*_utils.h` and `src/pc/lua/smlua_hooks.h`.

### 3.1 Script Execution Lifecycle

`smlua_init()` at `src/pc/lua/smlua.c:310-388` is the orchestrator:

1. Create a fresh `lua_State`, open standard libs (`base`, `math`, `string`, `table`, `coroutine`, `utf8`; `debug`/`io`/`os`/`package` only in `DEVELOPMENT` builds — `smlua.c:316-329`).
2. Call `smlua_bind_hooks()`, `smlua_bind_cobject()`, `smlua_bind_functions()`, `smlua_bind_functions_autogen()`, `smlua_bind_sync_table()`, `smlua_init_require_system()` — register all C-side helpers as Lua globals (`smlua.c:330-335`).
3. For each enabled mod in `gActiveMods`, set `gLuaLoadingMod = gLuaActiveMod = mod` and execute every top-level `.lua`/`.luac` file (subdirectory scripts are skipped at this stage and only loaded via `require`) — `smlua.c:346-385`.
4. After all mods are loaded, fire `HOOK_ON_MODS_LOADED` once — `smlua.c:387`.

The two globals `gLuaLoadingMod` / `gLuaActiveMod` (`smlua.c:21-22`) are used by `level_register()` to know which mod owns the level being registered (§3.2).

### 3.2 Level Registration — `level_register()`

Declared at `src/pc/lua/utils/smlua_level_utils.h:31`:

```c
s16 level_register(
    const char* scriptEntryName,
    s16 courseNum,
    const char* fullName,
    const char* shortName,
    u32 acousticReach,
    u32 echoLevel1,
    u32 echoLevel2,
    u32 echoLevel3
);
```

Implementation at `src/pc/lua/utils/smlua_level_utils.c:87-168`:

1. Validate non-NULL params; abort if any of `scriptEntryName`/`fullName`/`shortName` is NULL.
2. If the name is already registered, return the existing `levelNum` (idempotent).
3. **Call `dynos_get_level_script(scriptEntryName)`** to look up the parsed `LevelScript*`. Returns 0 if not found.
4. Allocate a `CustomLevelInfo` linked-list node, fill in fields, assign a fresh `levelNum` starting from `CUSTOM_LEVEL_NUM_START = 50` (`smlua_level_utils.h:19`).
5. Tag the node with `info->modIndex = gLuaLoadingMod->index` (or `gLuaActiveMod->index`). If neither is set, free the node and return 0.
6. Append to the singly-linked list `sCustomLevelHead`.

So a successful `level_register` call requires **both** the `.lvl` file's chunk `name` to match `scriptEntryName` exactly **and** the call to be made during a Lua mod's load phase (so `gLuaLoadingMod` is non-NULL).

The matching `CustomLevelInfo` lookup helpers — `smlua_level_util_get_info(levelNum)`, `..._from_short_name(shortName)`, `..._from_course_num(courseNum)` — are in `smlua_level_utils.c:43-85`.

### 3.3 Model Loading — `smlua_model_util_get_id()`

Declared at `src/pc/lua/utils/smlua_model_utils.h:406`:

```c
enum ModelExtendedId smlua_model_util_get_id(const char* name);
```

Accepts either a registered geo layout name (matched against the `DATA_TYPE_GEO_LAYOUT` chunk's `name`) **or** a ModFS URI (`modfs:/<modPath>/<filename.bin>`).

The `ModelExtendedId` enum (`smlua_model_utils.h:6-396`) enumerates ~400 vanilla and custom model slots. Custom models loaded at runtime get fresh slot IDs allocated by `smlua_model_util_load`. Lookup helpers:

- `smlua_model_util_initialize()` — boot-time init (called from `smlua_init` at `smlua.c:341`).
- `smlua_model_util_load(extId)` — ensures a model is loaded and returns its raw `u16` model ID.
- `smlua_model_util_ext_id_to_id(extId)` / `..._id_to_ext_id(id)` — bidirectional ID conversion.
- `smlua_model_util_register_model_id(id, asset)` — register a raw asset under a slot.

### 3.4 Collision Loading — `smlua_collision_util_get()`

Declared at `src/pc/lua/utils/smlua_collision_utils.h:128`:

```c
Collision* smlua_collision_util_get(const char* name);
```

Implementation: `src/pc/lua/utils/smlua_collision_utils.c:186-188`:

```c
Collision* smlua_collision_util_get(const char* name) {
    return dynos_collision_get(name);
}
```

A direct passthrough to DynOS's collision registry. The `name` is whatever was passed to `dynos_add_collision()` — for filesystem `.col` files that's the basename without extension (see §4.2); for ModFS URIs, the loader accepts the URI directly.

There is also `smlua_collision_util_get_current_terrain_collision()` (returns `gCurrentArea->terrainData`) and `smlua_collision_util_get_level_collision(level, area)` (looks up by registered level/area).

The header also exposes a fixed registry of vanilla object collision data via `gGlobalObjectCollisionData` (`smlua_collision_utils.h:11-113`) — ~100 named pointers like `bbh_seg7_collision_coffin`, `breakable_box_seg8_collision_08012D70`, etc., wired up to extern collision symbols at `smlua_collision_utils.c:58-160`. A Lua mod can read these without loading anything custom.

### 3.5 Object Spawning — `smlua_obj_utils.h`

Defined at `src/pc/lua/utils/smlua_obj_utils.h`. Two principal spawn entry points:

```c
struct Object* spawn_sync_object(
    enum BehaviorId behaviorId,
    enum ModelExtendedId modelId,
    f32 x, f32 y, f32 z,
    LuaFunction objSetupFunction
);                                                                          // line 12

struct Object* spawn_non_sync_object(
    enum BehaviorId behaviorId,
    enum ModelExtendedId modelId,
    f32 x, f32 y, f32 z,
    LuaFunction objSetupFunction
);                                                                          // line 17
```

`sync` variants are network-replicated; `non_sync` are local-only (effects, particles, decorative objects). Both spawn the object as a child of the local Mario with his rotation. The `objSetupFunction` is a Lua callback that receives the new object for further field assignment.

Other key utilities (selected, `smlua_obj_utils.h:19-156`):

| Function | Purpose |
|----------|---------|
| `obj_has_behavior_id(o, id)` | Test object's behavior. |
| `obj_get_first_with_behavior_id(id)` / `obj_get_next_with_same_behavior_id(o)` | Iterate by behavior. |
| `obj_get_nearest_object_with_behavior_id(o, id)` | Spatial nearest. |
| `obj_count_objects_with_behavior_id(id)` | Counter. |
| `obj_set_field_u32 / s32 / f32 / s16` and `obj_get_field_*` | Indexed field accessors (paired with `object_fields.h`). |
| `get_trajectory(name)` | Look up a registered trajectory. |
| `obj_set_vel(o, vx, vy, vz)` / `obj_move_xyz(o, dx, dy, dz)` | Locomotion. |

### 3.6 Hook System — `smlua_hooks.h`

The full event list at `src/pc/lua/smlua_hooks.h:16-78`:

```c
enum LuaHookedEventType {
    HOOK_UPDATE,
    HOOK_MARIO_UPDATE,
    HOOK_BEFORE_MARIO_UPDATE,
    HOOK_ON_SET_MARIO_ACTION,
    HOOK_BEFORE_PHYS_STEP,
    HOOK_ALLOW_PVP_ATTACK,
    HOOK_ON_PVP_ATTACK,
    HOOK_ON_PLAYER_CONNECTED,
    HOOK_ON_PLAYER_DISCONNECTED,
    HOOK_ON_HUD_RENDER,
    HOOK_ALLOW_INTERACT,
    HOOK_ON_INTERACT,
    HOOK_ON_LEVEL_INIT,
    HOOK_ON_WARP,
    HOOK_ON_SYNC_VALID,
    HOOK_ON_OBJECT_UNLOAD,
    HOOK_ON_SYNC_OBJECT_UNLOAD,
    HOOK_ON_PAUSE_EXIT,
    HOOK_GET_STAR_COLLECTION_DIALOG,
    HOOK_ON_SET_CAMERA_MODE,
    HOOK_ON_OBJECT_RENDER,
    HOOK_ON_DEATH,
    HOOK_ON_PACKET_RECEIVE,
    HOOK_USE_ACT_SELECT,
    HOOK_ON_CHANGE_CAMERA_ANGLE,
    HOOK_ON_SCREEN_TRANSITION,
    HOOK_ALLOW_HAZARD_SURFACE,
    HOOK_ON_CHAT_MESSAGE,
    HOOK_OBJECT_SET_MODEL,
    HOOK_CHARACTER_SOUND,
    HOOK_BEFORE_SET_MARIO_ACTION,
    HOOK_JOINED_GAME,
    HOOK_ON_OBJECT_ANIM_UPDATE,
    HOOK_ON_DIALOG,
    HOOK_ON_EXIT,
    HOOK_DIALOG_SOUND,
    HOOK_ON_HUD_RENDER_BEHIND,
    HOOK_ON_COLLIDE_LEVEL_BOUNDS,
    HOOK_MIRROR_MARIO_RENDER,
    HOOK_MARIO_OVERRIDE_PHYS_STEP_DEFACTO_SPEED,
    HOOK_ON_OBJECT_LOAD,
    HOOK_ON_PLAY_SOUND,
    HOOK_ON_SEQ_LOAD,
    HOOK_ON_ATTACK_OBJECT,
    HOOK_ON_LANGUAGE_CHANGED,
    HOOK_ON_MODS_LOADED,
    HOOK_ON_NAMETAGS_RENDER,
    HOOK_ON_DJUI_THEME_CHANGED,
    HOOK_ON_GEO_PROCESS,
    HOOK_BEFORE_GEO_PROCESS,
    HOOK_ON_GEO_PROCESS_CHILDREN,
    HOOK_MARIO_OVERRIDE_GEOMETRY_INPUTS,
    HOOK_ON_INTERACTIONS,
    HOOK_ALLOW_FORCE_WATER_ACTION,
    HOOK_BEFORE_WARP,
    HOOK_ON_INSTANT_WARP,
    HOOK_MARIO_OVERRIDE_FLOOR_CLASS,
    HOOK_ON_ADD_SURFACE,
    HOOK_ON_CLEAR_AREAS,
    HOOK_ON_PACKET_BYTESTRING_RECEIVE,
    HOOK_MAX,
};
```

There is also a separate `LuaActionHookType` enum (`smlua_hooks.h:86-90`) for per-action hooks (`ACTION_HOOK_EVERY_FRAME`, `ACTION_HOOK_GRAVITY`).

The behavior hook entry points (`smlua_hooks.h:139-145`) are how custom behaviors get into the hook system:

```c
int smlua_hook_custom_bhv(BehaviorScript *bhvScript, const char *bhvName);
enum BehaviorId smlua_get_original_behavior_id(const BehaviorScript* behavior);
const BehaviorScript* smlua_override_behavior(const BehaviorScript* behavior);
const BehaviorScript* smlua_get_hooked_behavior_from_id(enum BehaviorId id, bool returnOriginal);
bool smlua_is_behavior_hooked(const BehaviorScript *behavior);
const char* smlua_get_name_from_hooked_behavior_id(enum BehaviorId id);
bool smlua_call_behavior_hook(const BehaviorScript** behavior, struct Object* object, bool before);
```

`smlua_hook_custom_bhv` is the function `dynos_behavior_hook_all_custom_behaviors()` calls to wire custom behavior scripts to the Lua VM (§5.4).

### 3.7 ModFS — Sandboxed Per-Mod File System

Defined in `src/pc/mods/mod_fs.h` and documented at `sm64ex-coop/docs/lua/guides/modfs.md`. Constants from `mod_fs.h:7-13`:

```c
#define MOD_FS_MAX_SIZE     0x2000000  // 32 MB cap per modfs
#define MOD_FS_MAX_FILES    0x200      // 512 files cap
#define MOD_FS_MAX_PATH     0x100      // 256 chars max filepath
#define MOD_FS_URI_PREFIX   "modfs:/"
#define MOD_FS_URI_FORMAT   "modfs:/%s/%s"  // modPath, filepath
```

On disk a ModFS is a `.modfs` ZIP file (`docs/lua/guides/modfs.md:17`) at `sav/<modPath>.modfs` under the platform save path:

| OS | Path |
|----|------|
| Windows | `%appdata%/sm64coopdx` |
| Linux | `~/.local/share/sm64coopdx` |
| macOS | `~/Library/Application Support/sm64coopdx` |

Allowed file extensions inside a ModFS (`docs/lua/guides/modfs.md:31-37`):

| Category | Extensions |
|----------|-----------|
| Text | `.txt`, `.json`, `.ini`, `.sav` |
| Actors | `.bin`, `.col` |
| Behaviors | `.bhv` |
| Textures | `.tex`, `.png` |
| Levels | `.lvl` |
| Audio | `.m64`, `.aiff`, `.mp3`, `.ogg` |

(`properties.json` is reserved for ModFS internal properties.)

The Lua-callable API is methods on `ModFs` and `ModFsFile` objects (`mod_fs.h:79-97` for the structs; `docs/lua/guides/modfs.md:147-191` for usage examples). The most relevant for the converter is the URI integration:

```lua
-- (from docs/lua/guides/modfs.md:160-178)
local custom_geo_uri = string.format(MOD_FS_URI_FORMAT, modFs.modPath, "custom_geo.bin")
local E_MODEL_CUSTOM = smlua_model_util_get_id(custom_geo_uri)

local custom_col_uri = string.format(MOD_FS_URI_FORMAT, modFs.modPath, "custom_col.col")
local COL_CUSTOM = smlua_collision_util_get(custom_col_uri)
```

This is the runtime-loadable path: a Lua mod can construct a ModFS URI to a binary that wasn't in its `mods/<name>/` folder at startup, and `smlua_model_util_get_id` / `smlua_collision_util_get` will resolve it through `mod_fs_read_file_from_uri` (`mod_fs.h:281`) and the DynOS bin loader.

For Strategy B, this means the converter has two delivery channels:

- **Static**: emit files into `mods/<mb64-level>/levels/*.lvl`, `actors/*.col`, `actors/*.bin`. Loaded automatically by the standard mod-activation path (§4.2).
- **Dynamic**: ship an MB64 reader Lua mod that writes converted assets into its ModFS at runtime, then loads them via URIs.

---

## 4. Mod Activation Flow

This is the path from "user enables a mod" to "Lua mod scripts run with their custom assets registered."

### 4.1 Mod Discovery — `mods_init` and `mods_refresh_local`

Entry point: `mods_init()` at `src/pc/mods/mods.c:319-324`:

```c
void mods_init(void) {
    mod_cache_load();
    mods_refresh_local();
}
```

`mods_refresh_local()` at `mods.c:270-305` walks both:
- The user mods directory: `fs_get_write_path(MOD_DIRECTORY)` — typically `~/.local/share/sm64coopdx/mods/` on Linux (`mods.c:277`).
- The default mods directory: `<sys_resource_path>/mods` — the in-tree `mods/` next to the binary (`mods.c:290-292`).

For each directory, it calls `mods_load(mods, basePath, isUserModPath)` (`mods.c:213-268`), which:
1. Calls `dynos_generate_packs(modsBasePath)` — generates DynOS packs from the path (line 217).
2. Iterates child entries via `opendir()` / `readdir()` (line 237).
3. Calls `mod_load(mods, modsBasePath, dir->d_name)` for each child (`mods.c:259`).

`mod_load()` at `src/pc/mods/mod.c:553-657`:
1. Determines whether the entry is a `.lua` file or a directory containing `main.lua` (`mod.c:565-579`). Anything else is rejected as invalid.
2. Skips duplicates (`mod.c:582-587`).
3. Allocates a `struct Mod` (defined at `mod.h:27-47`), records `basePath`/`relativePath`.
4. Calls `mod_load_files()` to enumerate the mod's files by extension.
5. Calls `mod_set_loading_order()` — alphabetical by relative path (`mod.c:403-421`).
6. Calls `mod_extract_fields()` to pull `-- name:`, `-- incompatible:`, `-- category:`, `-- description:`, `-- pausable:`, `-- ignore-script-warnings:` from the comment header of `main.lua` (`mod.c:423-502`). Arena's header at `mods/arena/main.lua:1-4`:
   ```lua
   -- name: Arena
   -- description: An arena-shooter inspired game mode...
   -- incompatible: gamemode arena
   -- pausable: false
   ```

### 4.2 File Scanning by Extension — `mod_load_files`

From `src/pc/mods/mod.c:358-401`:

```c
static bool mod_load_files(struct Mod* mod, char* fullPath) {
    if (!mod->isDirectory) {
        return (mod_allocate_file(mod, mod->relativePath) != NULL);
    }

    // Lua files: top-level recursive scan
    { const char* fileTypes[] = { ".lua", ".luac", NULL };
      if (!mod_load_files_dir(mod, fullPath, "", fileTypes, true)) return false; }

    // actors/  →  .bin (custom geo) and .col (collision)
    { const char* fileTypes[] = { ".bin", ".col", NULL };
      if (!mod_load_files_dir(mod, fullPath, "actors", fileTypes, false)) return false; }

    // data/    →  .bhv (behavior scripts)
    { const char* fileTypes[] = { ".bhv", NULL };
      if (!mod_load_files_dir(mod, fullPath, "data", fileTypes, false)) return false; }

    // textures/ →  .tex
    { const char* fileTypes[] = { ".tex", NULL };
      if (!mod_load_files_dir(mod, fullPath, "textures", fileTypes, false)) return false; }

    // levels/  →  .lvl
    { const char* fileTypes[] = { ".lvl", NULL };
      if (!mod_load_files_dir(mod, fullPath, "levels", fileTypes, false)) return false; }

    // sound/   →  .m64 / .mp3 / .aiff / .ogg
    { const char* fileTypes[] = { ".m64", ".mp3", ".aiff", ".ogg", NULL };
      if (!mod_load_files_dir(mod, fullPath, "sound", fileTypes, false)) return false; }

    return true;
}
```

So the **canonical mod folder layout** that the converter should output to is:

```
mods/<mod_name>/
├── main.lua                          # required, must exist for the dir to be a valid mod
├── actors/
│   ├── <name>_geo.bin                # custom geo (DynOS .bin)
│   └── <name>_collision.col          # custom collision
├── data/
│   └── <name>.bhv                    # custom behavior scripts
├── textures/
│   └── <name>.tex                    # custom textures (raw .tex format)
├── levels/
│   └── <name>_entry.lvl              # custom level scripts + level assets
├── sound/
│   └── *.m64 / *.mp3 / *.aiff / *.ogg
└── *.lua                             # additional Lua scripts (subdirectories also scanned recursively)
```

Note: Lua subdirectories *are* scanned recursively (`mod.c:367`, last argument `true`), but the engine **does not auto-execute** scripts in subdirectories — those are only loaded via `require()` (see `smlua.c:362-364`):

```c
// skip loading scripts in subdirectories
if (strchr(file->relativePath, '/') != NULL || strchr(file->relativePath, '\\') != NULL) {
    continue;
}
```

### 4.3 Activation — `mod_activate` and `mods_activate`

Activation happens in two layers:

**Top-level**: `mods_activate(mods)` at `src/pc/mods/mods.c:148-179`. Copies enabled entries from `gLocalMods`/`gRemoteMods` into `gActiveMods`, then calls `mod_activate(mod)` on each.

**Per-mod**: `mod_activate(mod)` at `src/pc/mods/mod.c:152-180`:

```c
void mod_activate(struct Mod* mod) {
    for (int i = 0; i < mod->fileCount; i++) {
        struct ModFile* file = &mod->files[i];
        file->modifiedTimestamp = fs_sys_get_modified_time(file->cachedPath);
        mod_cache_add(mod, file, false);
        if (gNetworkType == NT_SERVER) { mod_cache_update(mod, file); }

        if (path_ends_with(file->relativePath, ".bin")) { mod_activate_bin(mod, file); }
        if (path_ends_with(file->relativePath, ".col")) { mod_activate_col(file);     }
        if (path_ends_with(file->relativePath, ".lvl")) { mod_activate_lvl(mod, file); }
        if (path_ends_with(file->relativePath, ".bhv")) { mod_activate_bhv(mod, file); }
        if (path_ends_with(file->relativePath, ".tex")) { mod_activate_tex(file);     }
    }
}
```

Each `mod_activate_<ext>` strips the extension from the basename to get an asset name, then calls the matching `dynos_add_*` C-API entry:

| Helper | Source | Effect |
|--------|--------|--------|
| `mod_activate_bin` | `mod.c:33-58` | `dynos_add_actor_custom(modIndex, fileIndex, cachedPath, geoName)` |
| `mod_activate_col` | `mod.c:60-81` | `dynos_add_collision(cachedPath, colName)` |
| `mod_activate_lvl` | `mod.c:106-127` | `dynos_add_level(modIndex, cachedPath, lvlName)` |
| `mod_activate_bhv` | `mod.c:129-150` | `dynos_add_behavior(modIndex, cachedPath, bhvName)` |
| `mod_activate_tex` | `mod.c:83-104` | `dynos_add_texture(cachedPath, texName)` |

**Critical**: the asset name passed to `dynos_add_*` is the basename minus extension. So `levels/level_arena_origin_entry.lvl` is registered with name `level_arena_origin_entry`, and `level_register("level_arena_origin_entry", ...)` from Lua matches that name.

### 4.4 Lua Script Execution

After all DynOS assets are registered, `smlua_init()` (`smlua.c:310`) executes top-level Lua scripts in mod order. Critically, all `dynos_add_*` calls happen *before* any Lua script runs, so `level_register()` always finds its target script registered (`smlua.c:344`: `LOG_INFO("Loading scripts:")` is after activation; `smlua.c:387`: `HOOK_ON_MODS_LOADED` fires last).

---

## 5. Object / Behavior Registration

### 5.1 Behavior Storage — `dynos_add_behavior`

From `src/pc/mods/mod.c:129-150`, a `.bhv` file in `data/` is activated by `mod_activate_bhv`, which strips the extension and calls:

```c
dynos_add_behavior(mod->index, file->cachedPath, bhvName);
```

C-API declaration (`data/dynos.c.h:76`): `void dynos_add_behavior(s32 modIndex, const char *filePath, const char *behaviorName);`

C++ implementation: `DynOS_Bhv_Activate` at `data/dynos_mgr_bhv.cpp:14-34`:

```cpp
void DynOS_Bhv_Activate(s32 modIndex, const SysPath &aFilename, const char *aBehaviorName) {
    auto &_CustomBehaviorScripts = DynOS_Bhv_GetArray();

    // check for duplicates
    for (auto &behavior : _CustomBehaviorScripts) {
        if (behavior.first == aBehaviorName) { return; }
    }

    std::string behaviorName = aBehaviorName;
    GfxData *_Node = DynOS_Bhv_LoadFromBinary(aFilename, behaviorName.c_str());
    if (!_Node) { return; }

    _Node->mModIndex = modIndex;
    _CustomBehaviorScripts.emplace_back(behaviorName, _Node);
}
```

The vector `sDynosCustomBehaviorScripts` (private, accessed via `DynOS_Bhv_GetArray`) holds all registered custom behaviors as `(name, GfxData*)` pairs.

### 5.2 `.bhv` Binary Format

Loaded by `DynOS_Bhv_LoadFromBinary` at `data/dynos_bin_behavior.cpp:2603` (chunk dispatch is similar to the level loader; the relevant case is `DATA_TYPE_BEHAVIOR_SCRIPT` at line 2612). The on-disk layout per chunk includes a 3-byte version prefix (currently 1.0.1) before the script body — see [`coopdx-lvl-format-spec.md` §5.18](coopdx-lvl-format-spec.md).

### 5.3 Behavior Script Hooking — `smlua_hook_custom_bhv`

For a custom behavior to be selectable as the `behaviorId` argument of `spawn_sync_object()` etc., it must be registered with the Lua hook system. The wiring function is at `src/pc/lua/smlua_hooks.h:139`:

```c
int smlua_hook_custom_bhv(BehaviorScript *bhvScript, const char *bhvName);
```

This is what gets called for each registered DynOS behavior — see §5.4.

### 5.4 Bulk Hook — `dynos_behavior_hook_all_custom_behaviors`

C entry point at `data/dynos.c.h:79`. Implementation at `data/dynos_mgr_bhv.cpp:90-106`:

```cpp
void DynOS_Bhv_HookAllCustomBehaviors() {
    auto &_CustomBehaviorScripts = DynOS_Bhv_GetArray();

    for (auto &behavior : _CustomBehaviorScripts) {
        auto &scriptName = behavior.first;
        auto &aGfxData = behavior.second;
        if (aGfxData->mBehaviorScripts.Count() == 0) { continue; }
        auto *node = aGfxData->mBehaviorScripts[aGfxData->mBehaviorScripts.Count() - 1];
        if (node == nullptr) { continue; }
        auto &script = node->mData;

        if (smlua_hook_custom_bhv(script, scriptName.c_str()) == 0) {
            PrintDataError("  ERROR: Failed to add custom behavior '%s'!", scriptName.c_str());
        }
    }
}
```

This iterates every registered custom behavior and hooks it into the Lua VM, mapping each `BehaviorScript*` to a name lookup. After this, Lua can call the behavior by its registered name (or, equivalently, the name passed to `dynos_add_behavior`).

### 5.5 Active Mod Index Tracking

For network sync, each behavior knows which mod owns it. `DynOS_Bhv_GetActiveModIndex` at `dynos_mgr_bhv.cpp:58-72` walks the behavior list and returns `(modIndex, modFileIndex)` for a given `BehaviorScript*`. Used by the netcode to identify the source mod when replicating object spawns.

---

## 6. Divergence from Stock SM64 / sm64ex / sm64-port

The fork chain (from `coopdx_modding_surface.md`):

```
n64decomp/sm64
  └─ sm64-port              (N64 → PC port, Razor-style)
       └─ sm64ex            (UI enhancements; introduces some PC-side code)
            └─ sm64ex-coop  (multiplayer/netcode)
                 └─ sm64coopdx (DynOS, Lua mods, additional polish)
```

Key divergences relevant to the MB64 converter:

### 6.1 PC Renderer (vs N64 RDP)

- **Renderer**: OpenGL via `RENDER_API = GL` (`Makefile:83`). Display is composited by SDL2 (`WINDOW_API = SDL2`, `Makefile:85`). Audio is SDL2 (`Makefile:87`).
- **No F3DEX2 microcode**: coopdx does not emit RDP display lists for hardware execution. Its draw path translates internal `Gfx*` lists into GL calls via the gfx shim under `src/pc/gfx/`.
- **Vertex format**: while the on-disk `Vtx` format documented at [`coopdx-lvl-format-spec.md` §5.8](coopdx-lvl-format-spec.md) preserves the SM64 `s16 ob[3] / s16 tc[2] / s8 n[3] / u8 a` layout for compatibility, there is also an `f32` mode for vertex positions exceeding the s16 range (±32767). MB64 levels in the largest grid size span ±8064 world units, comfortably within s16 range — no f32 mode required.
- **Implication for converter**: emit standard `Vtx` records and lean on coopdx's existing GL shim. Do **not** attempt to emit raw RDP display list bytes that target the N64 RSP — that path is gone.

### 6.2 DynOS C++ Layer

- A wholesale addition by the coopdx fork. Stock sm64ex / sm64-port did not have a binary asset loader — those forks compiled all assets directly into the executable.
- DynOS adds `BinFile` (`data/dynos.cpp.h:80+`), the chunk-based binary format (§2.1), per-mod asset registration, runtime override of vanilla level scripts, and the Lua-facing wrappers.

### 6.3 Lua Mod System

- Also a coopdx-only feature. The full `src/pc/lua/` tree (~25 files) does not exist in sm64ex.
- `level_register` (`smlua_level_utils.h:31`) is unique to coopdx. There is no equivalent in sm64ex / sm64-port for runtime-defined custom levels — those forks only support hardcoded vanilla `LEVEL_*` IDs.
- The hook system (`smlua_hooks.h:16-78`) is coopdx-specific, with ~60 distinct event types.

### 6.4 Multiplayer Netcode

- Implemented under `src/pc/network/`. Drives the `sync` vs `non_sync` distinction in object spawning (§3.5). Affects:
  - `gNetworkType == NT_SERVER` check in `mod_activate` (`mod.c:160`) — server forces md5 update.
  - `gRemoteMods` / `gRemoteModsBasePath` — mods downloaded from a server (`mods.c:19, 22`).
- For Strategy B's MVP (single-player walkable level), netcode can be left untouched. For future multiplayer support of MB64 levels, the converter's spawned objects must use `spawn_sync_object` paths.

### 6.5 Custom Levels via `level_register`

- The `level_register` → `dynos_get_level_script` → `DynOS_Lvl_GetScript` chain (§§3.2, 2.7) lets mods define entirely new levels at runtime. Stock vanilla SM64 level IDs are 1-37; coopdx custom levels are assigned IDs starting at `CUSTOM_LEVEL_NUM_START = 50` (`smlua_level_utils.h:19`).
- The override mechanism in `DynOS_Lvl_Activate` (`dynos_mgr_lvl.cpp:88-95`) further allows mods to *replace* vanilla levels by registering a script with the same name as a vanilla level entry script. **Strategy B should register MB64 levels under fresh names** (e.g. `level_mb64_<filename>_entry`) to avoid clobbering vanilla content.

### 6.6 Other Coopdx-Only Features Visible to the Converter

- **DynOS packs** (`dynos/packs/`): bundled asset packs distributed with the engine (e.g. `Coop Cafe Pipe` ships `warp_pipe_geo.bin`, `burn_smoke_geo.bin`, four `.tex` files). Not strictly needed for MB64 levels but a useful template for asset packaging.
- **Mod cache** (`src/pc/mods/mod_cache.{c,h}`): MD5-based caching of mod files for fast multiplayer sync.
- **Live reload** (`src/pc/lua/smlua_live_reload.c`): development-time Lua hot-reload (only when `network_allow_mod_dev_mode()` returns true — `smlua.c:394`).
- **Mod menu / mod options** (`smlua_hooks.h:102-128`): mods can register UI elements (buttons, sliders, checkboxes, inputboxes) into the pause menu.

---

## 7. The Arena Mod as a Working Reference

`mods/arena/` is the most representative shipped mod for understanding multi-level custom mods. It contains 8 custom levels, 7 game modes, custom skybox, custom HUD, and custom physics — but for the MB64 converter, the relevant patterns are how it registers and references levels.

### 7.1 Folder Layout

From `ls mods/arena/`:

```
mods/arena/
├── main.lua                       # entry point with -- name:/-- description:/...
├── aa-arena-constants.lua         # alphabetically-first script (loaded second after main)
├── arena-flag.lua, arena-hud.lua, arena-item.lua, ...   # gameplay scripts
├── actors/
│   ├── arena_ball_geo.bin
│   ├── arena_flag_blue_geo.bin / red / white
│   ├── cannon_box_geo.bin
│   ├── fire_flower.bin
│   ├── hammer_geo.bin
│   ├── koth_geo.bin / koth_active_geo.bin
│   └── skybox_blimpcity_geo.bin
├── levels/
│   ├── level_arena_citadel_entry.lvl
│   ├── level_arena_city_entry.lvl
│   ├── level_arena_forts_entry.lvl
│   ├── level_arena_origin_entry.lvl
│   ├── level_arena_pillars_entry.lvl
│   ├── level_arena_rainbow_entry.lvl
│   ├── level_arena_sky_beach_entry.lvl
│   └── level_arena_spire_entry.lvl
├── sound/
└── textures/
```

Note: arena ships **no `.col` files** and **no `.bhv` files**. All collision data is embedded inside the `.lvl` chunks (`DATA_TYPE_COLLISION` chunks in the same file as the level script — see §2.4). All gameplay logic is in Lua.

### 7.2 Level Registration

From `mods/arena/main.lua:27-34`:

```lua
LEVEL_ARENA_ORIGIN    = level_register('level_arena_origin_entry',    COURSE_NONE, 'Origin',    'origin',    28000, 0x08, 0x08, 0x08)
LEVEL_ARENA_SKY_BEACH = level_register('level_arena_sky_beach_entry', COURSE_NONE, 'Sky Beach', 'beach',     28000, 0x08, 0x08, 0x08)
LEVEL_ARENA_PILLARS   = level_register('level_arena_pillars_entry',   COURSE_NONE, 'Pillars',   'pillars',   28000, 0x08, 0x08, 0x08)
LEVEL_ARENA_FORTS     = level_register('level_arena_forts_entry',     COURSE_NONE, 'Forts',     'forts',     28000, 0x08, 0x08, 0x08)
LEVEL_ARENA_CITADEL   = level_register('level_arena_citadel_entry',   COURSE_NONE, 'Citadel',   'citadel',   28000, 0x08, 0x08, 0x08)
LEVEL_ARENA_SPIRE     = level_register('level_arena_spire_entry',     COURSE_NONE, 'Spire',     'spire',     28000, 0x08, 0x08, 0x08)
LEVEL_ARENA_RAINBOW   = level_register('level_arena_rainbow_entry',   COURSE_NONE, 'Rainbow',   'rainbow',   28000, 0x28, 0x28, 0x28)
LEVEL_ARENA_CITY      = level_register('level_arena_city_entry',      COURSE_NONE, 'City',      'city',      28000, 0x28, 0x28, 0x28)
```

This is the canonical pattern. Each call:
- Matches a `levels/level_arena_*_entry.lvl` file (filename minus `.lvl` == script entry name).
- Returns a fresh level number ≥ 50, stored in a global Lua constant for use in warp calls.
- Uses `COURSE_NONE` so the level doesn't appear in the in-game course menu (it's selected by gamemode logic).

### 7.3 What This Means for the MB64 Converter

The arena mod is a near-perfect minimal template for a converted-MB64 level mod:

```
mods/mb64-<filename>/
├── main.lua                       # one or many level_register calls
├── actors/                        # any custom geometry, custom collision (if not embedded in .lvl)
└── levels/
    └── level_mb64_<filename>_entry.lvl   # the converter's principal output
```

The minimal `main.lua` for one converted level:

```lua
-- name: MB64 - <filename>
-- description: Converted from <filename>.mb64

local LEVEL_MB64_FILENAME = level_register(
    'level_mb64_<filename>_entry',  -- must match the .lvl chunk name exactly
    COURSE_NONE,                    -- not a course; not in the menu
    '<Display name>',
    '<short>',
    28000,                          -- acoustic reach (arena's default)
    0x08, 0x08, 0x08                -- echo levels
)

-- Optional: warp on chat command
function on_chat_command(msg)
    if msg == "/mb64" then
        warp_to_level(LEVEL_MB64_FILENAME, 1, 0)
        return true
    end
end
hook_chat_command('mb64', '', on_chat_command)
```

Once the `.lvl` file is correctly emitted by the converter (matching the binary format spec), this layout is immediately playable.

---

## 8. Open Questions / TODO

These items were not fully resolved by the source reading and need follow-up before the converter MVP is built.

- [ ] **Embedded collision in `.lvl` vs standalone `.col`** — the arena mod ships only `.lvl` files (no `.col`), which means its level scripts reference embedded `DATA_TYPE_COLLISION` chunks via `POINTER_CODE` to in-file chunk names. Whether the converter should follow this pattern (single self-contained `.lvl`) or split collision into separate `.col` files (with the level script using `LOAD_COLLISION_DATA` referencing the standalone `.col`) is an open design question. Embedded is simpler; standalone is more reusable across levels.
- [ ] **Geo layout vs level script for area model** — the level script needs to call `LOAD_MODEL_FROM_GEO(modelId, geoLayoutPtr)` referencing a `DATA_TYPE_GEO_LAYOUT` chunk, and within the area block use `SET_AREA_MODEL` (opcode `0x3A`, see [`coopdx-lvl-format-spec.md` §6.2](coopdx-lvl-format-spec.md)). The exact wiring for an MB64-style "one big terrain model per level" is documented in the .lvl spec but has not been validated end-to-end with the arena mod's binaries.
- [ ] **Texture format** — the arena mod ships `*_geo.bin` files but only the `Coop Cafe Pipe` DynOS pack ships `.tex` files. Need to confirm: does coopdx auto-convert PNGs at load, or does the converter need to emit raw `.tex` (`G_IM_FMT_RGBA` / `G_IM_SIZ_*` formats)? The Lua side accepts both via `get_texture_info()` per `docs/lua/guides/modfs.md:170-174`, but native mod-folder loading via `mod_activate_tex` (`mod.c:83-104`) only triggers on `.tex`. PNG handling is not in the C activation path.
- [ ] **`smlua_audio_utils.{c,h}`** — referenced in §3 but not read here. Documents music/sound replacement APIs (`smlua_audio_utils_replace_sequence`) needed if we want to map MB64's `mb64_save.seq[5]` music selection to a coopdx sequence.
- [ ] **Camera mode for custom levels** — `HOOK_ON_SET_CAMERA_MODE`, `HOOK_ON_CHANGE_CAMERA_ANGLE` exist (`smlua_hooks.h:36, 41`) but the default camera behavior for a `level_register`'d level has not been verified. MB64 uses fixed camera modes per level theme.
- [ ] **`ModelExtendedId` for converter-generated models** — when emitting a custom area model, what value goes into `LOAD_MODEL_FROM_GEO`? `ModelExtendedId` enum (`smlua_model_utils.h:6-396`) is exhaustive for vanilla; custom models seem to be assigned dynamically. Need to trace the `dynos_add_actor_custom` → `model_id` allocation.
- [ ] **Skybox** — the prior MB64 attempt failed at "skybox not painting." `dynos_level_load_background` (`dynos.c.h:66`) and the texture-list-based skybox system (`dynos_mgr_lvl.cpp:141-174`) handle this. Need to map MB64's `mb64_save.bg` index to a coopdx skybox texture or geo layout.
- [ ] **Behavior version compatibility** — `.bhv` files have a 3-byte version prefix. The current version is 1.0.1. Whether older files are accepted, and what happens if our converter emits a newer version, has not been verified (`dynos_bin_behavior.cpp` would need closer reading around the `case DATA_TYPE_BEHAVIOR_SCRIPT` dispatch).
- [ ] **Multi-area levels** — MB64 levels are single-area. Coopdx supports multi-area via `AREA(idx, geo_ptr)` / `END_AREA` brackets. Strategy B should emit a single area (id 1); confirmed via arena's structure but not directly traced.
- [ ] **Mod ↔ level association** — `CustomLevelInfo.modIndex` is set from `gLuaLoadingMod` (`smlua_level_utils.c:129-149`). What happens if the mod is later disabled and re-enabled at runtime, or if multiple mods register the same `scriptEntryName`? `dynos_mgr_lvl.cpp:60-65` returns silently on duplicate names. Edge cases for level reload after `mods_refresh_local()` are unverified.

---

## References

- DynOS magic constant: `data/dynos_bin_compress.cpp:8`
- DATA_TYPE enum: `data/dynos.cpp.h:31-57`
- Level script lookup: `data/dynos_mgr_lvl.cpp:24-35`
- Behavior hooking: `data/dynos_mgr_bhv.cpp:90-106`
- Mod file scanning: `src/pc/mods/mod.c:358-401`
- Mod activation dispatcher: `src/pc/mods/mod.c:152-180`
- Lua VM init: `src/pc/lua/smlua.c:310-388`
- `level_register` impl: `src/pc/lua/utils/smlua_level_utils.c:87-168`
- ModFS spec: `sm64ex-coop/docs/lua/guides/modfs.md`
- Hook event enum: `src/pc/lua/smlua_hooks.h:16-78`
- Arena example: `mods/arena/main.lua`
- Companion docs: [`sm64-mb64-notes-and-annotations.md`](sm64-mb64-notes-and-annotations.md), [`coopdx-lvl-format-spec.md`](coopdx-lvl-format-spec.md), [`mb64-format-spec.md`](mb64-format-spec.md), [`mb64-to-coopdx-mapping.md`](mb64-to-coopdx-mapping.md)
