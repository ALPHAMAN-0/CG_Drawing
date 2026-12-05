# 4. Solution strategy

The app runs student code without a C++ toolchain. It rewrites the supported C++ subset into JavaScript, runs it against an emulated GL API, and records what would be drawn. Both views then read the same recorded data and the same coordinate mapping, so they always agree.

| Concern | Choice | Why (see the ADR) |
|---------|--------|-------------------|
| Language and stack | Plain HTML, CSS and vanilla ES6 JavaScript | [ADR-0002](../adr/0002-plain-web-stack-no-build.md) |
| Running C++ code | Regex-based transpile to JavaScript, then `new Function` with GL names injected | [ADR-0003](../adr/0003-transpile-cpp-subset-to-javascript.md) |
| Drawing | 2D canvas emulation of immediate mode, one NDC-to-pixel function for both views | [ADR-0004](../adr/0004-canvas-2d-gl-emulation.md) |
| Code layout | One `app.js` file with numbered comment sections | [ADR-0006](../adr/0006-single-file-app-with-comment-sections.md) |
| Hosting | GitHub Pages, published from `main` with no build output | [ADR-0005](../adr/0005-github-pages-static-deploy.md) |
| Recording decisions | Markdown ADRs in `docs/adr/` | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

## How the strategy meets the quality goals

- **Fidelity:** `ndcToPx()` in `app.js` section 4 maps coordinates for the graph and the GLUT view. It uses the size of each canvas, so both views place a vertex at the same relative position in their frame.
- **Safe to run:** the emulated calls count their work, and braced loops get a budget. Both stop runaway code with a message. See [06-runtime-view.md](06-runtime-view.md) and [08-crosscutting-concepts.md](08-crosscutting-concepts.md).
- **Zero setup:** the three static files are the whole app. See [07-deployment-view.md](07-deployment-view.md).
