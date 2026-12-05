# Requirements traceability matrix

## Intro

The requirements come from two sources:

- `README.md`: the stated purpose, the supported GL and GLUT subset, presets, run and deploy steps.
- `Inferred from code`: behaviour that the code shows but the README does not state. Each inferred row says so in its Source column.

The repo has no issue tracker or requirements file. Each row links to its design in the arc42 set and, where one exists, to its ADR. Paths in the Implementation column are repo-relative.

Status legend:

| Status | Meaning |
|--------|---------|
| `Implemented` | The code does what the requirement says. Checked by reading the code. |
| `Partial` | The code does part of the requirement. The gap is named in the row. |
| `Not implemented` | The requirement is described but the code does not do it. |
| `Unverified` | A static reading cannot confirm the behaviour. |

Verification is `None (no automated test)` for every row, because the repo has no test files.

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Accept pasted OpenGL or GLUT C++ and rewrite the supported subset to JavaScript: includes, float suffixes, `display` and `main`, loops, locals and C math | `README.md` | [section 4](../architecture/04-solution-strategy.md), [ADR-0003](../adr/0003-transpile-cpp-subset-to-javascript.md) | `app.js` (section 2) | None (no automated test) | Implemented |
| FR-02 | Emulate the GL and GLUT calls and record each draw as data | `README.md` | [section 5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-canvas-2d-gl-emulation.md) | `app.js` (section 1) | None (no automated test) | Implemented |
| FR-03 | Graph view: NDC graph paper with the origin at the centre, y pointing up, range -1 to +1, and every vertex labeled with its x and y | `README.md` | [section 5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-canvas-2d-gl-emulation.md) | `app.js` (section 6), `index.html` | None (no automated test) | Implemented |
| FR-04 | GLUT view: the window at the size from `glutInitWindowSize`, the background from `glClearColor`, filled primitives, and a note when the window is not square | `README.md` | [section 5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-canvas-2d-gl-emulation.md) | `app.js` (section 6), `index.html` | None (no automated test) | Implemented |
| FR-05 | Draw the primitives `GL_POINTS`, `GL_LINES`, `GL_LINE_LOOP`, `GL_LINE_STRIP`, `GL_TRIANGLES`, `GL_TRIANGLE_FAN`, `GL_TRIANGLE_STRIP`, `GL_QUADS`, `GL_QUAD_STRIP` and `GL_POLYGON` | `README.md` | [section 5](../architecture/05-building-block-view.md) | `app.js` (section 5) | None (no automated test) | Implemented |
| FR-06 | Set the colour with `glColor3f` (0 to 1), `glColor3ub` (0 to 255) and `glColor3d` | `README.md` (`glColor3d` is in the code only) | [section 8](../architecture/08-crosscutting-concepts.md) | `app.js` (section 1) | None (no automated test) | Implemented |
| FR-07 | Vertex table with number, primitive, x, y, colour and swatch. Hovering a row highlights that vertex on the graph | Inferred from code (`index.html` Vertices card) | [section 5](../architecture/05-building-block-view.md) | `app.js` (sections 7 and 8), `index.html` | None (no automated test) | Implemented |
| FR-08 | Hovering the graph reads the nearest vertex (within 8 logical pixels) or the NDC position | Inferred from code | [section 6](../architecture/06-runtime-view.md) | `app.js` (section 8) | None (no automated test) | Implemented |
| FR-09 | A preset dropdown with the tutorial, Lab Task-1, Class Task-1 and assignment programs. The red trapezoid preset loads on start | `README.md` ("Presets") | [section 5](../architecture/05-building-block-view.md) | `app.js` (PRESET PROGRAMS section and section 12), `index.html` | None (no automated test) | Implemented |
| FR-10 | Show a friendly message for unsupported code, and keep the partial drawing after a runtime error | `README.md` ("Anything outside this subset shows a friendly message") | [section 8](../architecture/08-crosscutting-concepts.md) | `app.js` (sections 2, 3 and 9) | None (no automated test) | Implemented |
| FR-11 | Editor with line numbers, Tab inserting two spaces, Ctrl+Enter (or Cmd+Enter) to run, and an Auto option that runs 500 ms after typing stops | Inferred from code (`index.html` toolbar) | [section 6](../architecture/06-runtime-view.md) | `app.js` (sections 10, 11 and 13), `index.html` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | No build and no install. Open `index.html` or serve the folder | `README.md` ("Run locally") | [section 7](../architecture/07-deployment-view.md), [ADR-0002](../adr/0002-plain-web-stack-no-build.md) | `index.html`, `styles.css`, `app.js` | None (no automated test) | Implemented |
| NFR-02 | All work runs in the browser. There is no server-side part | `README.md` ("How it works") | [section 3](../architecture/03-context-and-scope.md), [ADR-0003](../adr/0003-transpile-cpp-subset-to-javascript.md) | `app.js` (section 3) | None (no automated test) | Implemented |
| NFR-03 | Coordinate fidelity: NDC from -1 to +1, y up, and one mapping function for both views | `README.md` ("Graph View") | [section 4](../architecture/04-solution-strategy.md), [QS-01](../architecture/10-quality-requirements.md), [ADR-0004](../adr/0004-canvas-2d-gl-emulation.md) | `app.js` (section 4) | None (no automated test) | Implemented |
| NFR-04 | Runaway code stops with a message. Limits: 2,000,000 GL operations and 6,000,000 iterations of braced loops | Inferred from code | [section 8](../architecture/08-crosscutting-concepts.md), [QS-04](../architecture/10-quality-requirements.md), [R-02](../architecture/11-risks-and-technical-debt.md) | `app.js` (sections 1, 2 and 3) | None (no automated test) | Partial: unbraced loops and loops with a `)` in the condition are not guarded |
| NFR-05 | Push to `main` publishes the site to GitHub Pages, with a manual run option | `README.md` ("Deployment") | [section 7](../architecture/07-deployment-view.md), [ADR-0005](../adr/0005-github-pages-static-deploy.md) | `.github/workflows/deploy.yml` | None (no automated test) | Implemented: the workflow is present. A live deploy was not checked |
| NFR-06 | Plain stack: HTML, CSS and vanilla ES6 JavaScript, with no framework and no bundler | Inferred from code (`ARCHITECTURE.md` section 1) | [section 2](../architecture/02-architecture-constraints.md), [ADR-0002](../adr/0002-plain-web-stack-no-build.md) | `index.html`, `styles.css`, `app.js` | None (no automated test) | Implemented |

## Coverage summary

- Requirements: 17 in total, 11 functional (FR) and 6 non-functional (NFR).
- With automated tests: 0 of 17.
- Implemented: 16. Partial: 1 (NFR-04). Not implemented: 0. Unverified: 0.

## Gaps

**Requirements without automated tests.** All 17 rows. The repo has no test files and no test script.

**Partial requirements.**

- NFR-04: the watchdog only covers braced `for` and `while` loops whose condition has no `)`. See [R-02](../architecture/11-risks-and-technical-debt.md).

**Documented features missing from the code.** None found. Each GL and GLUT call listed in the README is in `GL_FUNCS` in `app.js`.

**Other gaps seen during the review.**

- The live demo URL in the README is a placeholder. See [R-10](../architecture/11-risks-and-technical-debt.md).
- Deployment was not run during this review, so the live site is not checked.
