# arc42: architecture of the Coordinate Visualizer

The Coordinate Visualizer is a static, browser-only web app. A student pastes OpenGL and GLUT C++ code. The app turns the supported subset into JavaScript, runs it against a small Canvas 2D emulation of OpenGL immediate mode, and shows two synced views: a labeled graph of the vertex coordinates and the GLUT window output. It has no server, no build step and no install. The repo has no automated tests.

The sections follow the [arc42 template](https://arc42.org). The diagrams are in [C4 model](../03-c4-model/README.md). Decisions are in the [ADR index](../04-adr/README.md). Requirements are in the [RTM](../05-rtm/README.md).

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Purpose, key features, four quality goals, stakeholder roles |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Plain HTML, CSS and ES6 JavaScript; no build; static hosting on GitHub Pages |
| 3 | [Context and scope](03-context-and-scope.md) | Student and browser on one side; GitHub Pages and GitHub Actions on the other; no external API, no database |
| 4 | [Solution strategy](04-solution-strategy.md) | Regex transpile, `new Function` run, canvas emulation, one coordinate mapping for both views |
| 5 | [Building block view](05-building-block-view.md) | Three files (`index.html`, `styles.css`, `app.js`) and the numbered sections of `app.js` |
| 6 | [Runtime view](06-runtime-view.md) | Visualize, preset load, hover, and the runaway-code stop |
| 7 | [Deployment view](07-deployment-view.md) | Open the file or serve the folder; push to `main` publishes to GitHub Pages |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Transpiler rules, name-shadowing sandbox, errors, state, rendering, accessibility |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Links to ADR-0001 to ADR-0007 |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and measurable quality scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Known risks with suggested mitigations, highest impact first |
| 12 | [Glossary](12-glossary.md) | Domain and technical terms |

## Quick tour

For a ten-minute overview, read §1 (goals), §3 (context), §4 (strategy) and §5 (building blocks), then the [C4 Level 2 container diagram](../03-c4-model/02-container.md).

**Evidence:** `README.md`, `ARCHITECTURE.md`, `app.js`, `index.html`, `.github/workflows/deploy.yml`
