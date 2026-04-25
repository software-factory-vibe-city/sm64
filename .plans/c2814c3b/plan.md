# Plan: Create sm64ex-coop-notes-and-annotations.md

## Context

This document is the central source-verified reference for the sm64ex-coop/sm64coopdx codebase. It is cross-referenced as "pending" from `docs/discovery/coopdx_minimal_mod.md` and `docs/discovery/coopdx_modding_surface.md`. The existing discovery docs contain many "TBD" and "Investigate" markers that this document must resolve.

## Key Findings from Source Exploration

### File Layout
- Top-level dirs: `actors/`, `assets/`, `autogen/`, `bin/`, `data/`, `developer/`, `docs/`, `dynos/`, `include/`, `lang/`, `levels/`, `lib/`, `mods/`, `palettes/`, `res/`, `sound/`, `src/`, `text/`, `textures/`, `tools/`
- Build system: GNU Make with `Makefile`, `Makefile.split`, `dynos.mk`, `util.mk`
- `dynos.mk` adds `-DDYNOS` compile flag and copies `dynos/` to build dir
- `data/` contains all DynOS C++ implementation (45+ .cpp files)

### DynOS System
- **Source path**: `data/dynos.cpp.h` (header), `data/dynos.c.h` (C bridge), `data/dynos_mgr_*.cpp` (managers), `data/dynos_bin_*.cpp` (binary I/O)
- **Asset formats**: `.bin` (geo/actor), `.col` (collision), `.lvl` (level script), `.bhv` (behavior script), `.tex` (texture)
- **Loading mechanism**: `mod_activate()` in `src/pc/mods/mod.c` scans mod directory, calls `dynos_add_actor_custom()`, `dynos_add_collision()`, `dynos_add_level()`, `dynos_add_behavior()`, `dynos_add_texture()` per file extension
- **Pack system**: `dynos/packs/` contains pre-compiled DynOS packs; mods can also generate packs dynamically
- **Binary format**: BinFile class reads/writes custom binary serialization; `GfxData` struct holds all asset types

### Lua API Surface
- **1967 bound functions** in `src/pc/lua/smlua_functions_autogen.c`
- **Key categories** (from `src/pc/lua/utils/`):
  - `smlua_obj_utils`: spawn_sync_object, spawn_non_sync_object, obj field get/set, iteration
  - `smlua_model_utils`: smlua_model_util_get_id (lookup by geo name), model loading, custom model registration
  - `smlua_collision_utils`: smlua_collision_util_get, collision_find_floor/ceil, get terrain collision, get level collision
  - `smlua_level_utils`: level_register, warp_to_level, warp_to_castle, level_is_vanilla_level
  - `smlua_gfx_utils`: gfx_create/vtx_create (runtime display list + vertex creation), gfx_parse, lighting/fog/skybox
  - `smlua_text_utils`: dialog replacement, course name/act name replacement
  - `smlua_audio_utils`: sequence replacement, sound playback
  - `smlua_anim_utils`: animation loading
  - `smlua_camera_utils`: camera mode setting
  - `smlua_misc_utils`: various game state functions
  - `smlua_deprecated`: legacy functions

- **Hook system**: `src/pc/lua/smlua_hooks.h` defines 55+ hook events (HOOK_UPDATE, HOOK_MARIO_UPDATE, HOOK_ON_LEVEL_INIT, HOOK_ON_HUD_RENDER, etc.)
- **hook_behavior()**: Can override vanilla behaviors or create entirely new Lua behaviors with init/loop callbacks

### Key Question: Can mods define arbitrary custom geometry and collision at load time?

**YES** — with specific mechanisms:
1. **DynOS .bin files** (actors/): Contain GeoLayout + DisplayLists + Vertices + Textures. Loaded by `dynos_add_actor_custom()`. These define full custom geometry including vertices, display lists, and textures.
2. **DynOS .col files**: Contain SM64-native collision data (COL_INIT/COL_VERTEX/COL_TRI format). Loaded by `dynos_add_collision()`. Retrieved via `smlua_collision_util_get()`.
3. **DynOS .lvl files**: Contain full level scripts with geometry, collision, macro objects, trajectories. Loaded by `dynos_add_level()`. Registered via Lua `level_register()`.
4. **DynOS .bhv files**: Contain compiled behavior scripts. Loaded by `dynos_add_behavior()`. Auto-hooked via `DynOS_Bhv_HookAllCustomBehaviors()`.
5. **Lua runtime gfx_create()/vtx_create()**: Can create display lists and vertex buffers at runtime, but these are for object-level rendering, not level terrain.

**However**: For a custom level with terrain, the `.lvl` file is the primary mechanism. It encapsulates the level script that references collision and geo data. The `level_register()` Lua function connects the script entry name to a course number.

### Minimal Level Mod Structure
From `mod_load_files()` in `src/pc/mods/mod.c`:
```
mod_name/
├── main.lua               # Required entry point (single-file mods can be just .lua)
├── actors/                 # .bin (geo+gfx+tex) + .col (collision data)
│   ├── my_model.bin
│   └── my_collision.col
├── data/                   # .bhv (behavior scripts)
│   └── my_behavior.bhv
├── levels/                 # .lvl (level scripts)
│   └── level_entry.lvl
├── textures/               # .tex (custom textures)
│   └── my_texture.tex
├── sound/                  # .m64, .mp3, .aiff, .ogg
└── *.lua / **/*.lua        # Additional Lua scripts (recursive)
```

**No manifest.json** — metadata is extracted from Lua header comments:
- `-- name: <name>`
- `-- incompatible: <name>`
- `-- category: <name>`
- `-- description: <text>`
- `-- pausable: <true|false>`
- `-- ignore-script-warnings: <true|false>`

### Object and Behavior Registration
- **hook_behavior()** in Lua: `hook_behavior(overrideBehaviorId, objectList, replaceBehavior, initFunc, loopFunc, bhvName)` — creates new behavior or overrides existing
- **DynOS .bhv files**: Compiled behavior scripts loaded at mod activate time, auto-hooked via `smlua_hook_custom_bhv()`
- **bhvScript is supported** via DynOS binary format — .bhv files contain BehaviorScript data that gets registered and can be referenced by name
- **BehaviorId enum**: 540+ vanilla behaviors in `include/behavior_table.h`; custom behaviors get IDs >= id_bhv_max_count

### Divergence from Stock sm64ex/sm64-port
- Entire `src/pc/` directory is coopdx-specific (network, Lua, DJUI, DynOS bridge, mod system)
- `data/` directory with 45+ DynOS C++ files is entirely coopdx
- `src/pc/lua/` with 20+ files is entirely coopdx
- `src/pc/djui/` custom UI system is entirely coopdx
- `src/pc/mods/` mod loading system is entirely coopdx
- `src/pc/network/` multiplayer networking is entirely coopdx
- `src/engine/surface_load.h` has `load_static_object_collision()` — coopdx extension
- `include/level_commands.h` has OBJECT_EXT_LUA_* constants — coopdx extension for Lua-controlled objects

### Capabilities and Ceilings for MB64 Ingestion
1. Custom geometry: YES via .bin (actors) or .lvl (level scripts) — DynOS processes GeoLayout + Gfx + Vtx
2. Custom collision: YES via .col files or embedded in .lvl — uses standard SM64 COL_INIT/COL_VERTEX/COL_TRI format
3. Custom behaviors: YES via .bhv files (native) or hook_behavior() (Lua) — bhvScript IS supported
4. Custom textures: YES via .tex files or embedded in .bin
5. Custom levels: YES via .lvl files + level_register() Lua call
6. Custom music: YES via sound/ directory (.m64, .ogg, etc.)
7. Object spawning: YES via spawn_sync_object() / spawn_non_sync_object()
8. Runtime geometry creation: PARTIAL — gfx_create()/vtx_create() for object-level rendering, not terrain

**Ceiling**: Mods cannot define *arbitrary* new terrain collision purely through Lua at runtime. For level terrain, you need a .lvl or .col file. But these CAN be created as binary files and placed in the mod directory — no coopdx patching required.

## Approach

Write the document in sections corresponding to the acceptance criteria. Each claim will cite specific source file paths. Unknowns that cannot be resolved from source will be flagged as TODO.

## Testing Strategy

- Verify document exists at `docs/discovery/sm64ex-coop-notes-and-annotations.md`
- Verify each acceptance criterion is addressed
- Verify all claims trace to specific source paths
- Verify unknowns are flagged
