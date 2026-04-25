# Minimal Coopdx Level Mod

This document describes the structure and content of a minimal, hand-authored SM64 Coop Deluxe (coopdx) level mod — the target output format for the Strategy B converter. Understanding a minimal mod end-to-end is essential to knowing what the converter must emit.

## Target Output: coopdx Loadable Level Mod

Strategy B produces a **coopdx-loadable level mod** from a `.mb64` file. The mod consists of geometry data, collision data, texture/theme assets, and object spawn lists that coopdx's mod system can load without patching the base game.

A level mod is structured as a **drop-in folder** placed in coopdx's `mods/` directory. See [`sm64ex-coop-notes-and-annotations.md`](sm64ex-coop-notes-and-annotations.md) (pending) for the exact folder layout, asset loader entry points, and DynOS pack format details.

## Minimal Mod Structure

Based on coopdx's mod system (DynOS + Lua + ModFS), a minimal level mod should include:

```
mod_name/
├── main.lua                 # Lua entry point for dynamic setup (spawning, hooks, asset loading)
├── levels/
│   └── level_<name>_entry.lvl  # Level entry file (defines level entry, references geo/collision)
├── actors/
│   └── <name>_geo.bin          # Custom geometry (raw display list binary, PC GPU format)
│   └── <name>_collision.col    # Collision data (binary collision surface data)
├── textures/
│   └── <texture>.tex           # Custom textures (raw texture binary, .tex or .png)
└── dynos/packs/
    └── <pack_name>/            # Optional DynOS asset pack (contains .geo.bin, .tex, etc.)
```

**Note**: Mods are discovered via folder structure in the `mods/` directory — there is no `manifest.json`. The `main.lua` (or any `.lua` script in the mod folder) is executed at startup. ModFS (`mod_fs_get()` / `mod_fs_create()`) provides sandboxed file I/O.

> **Geometry and collision format confirmed**: `.geo.bin` (binary display list) loaded via `smlua_model_util_get_id(uri)`. `.col` (binary collision data) loaded via `smlua_collision_util_get(uri)`. See [`docs/lua/guides/modfs.md`](sm64ex-coop/docs/lua/guides/modfs.md) for the ModFS URI pattern: `string.format(MOD_FS_URI_FORMAT, modFs.modPath, "<filepath>")`.

## Converter Output: What Must Be Emitted

The converter must produce files in coopdx's mod format for each level element:

| MB64 Source | coopdx Target | Converter Step |
|---|---|---|
| Geometry data (vertices, triangles) | `.geo.bin` custom geometry file | Convert display lists → PC GPU display list binary |
| Collision surfaces | `.col` collision data file | Map MB64 collision surfaces → SM64 collision binary format |
| Object spawn data | Lua spawn code or `.lvl` level entry | Map MB64 object IDs + positions → `spawn_object_at_pos()` calls or `.lvl` entries |
| Custom textures / themes | `.tex` or `.png` texture files | Export or re-map tile theme data |
| Custom behaviors | `.bhv` files or Lua scripts | Port MB64 bhvScript → SMLua behavior functions |

MB64-only content (custom block themes, red/blue box objects) is ported **once** as reusable coopdx mod assets, then wired up per-level by the converter.

## Entry Points

coopdx level mods load through **DynOS**, which scans the `mods/` directory and loads each mod's assets. The mod discovery mechanism is **folder-based** — each subfolder in `mods/` is treated as a separate mod.

Entry points in order:
1. `mods/<mod_name>/` — folder discovered by scanning `mods/` directory
2. `main.lua` in the mod folder — executed at startup for dynamic setup
3. `.lvl` level entry files — define level entries with associated geo/collision assets
4. DynOS packs in `dynos/packs/` — optional bundled asset packs (`.geo.bin`, `.tex`)

Lua scripts can perform dynamic setup: spawning objects, loading assets via ModFS URIs, hooking into game events. Custom geometry is loaded via:
```lua
local uri = string.format(MOD_FS_URI_FORMAT, modFs.modPath, "custom_geo.bin")
local E_MODEL_CUSTOM = smlua_model_util_get_id(uri)
```
Custom collision is loaded via:
```lua
local uri = string.format(MOD_FS_URI_FORMAT, modFs.modPath, "custom_collision.col")
local COL_CUSTOM = smlua_collision_util_get(uri)
```

See [`sm64ex-coop-notes-and-annotations.md`](sm64ex-coop-notes-and-annotations.md) (pending) for the full loader entry points, DynOS pack format, and Lua-onLoad API.

## Critical Unknowns

- [x] **Exact geometry file format accepted by coopdx** — RESOLVED: `.geo.bin` (binary display list data, PC GPU format). Loaded as a ModFS asset via `smlua_model_util_get_id(uri)`. DynOS packs also ship `.geo.bin` files directly (e.g., `dynos/packs/Coop Cafe Pipe/warp_pipe_geo.bin`).
- [x] **Collision data file format** — RESOLVED: `.col` (binary collision surface data). Loaded via `smlua_collision_util_get(uri)` with ModFS URI. Example: `actors/big_paddle_collision.col` in arena mod.
- [ ] Spawn list format (object ID field width, behavior script reference method) — PARTIALLY RESOLVED: Uses Lua spawn functions (`spawn_object_at_pos`, etc.) or `.lvl` level entry files. Detailed binary format awaits coopdx annotation.
- [x] **Manifest schema** — RESOLVED: No `manifest.json` exists. Mod discovery is folder-based (each subfolder in `mods/` is a separate mod). Schema is not applicable.
- [ ] How coopdx associates a level mod with a specific in-game level / warp destination (awaiting coopdx annotation)

## Relation to Strategy B MVP Gate

The MVP converter must produce a mod that coopdx can load, drop into the `mods/` folder, and have Mario walkable on it. This means:
- Geometry must be in `.geo.bin` format that coopdx's renderer can consume
- Collision must activate correctly (the prior attempt's "floor geo not activating collisions" failure)
- At minimum one texture set must be loaded (stock SM64 or custom via `.tex`/`.png`)

Once the MVP level works, coverage expands to tile themes, custom objects, custom behaviors, skybox, music, and terrain features — each a separate incremental step.
