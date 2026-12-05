# ADR-0002: Plain HTML, CSS and vanilla JavaScript with no build step

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The tool is for students who open a page and try OpenGL code. Setup must be near zero. The repo has three static files: `index.html`, `styles.css` and `app.js`. It has no package manifest. `README.md` says "no build, no npm, no install". `ARCHITECTURE.md` section 1 lists the stack as plain HTML5, CSS3 and ES6 JavaScript.

## Decision
We write the app in plain HTML, CSS and vanilla ES6 JavaScript. There is no framework, no bundler and no package manager.

## Alternatives Considered
### Alternative 1: A framework with a build tool (for example React with Vite)
- **Pros**: Components, state handling and tooling. Common in industry.
- **Cons**: Needs npm, a build step and a dev server. Adds setup for every student.
- **Why not**: The README asks for no build and no install. (inferred for the framework part; the README states the no-build rule)

### Alternative 2: TypeScript with a compiler
- **Pros**: Types help larger code.
- **Cons**: Needs a compile step before the page runs.
- **Why not**: Same reason as alternative 1 (inferred).

## Consequences
### Positive
- Open `index.html` and it works. Deploy the files as they are.
- Few moving parts. No dependency updates to manage.

### Negative
- No modules, no types and no test tooling. Large changes are harder to make safely.

### Risks
- Without tests, a change to the transpiler can break presets without warning. See [R-04](../architecture/11-risks-and-technical-debt.md).
