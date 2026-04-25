# Coopdx Modding Surface

This document describes the modding capabilities and limitations of SM64 Coop Deluxe (coopdx), focusing on what can be achieved at mod-load time without patching the core game. Understanding this surface is critical to Strategy B: the converter outputs a coopdx-native mod, which must fit within what coopdx can load.

## coopdx Lineage and Platform Context

coopdx is a **PC-native** mod, descended from the following fork chain:

```
n64decomp/sm64
  └─ sm64-port       (N64 → PC port)
       └─ sm64ex     (UI enhancements)
            └─ sm64ex-coop    (multiplayer)
                 └─ sm64coopdx (DynOS, Lua mods, Coop Deluxe enhancements)
```

This matters because:
- coopdx runs natively on PC with a PC-native renderer (OpenGL/DirectX/Vulkan, not N64 RDP/F3DEX2)
- The Lua mod system and DynOS are coopdx-specific additions
- Many stock sm64 data structures are still present but may have diverged
- coopdx has its own level mod loading system separate from stock sm64

> See [`sm64ex-coop-notes-and-annotations.md`](sm64ex-coop-notes-and-annotations.md) (pending) for the full file layout, build system, and source-level documentation of all modding APIs.

## DynOS — Dynamic Asset Loading System

DynOS is coopdx's system for dynamically loading assets at runtime without patching the base game. Key capabilities documented in the codebase:

| Capability | Status | Notes |
|---|---|---|
| Custom geometry (display lists) | ✅ Yes | Via `.geo.bin` files in DynOS packs or ModFS; loaded with `smlua_model_util_get_id(uri)` |
| Custom collision data | ✅ Yes | Via `.col` files; loaded with `smlua_collision_util_get(uri)` |
| Custom textures/texture atlases | ✅ Yes | `.tex` and `.png` formats; loaded with `get_texture_info(uri)` |
| Custom object spawn lists | ✅ Yes | coopdx spawn system, supported by Lua spawn functions |
| Custom behavior scripts | ⚠️ Partial | `.bhv` files supported in ModFS; behavior registration via SMLua needs verification |
| Custom level backgrounds/skyboxes | ⚠️ Needs source verification | Prior researcher hit skybox paint failure |

## Lua API / Mod System

coopdx exposes a **Lua scripting API** that mods can use for:
- Defining custom game logic and triggers
- Spawning objects dynamically
- Modifying level state at runtime
- Hooking into game events

> **Key open question resolved**: Does coopdx's Lua/DynOS surface let mods define **arbitrary custom geometry and collision** at load time? **YES.** The ModFS system and DynOS pack format support custom geometry (`.geo.bin`), collision (`.col`), and textures (`.tex`/`.png`) loaded at mod-load time. The full pipeline: `.geo.bin` binary display list → ModFS URI → `smlua_model_util_get_id(uri)` → model ID → spawn via Lua. Evidence: `dynos/packs/Coop Cafe Pipe/` contains `warp_pipe_geo.bin` and `burn_smoke_geo.bin`. Collision: `smlua_collision_util_get(uri)` loads `.col` files.

## Lua Ceilings and Constraints

Based on source verification:

- Lua can spawn objects and manipulate game state, and also load custom geometry via ModFS URIs (`smlua_model_util_get_id`) and collision data via `smlua_collision_util_get`
- Full custom geometry pipeline is confirmed: `.geo.bin` binary display lists loaded via ModFS URI → model ID → spawn
- Collision data is loadable via DynOS `.col` files + `smlua_collision_util_get()`
- Behavior scripts (bhvScript) may be partially supported through DynOS's behavior registration — awaiting coopdx annotation for confirmation

## Mod Load Time vs. Patch Time

coopdx distinguishes between:
- **Mod-load time**: What can be done by placing files in the mods directory without recompiling coopdx
- **Patch time**: What requires modifying coopdx source and rebuilding

Strategy B targets mod-load time. The key open question is resolved: full custom geometry and collision support are available at mod-load time through DynOS + ModFS. Strategy B can emit a coopdx mod without touching coopdx source.

## File Formats Reference

coopdx mods use the following file formats (confirmed from source):

| Format | Extension | Purpose |
|---|---|---|
| Level entry | `.lvl` | Defines level entry point, references geo/collision assets |
| Geometry | `.geo.bin` | Raw display list binary (PC GPU format) |
| Collision | `.col` | Collision surface data |
| Textures | `.tex` / `.png` | Texture data |
| Behavior | `.bhv` | Behavior script data |
| Audio | `.m64` / `.aiff` / `.mp3` / `.ogg` | Audio sequences and streams |
| ModFS | `.modfs` | Sandboxed ZIP file system (32 MB max, 512 files) |

## Critical Unknowns

- [x] **DynOS API: can mods define arbitrary custom geometry at load time?** — RESOLVED: Yes, via `.geo.bin` files in DynOS packs or ModFS; loaded with `smlua_model_util_get_id(MOD_FS_URI_FORMAT, modPath, filename)`.
- [x] **DynOS API: can mods define custom collision data at load time?** — RESOLVED: Yes, via `.col` files; loaded with `smlua_collision_util_get(uri)`.
- [ ] Lua API ceiling: what geometry/collision operations are available in Lua vs. native code? (partially resolved above; detailed API surface awaiting coopdx annotation)
- [ ] Does coopdx have a behavior registration system for custom bhvScript? (awaiting coopdx annotation)
- [ ] What is the mod discovery/loading entry point (folder naming convention, manifest file)? (awaiting coopdx annotation)

## Relation to Strategy B Converter

The converter's output must be a valid coopdx level mod. The converter's success depends on:
1. ✅ Whether DynOS can receive custom geometry — **RESOLVED: YES** via `.geo.bin` + ModFS
2. How object spawn lists map from MB64's format to coopdx's spawn format (partially resolved: Lua spawn functions, `.lvl` entry files)
3. Whether custom behaviors can be registered without coopdx patches (awaiting coopdx annotation)
4. How texture/theme data is loaded into coopdx's texture system (`.tex`/`.png` via `get_texture_info`)
