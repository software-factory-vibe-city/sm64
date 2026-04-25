# Task: Distill and Document the Two Codebases

## Goal

Deep-dive into the `sm64-mb64` and `sm64ex-coop` source trees. Extract the structural facts needed to design the MB64 → coopdx converter (Strategy B from scratchpad). Produce annotated notes for each repo.

## Deliverables

1. **`sm64-mb64-notes-and-annotations.md`**  
   - File layout (top-level dirs, key src/ subdirs, build system)
   - .mb64 on-disk format (libcart usage, serialization order, structs)
   - In-memory level representation (key structs the renderer consumes)
   - MB64-specific systems: tile themes, custom objects, behaviors, face culling
   - Where the renderer diverges from stock n64decomp/sm64
   - Notes on anything the converter must faithfully replicate

2. **`sm64ex-coop-notes-and-annotations.md`**  
   - File layout (top-level dirs, key src/ subdirs, build system)
   - Modding surface: DynOS, Lua API, custom geo/collision loading mechanisms
   - What a minimal level mod looks like end-to-end (folder layout, entry points)
   - Object/behavior registration system
   - Where coopdx diverges from stock sm64ex/sm64-port
   - Notes on capabilities and ceilings relevant to ingesting MB64 output

## Scope

- Read the source; do not run it. (No need to build or execute for this task.)
- Focus on structure, data formats, and interfaces — not logic internals.
- Flag any unknowns / TODO items explicitly.

## References

- Scratchpad: `./llm-notes/scratchpad.md`
- Phase 1 Discovery docs: `./docs/discovery/`