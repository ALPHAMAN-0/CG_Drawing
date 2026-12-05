# Architecture (arc42)

CG_Drawing is a static, browser-only web app. A user pastes OpenGL and GLUT C++ code. The app turns the supported subset into JavaScript, runs it against a small Canvas 2D emulation of OpenGL immediate mode, and shows two synced views: a labeled graph of the vertex coordinates and the GLUT window output. The app needs no server, no build step and no install. The repo has no automated tests.

The sections follow the [arc42 template](https://arc42.org).

| Section | File | Topic |
|---------|------|-------|
| 1 | [01-introduction-and-goals.md](01-introduction-and-goals.md) | Purpose, features, quality goals, stakeholders |
| 2 | [02-architecture-constraints.md](02-architecture-constraints.md) | Technical, organisational and convention constraints |
| 3 | [03-context-and-scope.md](03-context-and-scope.md) | Business and technical context |
| 4 | [04-solution-strategy.md](04-solution-strategy.md) | Key technology and structure choices |
| 5 | [05-building-block-view.md](05-building-block-view.md) | Static structure of the page and of `app.js` |
| 6 | [06-runtime-view.md](06-runtime-view.md) | Important runtime scenarios |
| 7 | [07-deployment-view.md](07-deployment-view.md) | Local run, GitHub Pages deploy |
| 8 | [08-crosscutting-concepts.md](08-crosscutting-concepts.md) | Input handling, sandbox, errors, state |
| 9 | [09-architecture-decisions.md](09-architecture-decisions.md) | Links to every ADR |
| 10 | [10-quality-requirements.md](10-quality-requirements.md) | Quality tree and quality scenarios |
| 11 | [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md) | Risks with suggested mitigations |
| 12 | [12-glossary.md](12-glossary.md) | Domain and technical terms |

Decision records live in [../adr/README.md](../adr/README.md). Requirements live in [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
