# Scratchpad

## Problem

Make Mario Builder 64 (MB64) levels — geometry, textures, objects, behaviors — playable in SM64 Coop Deluxe (coopdx).

MB64 is a Hacker64 N64 decomp project (ROM target, big-endian, F3DEX2 microcode renderer). coopdx is PC-native, descended from `sm64-port` → `sm64ex` → `sm64ex-coop`, with its own renderer and Lua mod system. Common ancestor (n64decomp/sm64) means structs/types look superficially similar but the trees have diverged enough that they aren't API-compatible. The renderer paths in particular share no code.

## Chosen strategy: B — offline `.mb64` → coopdx-native level mod converter

Standalone tool reads a `.mb64` file and emits a coopdx-loadable level mod (geometry, collision, textures, object spawn lists, etc., in whatever shape coopdx's mod system already accepts — DynOS / Lua / native).

MB64-only content (custom block themes, novel object types like red/blue boxes, MB64-specific behaviors) gets ported *once* into coopdx as reusable mod assets; the converter just wires them up per-level. Face culling, theme atlases, and behavior glue all live on the coopdx side, inside the renderer that actually has to draw them.

### Why B over the alternatives

- **A. MB64 as a static lib + Lua bindings (prior attempt)**: forces you to keep two divergent codebases linked and to bridge two incompatible renderers. Prior researcher got to "boots into a level" but couldn't get geo/textures right — that's the renderer-bridge problem, and it's the hardest part of A. We'd be repeating the same wall.
- **C. Runtime parser inside a coopdx Lua mod**: same conceptual work as B but at runtime. Better UX (drop-in `.mb64` files), worse for debugging ("is the data wrong, or the renderer wrong?"). Likely hits ceilings on coopdx's Lua API for dynamic geometry/collision. Good follow-on once B works — most of the converter logic can be repackaged as a runtime Lua loader.
- **D. Port MB64 itself to PC**: massive, throws away coopdx's mature netcode. Not in scope.

### The main tradeoff

B trades "reuse MB64's runtime processing" for "translate the data once, let coopdx's existing renderer + mod system do the drawing." Cost: must learn both formats deeply and reimplement MB64's runtime quirks (face culling, custom block themes, MB64-only behaviors) on the coopdx side. Benefit: blast radius is narrow, output is a first-class coopdx mod, no two-binary integration.

## Phased plan

1. **Discovery** — clone both repos. Answer:
   - On-disk `.mb64` format (libcart blob; which structs serialize into it; always big-endian — use libcart, do not reinvent byte swappers).
   - MB64's in-memory level representation (the structs the MB64 renderer actually consumes).
   - coopdx's modding surface — DynOS, Lua API, custom geo/collision/object/behavior loading. What can be done at mod-load time without patching coopdx?
   - What a minimal hand-authored coopdx level mod looks like end-to-end.
2. **Format spec + mapping table** — write a doc describing `.mb64`, the chosen coopdx target format, and the mapping between them. This is the contract the converter implements.
3. **MVP converter** — convert one trivially simple MB64 level (flat floor, one block theme, no custom objects) to a coopdx mod. End-to-end: parse `.mb64`, emit mod, drop into coopdx, walk Mario around it. This is the kill-or-validate gate for the whole strategy.
4. **Coverage rollout** — tile themes, then objects, then custom behaviors, then skybox, then music, then terrain features. Each a separate small PR, each with at least one MB64 level used as a regression test.
5. **Packaging** — once converter is solid, decide offline tool vs runtime Lua mod (Strategy C) vs both. C reuses ~80% of B's logic by then.

## Open questions to resolve during Phase 1

- Does coopdx's Lua/DynOS surface let mods define arbitrary custom geometry + collision at load time? If not, B needs a small native coopdx patch and the calculus shifts.
- How active is MB64 development? Monthly new block types means the converter has a moving target — pushes us toward C earlier.
- Constraint check with user: must work with vanilla coopdx, or are we allowed to fork it?

## Hard-won notes from prior researcher (do not relearn)

- `.mb64` files use libcart, which is **always big-endian**. Use libcart's APIs directly. Do not write custom byte-swappers — prior researcher caught AI doing this repeatedly.
- MB64 was not designed to be linked as a library. The prior "static lib" path required entrypoint refactor and significant struct/fn relocation. Strategy B sidesteps this entirely; we never link MB64 code into coopdx.
- The two specific symptoms that killed the prior attempt: skybox not painting, floor geo not activating collisions. Both are renderer-side problems — exactly what B avoids by emitting coopdx-native data instead of MB64-native data.
