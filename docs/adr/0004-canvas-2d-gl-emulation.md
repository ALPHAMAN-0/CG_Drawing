# ADR-0004: Emulate OpenGL immediate mode on the 2D canvas

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The course teaches OpenGL immediate mode: `glBegin`, `glVertex2f`, `glEnd`, with colours set by `glColor3f`. The tool must show two views: a graph of the coordinates and the GLUT window output. Both views must agree. The app must work with no WebGL setup or external library.

## Decision
We record each GL call as data (`G.commandList`) and paint it with the 2D canvas API. `primitives()` turns each draw into points, lines or polygons. `ndcToPx()` maps NDC to pixels for both canvases.

## Alternatives Considered
### Alternative 1: WebGL
- **Pros**: Real GPU drawing. Closer to modern OpenGL.
- **Cons**: Modern WebGL has no immediate mode. The app would need its own shaders and buffers, and more code for each primitive.
- **Why not**: (inferred) The course teaches immediate mode, and the app needs only a small set of shapes.

### Alternative 2: SVG
- **Pros**: Each shape is an element. Easy to inspect.
- **Cons**: Line width and fill rules do not match GLUT. Harder to match the window size exactly.
- **Why not**: (inferred) The GLUT view must match the window output, which is a pixel canvas.

## Consequences
### Positive
- One mapping function (`ndcToPx()`) keeps both views in step.
- The recorded command list lets the table, the graph and the GLUT view share one source.

### Negative
- Only the emulated subset is drawn. Anything else is ignored with a warning.
- Canvas drawing may differ slightly from a real GLUT window, for example in anti-aliasing (inferred).

### Risks
- A bug in `ndcToPx()` would move both views together, which hides it. Test the mapping with known points. See [QS-01](../architecture/10-quality-requirements.md).
