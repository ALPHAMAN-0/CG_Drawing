# 4. Solution strategy

The app runs student code without a C++ toolchain. It rewrites the supported C++ subset into JavaScript, runs it against an emulated GL API, and records what would be drawn. Both views then read the same recorded data and the same coordinate mapping, so they always agree.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| No server and no install, yet students run real C++ | Regex-based transpile to JavaScript, then `new Function` with GL names injected | [ADR-0003](../04-adr/0003-transpile-cpp-subset-to-javascript.md) |
| Plain stack that opens from disk | Plain HTML, CSS and vanilla ES6 JavaScript, no build | [ADR-0002](../04-adr/0002-plain-web-stack-no-build.md) |
| Show immediate-mode drawing on a page | 2D canvas emulation of immediate mode; one NDC-to-pixel function for both views | [ADR-0004](../04-adr/0004-canvas-2d-gl-emulation.md) |
| Keep the code easy to find in a small team | One `app.js` file with numbered comment sections | [ADR-0006](../04-adr/0006-single-file-app-with-comment-sections.md) |
| Protect the page from runaway student code | Operation and loop budgets that throw a message | [ADR-0007](../04-adr/0007-stop-runaway-student-code-with-budgets.md) |
| Publish with no manual step | GitHub Pages, published from `main` with no build output | [ADR-0005](../04-adr/0005-github-pages-static-deploy.md) |
| Record decisions with their reasons | Markdown ADRs in `docs/04-adr/` | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |

## How the strategy meets the quality goals

- **Fidelity (NFR-03):** `ndcToPx()` in `app.js` section 4 maps coordinates for the graph and the GLUT view. It uses the size of each canvas, so both views place a vertex at the same relative position in their frame. See [QS-01](10-quality-requirements.md).
- **Reliability (NFR-04):** the emulated calls count their work, and braced loops get a budget. Both stop runaway code with a message. See [06-runtime-view.md](06-runtime-view.md) §6.4 and [08-crosscutting-concepts.md](08-crosscutting-concepts.md).
- **Usability (NFR-07):** Auto mode re-runs the code 500 ms after the last keystroke. Hover and table rows highlight the same vertex.
- **Portability (NFR-01):** the three static files are the whole app. See [07-deployment-view.md](07-deployment-view.md).

**Evidence:** `app.js` (sections 1 to 4, 8, 10), `index.html`, `.github/workflows/deploy.yml`, `docs/04-adr/`
