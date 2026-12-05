# 1. Introduction and goals

The Coordinate Visualizer is a study tool for computer graphics students. It answers one question: which `glVertex2f` coordinates produce this shape, and what does the shape look like in a GLUT window?

## Requirements overview

The key features below are listed in full, with IDs, in the [RTM](../05-rtm/README.md).

- Paste OpenGL or GLUT C++ code and press Visualize (Ctrl+Enter). See FR-01 and FR-02.
- **Graph view:** NDC graph paper with the origin at the centre, y pointing up, range -1 to +1. Every vertex is plotted and labeled with its `(x, y)`. See FR-03.
- **GLUT view:** the shape drawn at the window size from `glutInitWindowSize`, on the background from `glClearColor`. A note appears when the window is not square. See FR-04.
- **Vertex table:** one row per vertex (number, primitive, x, y, colour, swatch). Hovering a row or a graph point highlights the other. See FR-07 and FR-08.
- **Presets:** built-in programs for tutorials, lab and class tasks, and assignment stubs. See FR-09.
- **Unsupported calls** show a message instead of a crash. See FR-10 and FR-12.

## Quality goals

The priority order is inferred from the README wording and the code effort behind each goal. The motivations are taken from the README and `app.js`.

| Priority | Quality goal (ISO 25010) | Motivation | Requirement |
|----------|--------------------------|------------|-------------|
| 1 | Functional suitability (fidelity) | The graph and the GLUT view show what OpenGL would draw for the same coordinates (`README.md`, "Graph View"; `app.js` section 4). | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Reliability (safe to run) | Unsupported calls warn. Runaway code stops with a message (`app.js` sections 1 to 3 and 9). | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Usability (fast feedback) | Results appear on Visualize. With Auto on, they appear 500 ms after typing stops (`app.js` sections 8 and 10). | NFR-07 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Portability (zero setup) | No build and no install. Open the page or serve the folder (`README.md`, "Run locally"). | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Stakeholders

| Role | Interest |
|------|----------|
| Student (in a university computer graphics course) | Check coordinates, and take screenshots of both views for submissions (`README.md`, "Presets" and the course credit). |
| Maintainer | Keep the app small, working on GitHub Pages and easy to change (inferred). |
| Learner outside the course | Use the tool as a general OpenGL learning aid (inferred from the README wording). |

**Evidence:** `README.md`, `app.js`, `index.html`, `docs/05-rtm/README.md`
