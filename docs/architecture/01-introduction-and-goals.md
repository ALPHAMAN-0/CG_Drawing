# 1. Introduction and goals

## Purpose

CG_Drawing is a study tool for computer graphics students. It answers one question: which `glVertex2f` coordinates produce this shape, and what does the shape look like in a GLUT window? (Source: `README.md`.)

## Key features

- Paste OpenGL or GLUT C++ code and press Visualize (Ctrl+Enter).
- **Graph view:** NDC graph paper with the origin at the centre, y pointing up, range -1 to +1. Every vertex is plotted and labeled with its `(x, y)`.
- **GLUT view:** the shape drawn at the window size from `glutInitWindowSize`, on the background from `glClearColor`.
- **Vertex table:** one row per vertex (number, primitive, x, y, colour, swatch). Hovering a row or a graph point highlights the other.
- **Presets:** built-in programs for tutorials, lab and class tasks, and assignment stubs.
- Unsupported calls show a message instead of a crash.

The full list of requirements is in [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).

## Quality goals

1. **Fidelity.** The graph and the GLUT view show what OpenGL would draw for the same coordinates. (`README.md`, `app.js` section 4.)
2. **Fast feedback.** Results appear on Visualize. With Auto on, they appear 500 ms after typing stops. (`app.js` section 10.)
3. **Safe to run.** Unsupported calls warn. Runaway code stops with a message. (`app.js` sections 2 and 3.)
4. **Zero setup.** No build and no install. Open the page or serve the folder. (`README.md`.)

## Stakeholders

| Stakeholder | Interest |
|-------------|----------|
| Students in the AIUB Computer Graphics course | Check coordinates, and take screenshots of both views for submissions. (`README.md`, "Built for the AIUB Computer Graphics course") |
| Repository maintainers | Keep the app small, working on GitHub Pages and easy to change. (inferred) |
| Users outside the course | Use the tool as a general OpenGL learning aid. (inferred from the README wording) |
