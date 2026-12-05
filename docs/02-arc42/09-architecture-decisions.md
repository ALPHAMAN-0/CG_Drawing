# 9. Architecture decisions

Each decision has its own file in [../04-adr/](../04-adr/). The index with status and date is in the [ADR index](../04-adr/README.md).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown architectural decision records | accepted | 2026-12-05 |
| [ADR-0002](../04-adr/0002-plain-web-stack-no-build.md) | Plain HTML, CSS and vanilla JavaScript with no build step | accepted | 2026-06-30 |
| [ADR-0003](../04-adr/0003-transpile-cpp-subset-to-javascript.md) | Transpile a C++ subset to JavaScript and run it in the browser | accepted | 2026-06-30 |
| [ADR-0004](../04-adr/0004-canvas-2d-gl-emulation.md) | Emulate OpenGL immediate mode on the 2D canvas | accepted | 2026-06-30 |
| [ADR-0005](../04-adr/0005-github-pages-static-deploy.md) | Publish the static site with GitHub Pages from main | accepted | 2026-06-30 |
| [ADR-0006](../04-adr/0006-single-file-app-with-comment-sections.md) | Keep the app logic in one file with comment sections | accepted | 2026-06-30 |
| [ADR-0007](../04-adr/0007-stop-runaway-student-code-with-budgets.md) | Stop runaway student code with operation and loop budgets | accepted | 2026-06-30 |

The dates for ADR-0002 to ADR-0007 are the first git commit that shows the decision in the code (see each ADR's More Information). The reasons for them were not recorded at the time, so the options are reconstructed.

**Evidence:** `docs/04-adr/`, `git log --diff-filter=A` for `app.js`, `index.html`, `.github/workflows/deploy.yml`
