---
status: accepted
date: 2026-06-30
decision-makers: project maintainers
---

# Emulate OpenGL immediate mode on the 2D canvas

## Context and Problem Statement

The course teaches OpenGL immediate mode: `glBegin`, `glVertex2f`, `glEnd`, with colours set by `glColor3f`. The tool must show two views, a graph of the coordinates and the GLUT window output, and both must agree. The app must work with no WebGL setup and no external library. How should the draw calls be shown?

## Decision Drivers

* Both views must agree on every vertex
* No WebGL setup or external library
* The GLUT view must look like the window output (pixels, not vector shapes)

## Considered Options

* Record each GL call as data and paint it with the 2D canvas API
* WebGL
* SVG

## Decision Outcome

Chosen option: "Record each GL call as data and paint it with the 2D canvas API", because it keeps one recorded list for both views and needs no GPU setup. `primitives()` in `app.js` section 5 turns each draw into points, lines or polygons, and `ndcToPx()` in section 4 maps NDC to pixels for both canvases.

### Consequences

* Good, because one mapping function (`ndcToPx()`) keeps both views in step.
* Good, because the recorded command list lets the table, the graph and the GLUT view share one source.
* Bad, because only the emulated subset is drawn. Anything else is ignored with a warning.
* Bad, because canvas drawing may differ slightly from a real GLUT window, for example in anti-aliasing (inferred).

### Confirmation

`ndcToPx()` is the only NDC mapping in `app.js`, and both `renderGraph()` and `renderGlut()` call it. The expected result for a known point is checked by hand in [QS-01](../02-arc42/10-quality-requirements.md). There is no automated test.

## Pros and Cons of the Options

### WebGL

* Good, because it draws on the GPU and is closer to modern OpenGL.
* Bad, because modern WebGL has no immediate mode. The app would need its own shaders and buffers, and more code for each primitive (inferred).

### SVG

* Good, because each shape is an element, which is easy to inspect.
* Bad, because line width and fill rules do not match GLUT, and it is harder to match the window size exactly (inferred). The GLUT view must match the window output, which is a pixel canvas.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `app.js` sections 1, 4, 5 and 6, `index.html` (`#graph` and `#glut` canvases), `git log --diff-filter=A -- app.js` (first added 2026-06-30). The original reasoning was not recorded; points marked (inferred) are reconstructed. The risk that a bug in `ndcToPx()` moves both views together is in [QS-01](../02-arc42/10-quality-requirements.md).
