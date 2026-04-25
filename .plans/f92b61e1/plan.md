# Plan: Clone MB64 and coopdx source repos

## Context
The `sm64-mb64/` and `sm64ex-coop/` directories currently contain only placeholder READMEs:
- `sm64-mb64/README.md` → `# sm64-mb64 repository`
- `sm64ex-coop/README.md` → `# sm64ex-coop repository`

Both need to be replaced with the full source trees of their respective GitHub repos so deep-dive analysis can proceed.

## Source Repos
1. **Mario-Builder-64**: `https://github.com/rovertronic/Mario-Builder-64` — default branch `maker-dev`
2. **sm64coopdx**: `https://github.com/coop-deluxe/sm64coopdx` — default branch `main`

Both repos are accessible (verified via `git ls-remote`).

## Approach
1. Remove the placeholder directories entirely (they only contain a trivial README each).
2. Clone each repo into the correct directory name:
   - `git clone https://github.com/rovertronic/Mario-Builder-64 sm64-mb64/`
   - `git clone https://github.com/coop-deluxe/sm64coopdx sm64ex-coop/`
3. Verify both directories have real source files at top level (Makefile, src/, include/, etc.).
4. The cloned repos include their own READMEs, so placeholder removal + clone automatically satisfies "placeholder READMEs are replaced by the repos' actual READMEs".

## Pitfalls
- **Disk space**: 68 GB available; both repos are likely < 500 MB each — safe.
- **Git nesting**: The worktree is itself a git repo. Cloning a repo inside it creates a nested `.git`. This is fine — the inner repos are just source data for analysis, not meant to be committed to the outer repo. The `.gitignore` only ignores `.pi-factory/`, so the cloned dirs' contents would show as untracked in the outer repo. That's acceptable for this use case.
- **Branch selection**: Using each repo's default branch (`maker-dev` / `main`) which is appropriate for analysis.

## Testing Strategy
- Verify `sm64-mb64/` contains expected top-level entries (Makefile, src/, etc.)
- Verify `sm64ex-coop/` contains expected top-level entries (Makefile, src/, include/, etc.)
- Verify original placeholder READMEs are gone
- Verify the repos' own READMEs are present
