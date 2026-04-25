# Minimal Coopdx Level Mod

This document describes the structure and content of a minimal, hand-authored SM64 Coop Deluxe (coopdx) level mod — the target output format for the Strategy B converter. Understanding a minimal mod end-to-end is essential to knowing what the converter must emit.

## Target Output: coopdx Loadable Level Mod

Strategy B produces a **coopdx-loadable level mod** from a `.mb64` file. The mod consists of geometry data, collision data, texture/theme assets, and object spawn lists that coopdx's mod system can load without patching the base game.

A level mod is structured as a **drop-in folder** placed in coopdx's mods directory. See [`sm64ex-coop-notes-and-annotations.md`](sm64ex-coop-notes-and-annotations.md) (pending) for the exact folder layout, manifest format, and loader entry points.

## Minimal Mod Structure

Based on coopdx's mod system (DynOS + Lua), a minimal level mod should include:

```
mod_name/
├── manifest.json          # Mod metadata (name, version, dependencies)
├── level_data/
│   ├── geometry.*         # Custom geometry files (format TBD; likely .geo or .bin)
│   ├── collision.*        # Collision data file (format TBD)
│   └── spawns.*           # Object spawn list (object ID + position + behavior)
├── textures/
│   └── *.png              # Custom textures (if not using stock SM64 textures)
├── scripts/
│   └── main.lua           # Optional Lua entry point for dynamic setup
└── themes/
    └── *.json             # Optional theme/theme descriptor files
```

> ⚠️ **Exact formats TBD**: The specific geometry file format, collision data format, and spawn list format need to be verified against coopdx source. See [`sm64ex-coop-notes-and-annotations.md`](sm64ex-coop-notes-and-annotations.md) (pending) for the exact file extensions and struct layouts.

## Converter Output: What Must Be Emitted

The converter must produce files in coopdx's mod format for each level element:

| MB64 Source | coopdx Target | Converter Step |
|---|---|---|
| Geometry data (vertices, triangles) | Custom geo file (format TBD) | Convert display lists → coopdx geo format |
| Collision surfaces | Collision data file | Map MB64 collision → coopdx collision format |
| Object spawn data | Spawn list file | Map MB64 object IDs + positions → coopdx spawn format |
| Custom textures / themes | Texture files + theme descriptors | Export or re-map tile theme data |
| Custom behaviors | Lua scripts or behavior scripts | Port MB64 bhvScript → coopdx Lua/native |

MB64-only content (custom block themes, red/blue box objects) is ported **once** as reusable coopdx mod assets, then wired up per-level by the converter.

## Entry Points

coopdx level mods load through **DynOS**, which scans the mods directory and loads each mod's assets. The mod manifest (`manifest.json`) is the entry point that declares:
- Mod name and version
- Asset files and their types
- Any Lua scripts to execute at load time

Lua scripts in `scripts/main.lua` can perform dynamic setup at mod load time (spawning additional objects, setting flags, etc.). However, Lua alone is unlikely to be sufficient for raw custom geometry — DynOS/native asset loading is required.

See [`sm64ex-coop-notes-and-annotations.md`](sm64ex-coop-notes-and-annotations.md) (pending) for the full manifest schema, DynOS loader entry points, and Lua-onLoad API.

## Critical Unknowns (TODO: verify against source)

- [ ] Exact geometry file format accepted by coopdx (`.geo`, `.bin`, custom?)
- [ ] Collision data file format and how collision surfaces are registered
- [ ] Spawn list format (object ID field width, behavior script reference method)
- [ ] Manifest schema (JSON fields and required vs. optional entries)
- [ ] How coopdx associates a level mod with a specific in-game level / warp destination

## Relation to Strategy B MVP Gate

The MVP converter must produce a mod that coopdx can load, drop into the mods folder, and have Mario walkable on it. This means:
- Geometry must be in a format coopdx's renderer can consume
- Collision must activate correctly (the prior attempt's "floor geo not activating collisions" failure)
- At minimum one texture set must be loaded (stock SM64 or custom)

Once the MVP level works, coverage expands to tile themes, custom objects, custom behaviors, skybox, music, and terrain features — each a separate incremental step.
