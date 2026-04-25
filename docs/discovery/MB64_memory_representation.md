# MB64 In-Memory Level Representation

This document describes how Mario Builder 64 (MB64) represents levels in memory — the data structures the MB64 renderer consumes and produces at runtime.

## Renderer Architecture

MB64 renders levels using the **F3DEX2 microcode** on real N64 hardware (or emulated). This is a fundamentally different rendering path from coopdx's PC-native renderer, which is descended from `sm64-port`.

The renderer divergence means:
- MB64 uses N64-specific display lists, RDP textures, and triangle/quad primitives
- coopdx uses PC GPU-native formats (likely OpenGL/DirectX/Vulkan)
- Direct struct compatibility between the two renderers is **not** expected

> See [`sm64-mb64-notes-and-annotations.md`](sm64-mb64-notes-and-annotations.md) (pending) for the full in-memory struct layout and renderer code walkthrough.

## Key In-Memory Structures

### Face Culling (User-Placed Blocks)

MB64 generates geometry from user-placed blocks. Critically, MB64 performs **face culling at edit time** — when a user places a block, MB64 analyzes adjacent blocks and removes internal faces that will never be visible. This produces optimized geometry where only exposed surfaces are rendered.

> ⚠️ **Converter implication**: The converter must either replicate face culling on the coopdx side, or MB64's pre-culled geometry can be used directly if the geometry formats are compatible. The prior researcher's attempt hit the "floor geo not activating collisions" problem — likely a misalignment between MB64's face-culled collision data and coopdx's collision surface expectations.

### Custom Block Themes

MB64 ships many custom block themes beyond stock SM64 textures. Each theme is a tile/texture set. Custom themes mean:
- MB64 has texture atlases or tile theme descriptors not present in stock SM64
- Block IDs in the .mb64 format may map to theme-local texture indices
- These themes must be ported to coopdx as reusable mod assets (Strategy B's approach)

### Custom Objects (Novel Behaviors)

MB64 defines **custom object types** with novel behaviors that do not exist in coopdx. The canonical examples are:
- **Red/Blue coin boxes** — colored variants of the standard coin box with different behavior
- MB64 may also define other objects with custom behavior scripts

These cannot be mapped 1:1 to stock sm64 objects. Strategy B handles this by porting MB64-specific objects into coopdx as reusable mod assets once, then wiring them up per-level in the converter.

### Custom Behavior Scripts

MB64 object behaviors are written in SM64's behavior script language (bhvScript). Custom behaviors extend or replace stock behaviors. See [`sm64-mb64-notes-and-annotations.md`](sm64-mb64-notes-and-annotations.md) (pending) for:
- How custom behaviors are stored in the .mb64 and loaded at runtime
- How behavior IDs are assigned and whether collisions with coopdx's behavior registry are possible
- List of known MB64-specific behavior scripts

## Critical Unknowns (TODO: verify against source)

- [ ] Exact struct names and field layouts for the in-memory level representation
- [ ] How face culling is implemented (per-block comparison? post-processing pass?)
- [ ] What texture descriptor format MB64 uses (texture atlas index? raw tile indices?)
- [ ] How object spawn data is structured (object ID → position → behavior script pointer)
- [ ] Whether MB64 uses any compressed or run-length-encoded geometry data

## Relation to Strategy B Converter

The converter reads MB64's in-memory representation through libcart's deserialization. Because the two renderers are incompatible, the converter must:
1. Decode MB64's level data from .mb64
2. Map each element (geometry, collision, textures, objects) to coopdx-native equivalents
3. Emit a coopdx mod where MB64-specific systems (face culling, custom themes, custom objects) are implemented on the coopdx side

The two symptoms that killed the prior attempt were renderer-side problems: **skybox not painting** and **floor geo not activating collisions**. Strategy B avoids these by letting coopdx's renderer do all the drawing with coopdx-native data.
