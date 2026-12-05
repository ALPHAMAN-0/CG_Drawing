# Requirements Traceability Matrix

This matrix traces each requirement of the Coordinate Visualizer to its design, code and tests. It was traced against commit `e50bf36` on 2026-12-06. The requirements come from two sources: the README (its stated purpose, supported GL and GLUT subset, presets, run and deploy steps), and behaviour that the code shows but the README does not state (marked `Inferred from code`). The repo has no issue tracker and no requirements file.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Accept pasted OpenGL or GLUT C++ and rewrite the supported subset to JavaScript: includes, float suffixes, `display` and `main`, loops, locals and C math | `README.md` | [arc42 §4](../02-arc42/04-solution-strategy.md), [ADR-0003](../04-adr/0003-transpile-cpp-subset-to-javascript.md) | `app.js` (section 2) | None (no automated test) | Implemented |
| FR-02 | Emulate the GL and GLUT calls and record each draw as data | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-canvas-2d-gl-emulation.md) | `app.js` (section 1) | None (no automated test) | Implemented |
| FR-03 | Graph view: NDC graph paper with the origin at the centre, y pointing up, range -1 to +1, and every vertex labeled with its x and y | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-canvas-2d-gl-emulation.md) | `app.js` (section 6), `index.html` | None (no automated test) | Implemented |
| FR-04 | GLUT view: the window at the size from `glutInitWindowSize`, the background from `glClearColor`, filled primitives, and a note when the window is not square | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-canvas-2d-gl-emulation.md) | `app.js` (section 6), `index.html` | None (no automated test) | Implemented |
| FR-05 | Draw the primitives `GL_POINTS`, `GL_LINES`, `GL_LINE_LOOP`, `GL_LINE_STRIP`, `GL_TRIANGLES`, `GL_TRIANGLE_FAN`, `GL_TRIANGLE_STRIP`, `GL_QUADS`, `GL_QUAD_STRIP` and `GL_POLYGON` | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md) | `app.js` (section 5) | None (no automated test) | Implemented |
| FR-06 | Set the colour with `glColor3f` (0 to 1), `glColor3ub` (0 to 255) and `glColor3d` | `README.md` (`glColor3d` is in the code only) | [arc42 §8](../02-arc42/08-crosscutting-concepts.md) | `app.js` (section 1) | None (no automated test) | Implemented |
| FR-07 | Vertex table with number, primitive, x, y, colour and swatch. Hovering a row highlights that vertex on the graph | Inferred from code (`index.html`, Vertices card) | [arc42 §5](../02-arc42/05-building-block-view.md) | `app.js` (sections 7 and 8), `index.html` | None (no automated test) | Implemented |
| FR-08 | Hovering the graph reads the nearest vertex (within 8 logical pixels) or the NDC position | Inferred from code | [arc42 §6](../02-arc42/06-runtime-view.md) | `app.js` (section 8) | None (no automated test) | Implemented |
| FR-09 | A preset dropdown with the tutorial, Lab Task-1, Class Task-1 and assignment programs. The red trapezoid preset loads on start | `README.md` ("Presets") | [arc42 §5](../02-arc42/05-building-block-view.md) | `app.js` (PRESET PROGRAMS section and section 12), `index.html` | None (no automated test) | Implemented |
| FR-10 | Show a friendly message for unsupported code, and keep the partial drawing after a runtime error | `README.md` ("Anything outside this subset shows a friendly message") | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#error-handling) | `app.js` (sections 2, 3 and 9) | None (no automated test) | Implemented |
| FR-11 | Editor with line numbers, Tab inserting two spaces, Ctrl+Enter (or Cmd+Enter) to run, and an Auto option that runs 500 ms after typing stops | Inferred from code (`index.html` toolbar) | [arc42 §6](../02-arc42/06-runtime-view.md) | `app.js` (sections 10, 11 and 13), `index.html` | None (no automated test) | Implemented |
| FR-12 | Calls to GL or GLUT functions that the app does not implement are listed as ignored, and the run continues with status `Ran with warnings` | Inferred from code (`app.js` section 2, `scanUnsupported()`) | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#error-handling), [QS-05](../02-arc42/10-quality-requirements.md) | `app.js` (sections 2 and 9) | None (no automated test) | Implemented |
| FR-13 | Reset clears the editor, the preset choice, the drawing and the vertex table | Inferred from code (`index.html` Reset button) | [arc42 §6](../02-arc42/06-runtime-view.md) | `app.js` (section 10, `resetAll()`), `index.html` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | No build and no install. Open `index.html` or serve the folder | `README.md` ("Run locally") | [arc42 §7](../02-arc42/07-deployment-view.md), [ADR-0002](../04-adr/0002-plain-web-stack-no-build.md) | `index.html`, `styles.css`, `app.js` | None (no automated test) | Implemented |
| NFR-02 | All work runs in the browser. There is no server-side part | `README.md` ("How it works") | [arc42 §3](../02-arc42/03-context-and-scope.md), [ADR-0003](../04-adr/0003-transpile-cpp-subset-to-javascript.md) | `app.js` (section 3) | None (no automated test) | Implemented |
| NFR-03 | Coordinate fidelity: NDC from -1 to +1, y up, and one mapping function for both views | `README.md` ("Graph View") | [arc42 §4](../02-arc42/04-solution-strategy.md), [QS-01](../02-arc42/10-quality-requirements.md), [ADR-0004](../04-adr/0004-canvas-2d-gl-emulation.md) | `app.js` (section 4) | None (no automated test) | Implemented |
| NFR-04 | Runaway code stops with a message. Limits: 2,000,000 GL operations and 6,000,000 iterations of braced loops | Inferred from code | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#budgets-against-runaway-code), [ADR-0007](../04-adr/0007-stop-runaway-student-code-with-budgets.md), [R-02](../02-arc42/11-risks-and-technical-debt.md) | `app.js` (sections 1, 2 and 3) | None (no automated test) | Partial |
| NFR-05 | Push to `main` publishes the site to GitHub Pages, with a manual run option | `README.md` ("Deployment") | [arc42 §7](../02-arc42/07-deployment-view.md), [ADR-0005](../04-adr/0005-github-pages-static-deploy.md) | `.github/workflows/deploy.yml` | None (no automated test) | Implemented |
| NFR-06 | Plain stack: HTML, CSS and vanilla ES6 JavaScript, with no framework and no bundler | Inferred from code (`ARCHITECTURE.md` section 1) | [arc42 §2](../02-arc42/02-architecture-constraints.md), [ADR-0002](../04-adr/0002-plain-web-stack-no-build.md) | `index.html`, `styles.css`, `app.js` | None (no automated test) | Implemented |
| NFR-07 | Usability: Auto runs the code 500 ms after typing stops, and hovering the graph or a table row highlights the same vertex | Inferred from code (`app.js` sections 8 and 10) | [arc42 §10](../02-arc42/10-quality-requirements.md), [QS-02](../02-arc42/10-quality-requirements.md), [QS-03](../02-arc42/10-quality-requirements.md) | `app.js` (sections 8 and 10) | None (no automated test) | Implemented |
| NFR-08 | Accessibility: the status pill and the error strip are announced to assistive technology, the tabs expose their selected state, and the editor has a label | Inferred from code (`index.html` ARIA attributes) | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#accessibility), [QS-08](../02-arc42/10-quality-requirements.md) | `index.html` | None (no automated test) | Partial |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 21 (13 FR, 8 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 19 / 2 / 0 / 0 / 0 |

## Gaps

- **No automated test:** all 21 rows. The repo has no test files and no test script.
- **Stated but not implemented:** none found. Each GL and GLUT call listed in the README is in `GL_FUNCS` in `app.js`.
- **Partial:** NFR-04 (the watchdog covers only braced `for` and `while` loops whose condition has no `)`; see [R-02](../02-arc42/11-risks-and-technical-debt.md)). NFR-08 (ARIA attributes exist, but keyboard flow and screen reader behaviour are not checked).
- **Unverified:** none.
- **Other gaps seen during the review:** the live demo URL in the README is a placeholder ([R-10](../02-arc42/11-risks-and-technical-debt.md)). The deployment was not run during this review, so the live site is not checked.
