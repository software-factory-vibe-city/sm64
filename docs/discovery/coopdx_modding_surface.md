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
| Custom geometry (display lists) | ⚠️ Investigate | Likely supported via DynOS geo format; ceiling unknown |
| Custom collision data | ⚠️ Investigate | Needs source verification |
| Custom textures/texture atlases | ⚠️ Investigate | Supported for sprites; full-texture loading TBD |
| Custom object spawn lists | ✅ Likely | coopdx uses object spawn lists in level data |
| Custom behavior scripts | ⚠️ Investigate | bhvScript support varies |
| Custom level backgrounds/skyboxes | ⚠️ Investigate | Prior researcher hit skybox paint failure |

## Lua API / Mod System

coopdx exposes a **Lua scripting API** that mods can use for:
- Defining custom game logic and triggers
- Spawning objects dynamically
- Modifying level state at runtime
- Hooking into game events

> ⚠️ **Key open question** (from scratchpad Phase 1 open questions): Does coopdx's Lua/DynOS surface let mods define **arbitrary custom geometry and collision** at load time?

- **If yes**: Strategy B can emit everything as a mod without touching coopdx source.
- **If no**: Strategy B needs a small native coopdx patch to support full custom geometry, which shifts the calculus (vanilla coopdx compatibility vs. richer output).

This is the single most important open question to resolve in the annotation phase.

## Lua Ceilings and Constraints

Based on the codebase structure (pending source confirmation):

- Lua can likely spawn objects and manipulate game state, but is unlikely to define raw GPU geometry buffers
- Full custom geometry (vertices, normals, UVs, indices) probably requires DynOS/native code, not Lua alone
- Collision data may be loadable via DynOS but the API surface needs source verification
- Behavior scripts (bhvScript) may be partially supported through DynOS's behavior registration

## Mod Load Time vs. Patch Time

coopdx distinguishes between:
- **Mod-load time**: What can be done by placing files in the mods directory without recompiling coopdx
- **Patch time**: What requires modifying coopdx source and rebuilding

Strategy B targets mod-load time. If full custom geometry support isn't available at mod-load time, the calculus shifts toward either:
1. A minimal coopdx patch that exposes a custom geometry loader
2. Reconsidering whether Strategy B can meet the user's vanilla-coopdx constraint

> See [`sm64ex-coop-notes-and-annotations.md`](sm64ex-coop-notes-and-annotations.md) (pending) for the full DynOS API surface, Lua function signatures, and exact mod-load-time capabilities.

## Critical Unknowns (TODO: verify against source)

- [ ] DynOS API: can mods define arbitrary custom geometry at load time?
- [ ] DynOS API: can mods define custom collision data at load time?
- [ ] Lua API ceiling: what geometry/collision operations are available in Lua vs. native code?
- [ ] Does coopdx have a behavior registration system for custom bhvScript?
- [ ] What is the mod discovery/loading entry point (folder naming convention, manifest file)?

## Relation to Strategy B Converter

The converter's output must be a valid coopdx level mod. The converter's success depends on:
1. Whether DynOS can receive custom geometry (the primary unknown)
2. How object spawn lists map from MB64's format to coopdx's spawn format
3. Whether custom behaviors can be registered without coopdx patches
4. How texture/theme data is loaded into coopdx's texture system
