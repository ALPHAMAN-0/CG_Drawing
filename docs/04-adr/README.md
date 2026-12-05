# Architecture Decision Records

This folder records the significant technical decisions of the Coordinate Visualizer (repo `CG_Drawing`) in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted. The decisions are summarised for the architecture in [arc42 §9](../02-arc42/09-architecture-decisions.md).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown architectural decision records | accepted | 2026-12-05 |
| [0002](0002-plain-web-stack-no-build.md) | Plain HTML, CSS and vanilla JavaScript with no build step | accepted | 2026-06-30 |
| [0003](0003-transpile-cpp-subset-to-javascript.md) | Transpile a C++ subset to JavaScript and run it in the browser | accepted | 2026-06-30 |
| [0004](0004-canvas-2d-gl-emulation.md) | Emulate OpenGL immediate mode on the 2D canvas | accepted | 2026-06-30 |
| [0005](0005-github-pages-static-deploy.md) | Publish the static site with GitHub Pages from main | accepted | 2026-06-30 |
| [0006](0006-single-file-app-with-comment-sections.md) | Keep the app logic in one file with comment sections | accepted | 2026-06-30 |
| [0007](0007-stop-runaway-student-code-with-budgets.md) | Stop runaway student code with operation and loop budgets | accepted | 2026-06-30 |

Dates are the date of the first git commit that shows the decision in the code. ADR-0001 is dated by the commit that added this folder.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`. Numbers are never reused.
2. Fill it in with `status: proposed`, and commit it in the same commit (or pull request) as the code change it records.
3. Set `status: accepted` once the change is on `main`, and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
