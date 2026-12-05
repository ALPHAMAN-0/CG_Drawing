# Architecture Decision Records

ADRs record the decisions that shape CG_Drawing. The format is Nygard style. See [template.md](template.md). Decisions 0002 to 0006 were reconstructed from the code, so each one says whether its reason is stated in the repo or inferred.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](0002-plain-web-stack-no-build.md) | Plain HTML, CSS and vanilla JavaScript with no build step | accepted | unknown |
| [0003](0003-transpile-cpp-subset-to-javascript.md) | Transpile a C++ subset to JavaScript and run it in the browser | accepted | unknown |
| [0004](0004-canvas-2d-gl-emulation.md) | Emulate OpenGL immediate mode on the 2D canvas | accepted | unknown |
| [0005](0005-github-pages-static-deploy.md) | Publish the static site with GitHub Pages from main | accepted | unknown |
| [0006](0006-single-file-app-with-comment-sections.md) | Keep the app logic in one file with comment sections | accepted | unknown |

To add a decision, copy [template.md](template.md), take the next number, and add a row here. Do not rewrite an accepted ADR. Write a new one that supersedes it.
