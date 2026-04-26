# Plan: Create sm64ex-coop-notes-and-annotations.md

## Context

The coopdx annotation document is missing from `docs/discovery/` despite being marked completed in the backlog. Three existing discovery docs (`coopdx_modding_surface.md`, `coopdx_minimal_mod.md`, `coopdx-lvl-format-spec.md`) reference it as '(pending)'. This task produces the comprehensive annotation document and removes the pending markers.

## Key Source Paths

### File Layout
- Top-level: `sm64ex-coop/` — actors/, assets/, data/, docs/, dynos/, include/, levels/, lib/, mods/, res/, sound/, src/, textures/, tools/
- PC-specific code: `src/pc/` — lua/, mods/, network/, gfx/, audio/, djui/, discord/, fs/, controller/, utils/
- Lua utilities: `src/pc/lua/utils/` — smlua_level_utils.h, smlua_model_utils.h, smlua_collision_utils.h, smlua_obj_utils.h, etc.
- DynOS C++ layer: `data/dynos_*.cpp` (50+ files), `data/dynos.cpp.h`, `data/dynos.c.h`
- Example mods: `mods/arena/`, `mods/hide-and-seek.lua`, `mods/cheats.lua`, etc.
- DynOS packs: `dynos/packs/`
- Build system: `Makefile`, `dynos.mk`, `util.mk`

### DynOS System
- Binary format: `data/dynos_bin_compress.cpp` (compression), `data/dynos_bin_read.cpp` (reading)
- Asset managers: `data/dynos_mgr_actor.cpp`, `data/dynos_mgr_col.cpp`, `data/dynos_mgr_tex.cpp`, `data/dynos_mgr_lvl.cpp`, `data/dynos_mgr_bhv.cpp`, `data/dynos_mgr_models.cpp`
- Asset loaders: `data/dynos_bin_actor.cpp`, `data/dynos_bin_col.cpp`, `data/dynos_bin_lvl.cpp`, `data/dynos_bin_behavior.cpp`, `data/dynos_bin_geo.cpp`, etc.
- C API bridge: `data/dynos.c.h` — `dynos_add_level()`, `dynos_add_actor_custom()`, `dynos_add_behavior()`, `dynos_add_collision()`, `dynos_add_texture()`

### Lua API Surface
- Level registration: `src/pc/lua/utils/smlua_level_utils.h` — `level_register(scriptEntryName, courseNum, fullName, shortName, acousticReach, echoLevel1, echoLevel2, echoLevel3)`
- Model loading: `src/pc/lua/utils/smlua_model_utils.h` — `smlua_model_util_get_id(name)`, `smlua_model_util_load(extId)`, enum ModelExtendedId
- Collision loading: `src/pc/lua/utils/smlua_collision_utils.h` — `smlua_collision_util_get(name)`, `smlua_collision_util_get_current_terrain_collision()`
- Object spawning: `src/pc/lua/utils/smlua_obj_utils.h` — `spawn_sync_object(behaviorId, modelId, x, y, z, objSetupFunction)`, `spawn_non_sync_object(...)`
- Hook system: `src/pc/lua/smlua_hooks.h` — 50+ hook event types, `hook_behavior()`, `hook_mario_action()`, `hook_event()`
- Hook events: `src/pc/lua/smlua_hook_events.inl` — full list with signatures
- ModFS: `src/pc/mods/mod_fs.h` — `MOD_FS_URI_FORMAT`, `mod_fs_get()`, `mod_fs_create()`
- ModFS docs: `docs/lua/guides/modfs.md`

### Mod Activation Flow
- Entry: `src/pc/mods/mods.c` — `mods_load()` scans mod directories, calls `mod_load()` per entry
- Activation: `src/pc/mods/mod.c` — `mod_activate()` iterates files, dispatches by extension:
  - `.bin` → `mod_activate_bin()` → `dynos_add_actor_custom()`
  - `.col` → `mod_activate_col()` → `dynos_add_collision()`
  - `.lvl` → `mod_activate_lvl()` → `dynos_add_level()`
  - `.bhv` → `mod_activate_bhv()` → `dynos_add_behavior()`
  - `.tex` → `mod_activate_tex()` → `dynos_add_texture()`
  - `.lua`/`.luac` → loaded by smlua
- File discovery: `mod_load_files()` scans subdirs with specific extensions per directory:
  - Root (recursive): `.lua`, `.luac`
  - `actors/`: `.bin`, `.col`
  - `data/`: `.bhv`
  - `textures/`: `.tex`
  - `levels/`: `.lvl`
  - `sound/`: `.m64`, `.mp3`, `.aiff`, `.ogg`

### Behavior Registration
- `.bhv` format: `data/dynos_bin_behavior.cpp` — BEHAVIOR_MAJOR_VER=1, MINOR=0, PATCH=1
- Manager: `data/dynos_mgr_bhv.cpp` — `DynOS_Bhv_Activate()`, `DynOS_Bhv_HookAllCustomBehaviors()`
- Lua hook: `hook_behavior(behaviorId, objectList, replaceBehavior, initFunction, loopFunction, behaviorName)` in `smlua_hooks.c`
- Custom behavior registration: `smlua_hook_custom_bhv()` assigns `LUA_BEHAVIOR_FLAG` (bit 15) and pushes global

### Arena Mod Reference
- `mods/arena/main.lua` — `level_register()` calls for 8 levels
- `mods/arena/levels/` — 8 `.lvl` files
- `mods/arena/actors/` — 11 `.bin` geometry files
- `mods/arena/textures/` — `.tex` files
- `mods/arena/sound/` — `.ogg` audio

## Approach

1. Create `docs/discovery/sm64ex-coop-notes-and-annotations.md` with 7 major sections plus introduction
2. Every claim must reference specific source file paths
3. Unknowns explicitly flagged as TODO
4. Document must be at least 500 lines
5. After creation, update the three discovery docs to remove '(pending)' markers

## Pitfalls

- Must trace claims to exact source paths — no hand-waving
- The `data/` directory has both C++ (DynOS internals) and C header (bridge API) — must distinguish
- Some functions exist in the C bridge (`dynos.c.h`) that wrap C++ implementations — note the layering
- `mod_activate_bhv()` stores behaviors in `data/` subdirectory, not `behaviors/` as one might expect
- The `.bin` extension is used for geo data in actors, but `.lvl` is also binary — must distinguish

## Testing Strategy

- Verify file exists and is ≥500 lines
- Verify no '(pending)' markers remain in the three discovery docs
- Verify all 7 content sections are present
- Verify source paths are specific (not vague)
