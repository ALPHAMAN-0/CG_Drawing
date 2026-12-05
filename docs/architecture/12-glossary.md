# 12. Glossary

| Term | Meaning in this repo |
|------|----------------------|
| ADR | Architecture decision record. A short Markdown file that records one decision. See [../adr/README.md](../adr/README.md). |
| arc42 | The architecture documentation template used in this folder. See [README.md](README.md). |
| Canvas 2D | The browser drawing API (`getContext('2d')`) used for both views. |
| Clear colour | The background colour set by `glClearColor`. Default black. |
| Command list | The list of recorded draw calls (`G.commandList`). Each entry holds a mode and its vertices. |
| Coordinate chip | The small label that shows a vertex number and its `x` and `y`, or the NDC position, when you hover the graph. |
| Device pixel ratio | The browser's ratio of physical to logical pixels. The canvas is scaled by it so lines stay sharp. |
| GL emulator | The part of `app.js` (section 1) that stands in for OpenGL and GLUT calls. |
| GLUT | OpenGL Utility Toolkit. Creates the window and runs the display callback. |
| Graph view | The canvas that shows NDC graph paper and the vertices. |
| GLUT view | The canvas that shows the window output as OpenGL would draw it. |
| Hot vertex | The vertex that is highlighted by hover or by a table row. |
| Immediate mode | The OpenGL style of sending each vertex with `glBegin`, `glVertex2f` and `glEnd`. |
| Loop budget | The maximum count of loop iterations (6,000,000) before the run stops. |
| NDC | Normalised device coordinates. The range is -1 to +1 on both axes, with y up and the origin at the centre. |
| Op budget | The maximum count of GL calls (2,000,000) before the run stops. |
| Preset | A built-in example program in the Preset dropdown. |
| Primitive | One GL drawing mode, such as `GL_TRIANGLES` or `GL_QUADS`. The app turns each one into points, lines or polygons. |
| Transpile | Rewrite C++ subset code into JavaScript. See `app.js` section 2. |
| Vertex | One point sent with `glVertex2f`. It has a position and the colour and size that were set at the time. |
| Watchdog | The `__tick()` call that counts loop iterations. |
