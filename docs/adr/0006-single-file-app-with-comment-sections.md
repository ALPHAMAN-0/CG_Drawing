# ADR-0006: Keep the app logic in one file with comment sections

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app logic is one file, `app.js`, of 1015 lines. It holds the transpiler, the GL emulator, the renderers, the table, the presets and the UI wiring. `ARCHITECTURE.md` section 6 says module boundaries are numbered comment sections (1 to 13). The file is wrapped in one IIFE with `'use strict'`. Nothing else in the repo depends on its internals.

## Decision
We keep all app logic in `app.js`. We mark its parts with numbered comment headers and keep them inside one IIFE. Sections share module-level variables such as `G`, `currentVerts` and `hotIndex`. None of them is exported.

## Alternatives Considered
### Alternative 1: Several ES module files loaded with `type="module"`
- **Pros**: Clear boundaries. Each file can be tested on its own.
- **Cons**: More files to load. Needs a server for some browsers when opened from disk (inferred).
- **Why not**: (inferred) The repo has no test setup, and the single file matches the "open index.html" goal.

### Alternative 2: A bundler with several source files
- **Pros**: Clean source and one output file.
- **Cons**: Adds a build step. Breaks ADR-0002.
- **Why not**: See [ADR-0002](0002-plain-web-stack-no-build.md).

## Consequences
### Positive
- Everything about the app is in one file. Easy to search.
- Sections share state with no exports or imports.

### Negative
- The file is long. Edits in one section can break another.
- Section boundaries are comments only, so nothing enforces them.

### Risks
- As the file grows, the risk of breaking an unrelated section grows. See [R-06](../architecture/11-risks-and-technical-debt.md).
