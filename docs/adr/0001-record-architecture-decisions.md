# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: no. This record was written on the date above, as the first ADR of this repo.

## Context
The app has several structural choices that are not obvious from the code: no build step, a regex transpiler, a canvas emulator and a single file. A future change could undo one of them without knowing why it was made. The repo had short notes (`ARCHITECTURE.md`, `CLAUDE.md`) but no record of each decision with its alternatives.

## Decision
We record each architecture decision as a short Markdown ADR in `docs/adr/`, numbered in order, using the format in [template.md](template.md).

## Alternatives Considered
### Alternative 1: Keep the notes in `ARCHITECTURE.md` only
- **Pros**: One file. Already exists.
- **Cons**: No status, no date and no record of rejected options. Changes overwrite the old reasoning.
- **Why not**: The notes describe the current state. They do not say why an option was rejected, or when it changed.

### Alternative 2: Use a wiki or an issue tracker
- **Pros**: Easy to edit in a browser.
- **Cons**: Not versioned with the code. Can drift from the repo.
- **Why not**: The docs live in the repo with the code (inferred). A wiki would drift from it.

## Consequences
### Positive
- Each decision has its reason and its alternatives in one place.
- Decisions change in the same pull request as the code.

### Negative
- Writing an ADR takes time for small changes. Use it only for decisions that shape the system.

### Risks
- An ADR that no one updates goes stale. Check the status when the code changes.
