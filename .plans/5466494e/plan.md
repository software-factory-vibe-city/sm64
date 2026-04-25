# Plan: Update .pi-factory/design-document.md with the MB64→Coopdx Converter Project Specification

## Context

The `.pi-factory/design-document.md` currently contains only the default template placeholder text ("# Project Name\n\nDescribe what the agent should build."). It needs to be replaced with the real project specification derived from `llm-notes/scratchpad.md`.

The project is a **converter tool** that reads MB64 (Mario Builder 64) `.mb64` level files and emits coopdx-loadable level mods, making MB64 levels playable in SM64 Coop Deluxe. The chosen approach is **Strategy B** — an offline converter — as documented in the scratchpad.

## Key Files

| File | Role |
|------|------|
| `.pi-factory/design-document.md` | Target file to rewrite — currently default template |
| `llm-notes/scratchpad.md` | Source of truth for the project spec (problem, strategy, phased plan, hard-won notes) |
| `llm-notes/tasks/distill-and-document-codebases.md` | Current task (Discovery phase) — defines deliverables |
| `docs/discovery/` | Existing discovery docs (4 files + tasks.md) |
| `.pi-factory/harness/discovery-docs.test.ts` | Existing test harness that validates discovery doc structure |

## Approach

The design document must serve as the **agent-facing specification** for the software factory. It should contain enough detail that an agent can work on any phase of the project autonomously. Specifically:

1. **Replace** the default template with a complete project specification
2. **Structure** the document to clearly describe:
   - **Problem statement**: MB64 levels need to be playable in coopdx; the two codebases have diverged and are not API-compatible
   - **Strategy B**: Offline `.mb64` → coopdx-native level mod converter, with rationale for why B was chosen over A, C, D
   - **Phased plan**: Discovery → Format spec + mapping table → MVP converter → Coverage rollout → Packaging
   - **Current phase**: Discovery — with its specific deliverables and open questions
   - **Hard-won notes**: libcart big-endian, prior attempt failures, etc.
3. **Preserve** all the detail from the scratchpad — don't summarize away important nuance
4. **Reference** the existing discovery docs and task definition as supplementary material

## Pitfalls

- Don't lose the nuance of *why* Strategy B was chosen — the comparison with alternatives A/C/D is critical context for any agent working on this
- The hard-won notes about libcart and prior attempt failures must be prominent — they prevent repeating known mistakes
- The document should be self-contained enough that an agent doesn't need to read the scratchpad separately, but should reference it for provenance
- The existing test harness (`discovery-docs.test.ts`) validates the *output* of the Discovery phase (docs in `docs/discovery/`), not the design document itself, so this change won't break any tests

## Testing Strategy

- Read the file and verify it's no longer the default template
- Verify it contains key phrases: "Strategy B", "libcart", "big-endian", "coopdx", "MB64", "Discovery"
- Verify it covers the phased plan (at least phases 1-3)
- Verify it includes rationale for Strategy B over alternatives
- Verify it indicates the current phase is Discovery
