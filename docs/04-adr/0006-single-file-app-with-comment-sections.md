---
status: accepted
date: 2026-06-30
decision-makers: project maintainers
---

# Keep the app logic in one file with comment sections

## Context and Problem Statement

The app logic is one file, `app.js`, of 1015 lines. It holds the transpiler, the GL emulator, the renderers, the table, the presets and the UI wiring. How should the logic be split: into several files, or kept together with its parts marked by comments?

## Decision Drivers

* The app should open from disk with no server
* Sections share state with no export and import plumbing
* No build step ([ADR-0002](0002-plain-web-stack-no-build.md))

## Considered Options

* One `app.js` file with numbered comment sections inside one IIFE
* Several ES module files loaded with `type="module"`
* A bundler with several source files

## Decision Outcome

Chosen option: "One `app.js` file with numbered comment sections inside one IIFE", because it keeps the page openable from disk and needs no bundler. The sections share module-level variables such as `G`, `currentVerts` and `hotIndex`, and none of them is exported.

### Consequences

* Good, because everything about the app is in one file, which is easy to search.
* Good, because sections share state with no exports or imports.
* Bad, because the file is long. Edits in one section can break another.
* Bad, because section boundaries are comments only, so nothing enforces them. As the file grows, the risk of breaking an unrelated section grows. See [R-06](../02-arc42/11-risks-and-technical-debt.md).

### Confirmation

`app.js` has one IIFE with `'use strict'` (lines 9 and 10) and 13 numbered sections plus the PRESET PROGRAMS block. Nothing else in the repo imports its internals.

## Pros and Cons of the Options

### Several ES module files loaded with `type="module"`

* Good, because boundaries are clear and each file can be tested on its own.
* Bad, because it means more files to load, and some browsers need a server when the page is opened from disk (inferred).
* Neutral, because the rejection reason is inferred: the repo has no test setup and the single file matches the "open `index.html`" goal.

### A bundler with several source files

* Good, because the source is clean and the output is one file.
* Bad, because it adds a build step and breaks [ADR-0002](0002-plain-web-stack-no-build.md).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `app.js` (section headers, IIFE on lines 9 and 10), `ARCHITECTURE.md` section 6, `git log --diff-filter=A -- app.js` (first added 2026-06-30). The original reasoning was not recorded; points marked (inferred) are reconstructed.
