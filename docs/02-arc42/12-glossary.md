# 12. Glossary

Terms in alphabetical order. Each term is the meaning used in this repo.

| Term | Definition |
|------|------------|
| ADR | Architecture decision record: one short MADR file that records one decision. See the [ADR index](../04-adr/README.md). |
| arc42 | The architecture documentation template used in this folder. See [README.md](README.md). |
| C4 model | The diagram set for the architecture: context, container, component, code and deployment. See [03-c4-model](../03-c4-model/README.md). |
| Canvas 2D | The browser drawing API (`getContext('2d')`) used for both views. |
| Clear colour | The background colour set by `glClearColor`. Default black. |
| Command list | The list of recorded draw calls (`G.commandList`). Each entry holds a mode and its vertices. |
| Coordinate chip | The small label that shows a vertex number and its `x` and `y`, or the NDC position, when you hover the graph. |
| Device pixel ratio | The browser's ratio of physical to logical pixels. The canvas is scaled by it so lines stay sharp. |
| GL emulator | The part of `app.js` (section 1) that stands in for OpenGL and GLUT calls. |
| GLUT | OpenGL Utility Toolkit. Creates the window and runs the display callback. |
| GLUT view | The canvas that shows the window output as OpenGL would draw it. |
| Graph view | The canvas that shows NDC graph paper and the vertices. |
| Hot vertex | The vertex that is highlighted by hover or by a table row. |
| Immediate mode | The OpenGL style of sending each vertex with `glBegin`, `glVertex2f` and `glEnd`. |
| Loop budget | The maximum count of loop iterations (6,000,000) before the run stops. |
| MADR | Markdown Architectural Decision Records, the ADR format used here (version 4). See [madr.github.io](https://adr.github.io/madr/). |
| NDC | Normalised device coordinates. The range is -1 to +1 on both axes, with y up and the origin at the centre. |
| Op budget | The maximum count of GL calls (2,000,000) before the run stops. |
| Preset | A built-in example program in the Preset dropdown. |
| Primitive | One GL drawing mode, such as `GL_TRIANGLES` or `GL_QUADS`. The app turns each one into points, lines or polygons. |
| RTM | Requirements traceability matrix. See [05-rtm](../05-rtm/README.md). |
| Transpile | Rewrite C++ subset code into JavaScript. See `app.js` section 2. |
| Vertex | One point sent with `glVertex2f`. It has a position and the colour and size that were set at the time. |
| Watchdog | The `__tick()` call that counts loop iterations. |

**Evidence:** `app.js` (sections 1, 2, 5, 6 and 8), `README.md`
