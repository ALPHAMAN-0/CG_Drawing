---
status: accepted
date: 2026-06-30
decision-makers: project maintainers
---

# Plain HTML, CSS and vanilla JavaScript with no build step

## Context and Problem Statement

The tool is for students who open a page and try OpenGL code. Setup must be near zero. The repo has three static files, `index.html`, `styles.css` and `app.js`, and no package manifest. The README says "no build, no npm, no install". How should the app be written so that it runs with no toolchain?

## Decision Drivers

* Students open the page or serve the folder, with nothing to install
* The site is deployed as the files as they are (GitHub Pages)
* Few moving parts to maintain

## Considered Options

* Plain HTML, CSS and vanilla ES6 JavaScript, no build
* A framework with a build tool (for example React with Vite)
* TypeScript with a compiler

## Decision Outcome

Chosen option: "Plain HTML, CSS and vanilla ES6 JavaScript, no build", because the README asks for no build and no install, and the three files are the whole app.

### Consequences

* Good, because opening `index.html` works, and the files are deployed as they are.
* Good, because there are few moving parts and no dependency updates to manage.
* Bad, because there are no modules, no types and no test tooling. Large changes are harder to make safely.
* Bad, because without tests, a change to the transpiler can break presets without warning. See [R-04](../02-arc42/11-risks-and-technical-debt.md).

### Confirmation

The repo has no `package.json` and none appears in its git history (`git log --all -- package.json` is empty). `index.html` loads `app.js` with one script tag, and `README.md` states the no-build rule.

## Pros and Cons of the Options

### A framework with a build tool (for example React with Vite)

* Good, because it gives components, state handling and tooling, and is common in industry.
* Bad, because it needs npm, a build step and a dev server, which adds setup for every student.
* Neutral, because the rejection reason is inferred; the README states the no-build rule.

### TypeScript with a compiler

* Good, because types help larger code.
* Bad, because it needs a compile step before the page runs (inferred to be rejected for the same reason as the framework option).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `README.md`, `ARCHITECTURE.md` section 1, `index.html`, `app.js`, `git log --diff-filter=A -- index.html` (first added 2026-06-30). The original reasoning was not recorded; points marked (inferred) are reconstructed.
