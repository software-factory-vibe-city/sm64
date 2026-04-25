# Mario Builder 64 to SM64 Coop Deluxe Level Converter

## Problem

Make Mario Builder 64 (MB64) levels — geometry, textures, objects, behaviors — playable in SM64 Coop Deluxe (coopdx).

MB64 is a Hacker64 N64 decomp project (ROM target, big-endian, F3DEX2 microcode renderer). coopdx is PC-native, descended from `sm64-port` → `sm64ex` → `sm64ex-coop`, with its own renderer and Lua mod system. Common ancestor (n64decomp/sm64) means structs/types look superficially similar but the trees have diverged enough that they aren't API-compatible. The renderer paths in particular share no code.

## Chosen Strategy: B — Offline `.mb64` → coopdx-native level mod converter

A standalone tool reads a `.mb64` file and emits a coopdx-loadable level mod (geometry, collision, textures, object spawn lists, etc., in whatever shape coopdx's mod system already accepts — DynOS / Lua / native).

MB64-only content (custom block themes, novel object types like red/blue boxes, MB64-specific behaviors) gets ported *once* into coopdx as reusable mod assets; the converter just wires them up per-level. Face culling, theme atlases, and behavior glue all live on the coopdx side, inside the renderer that actually has to draw them.

This strategy trades "reuse MB64's runtime processing" for "translate the data once, let coopdx's existing renderer + mod system do the drawing."

## Phased Plan

This project will follow a phased plan, starting with Discovery.

### Phase 1: Discovery

- Clone both repos (MB64 and coopdx).
- Answer key questions about formats, representations, and modding capabilities.
- Document findings in the `/docs` directory.
