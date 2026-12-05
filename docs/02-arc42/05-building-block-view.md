# 5. Building block view

The app has three files that the browser loads. Most of the logic is in one of them, `app.js`, in numbered sections. The C4 diagrams for the same blocks are in [C4 Level 2](../03-c4-model/02-container.md) and [C4 Level 3](../03-c4-model/03-component.md).

## Level 1: whitebox of the whole system

The system is three static files. `index.html` loads the other two.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Page Shell | Header, Graph, GLUT and Code tabs, canvases, editor textarea, vertex table markup | `index.html` |
| Styles | Look of the app shell, tabs, cards, table and status pills | `styles.css` |
| Application script | Transpiler, GL emulator, renderers, vertex table, presets, UI wiring | `app.js` |

Relations: the Page Shell links the stylesheet in `<head>` and loads the script at the end of `<body>`.

## Level 2: sections of `app.js`

`app.js` is 1015 lines in one IIFE. The sections are marked by comment headers. The component view for these blocks is in [C4 Level 3](../03-c4-model/03-component.md).

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| 1 GL emulator | `GL_FUNCS`, `GL_CONSTS`, `resetGL()`, state `G`. Records draw commands. | `app.js` section 1 |
| 2 Transpiler | `transpile()` rewrites the C++ subset to JavaScript. `scanUnsupported()` finds unknown GL calls. | `app.js` section 2 |
| 3 Runner | `runProgram()` runs the code in `new Function`. `friendlyRuntime()` turns errors into messages. | `app.js` section 3 |
| 4 Coordinate mapping | `ndcToPx()` and `setupCanvas()` map NDC to canvas pixels. | `app.js` section 4 |
| 5 Primitive decomposition | `primitives()` splits each GL draw into points, lines and polygons. `flatten()` numbers the vertices. | `app.js` section 5 |
| 6 Renderers | `renderGraph()` and `renderGlut()` paint both canvases. `drawArrow()` draws axis arrows. | `app.js` section 6 |
| 7 Vertex table | `buildTable()` fills the table. `setHot()` highlights a vertex. | `app.js` section 7 |
| 8 Hover to read | `onGraphMove()` snaps to a vertex within 8 px and shows a chip. | `app.js` section 8 |
| 9 Status and error UI | `setStatus()` and `setError()` update the status pill and the error strip. Tab switching is also here. | `app.js` section 9 |
| 10 Orchestration | `visualize()`, `scheduleAuto()`, `resetAll()`. | `app.js` section 10 |
| 11 Editor | `updateGutter()` for line numbers, `onTab()` inserts two spaces. | `app.js` section 11 |
| 12 Presets | `populatePresets()` and `loadPreset()`. | `app.js` section 12 |
| 13 Wiring | Event listeners and initial paint. Loads the `lab-trapezoid` preset on start. | `app.js` section 13 |
| Preset programs | `wrap()` and `buildPresets()`. Tutorial, Lab Task-1, Class Task-1 and Assignment programs. | `app.js`, PRESET PROGRAMS section |

## Important interfaces between blocks

- **Editor to runner:** `visualize()` passes the editor text to `runProgram()`, which returns `{ ok, error, warnings, partial }`.
- **Runner to emulator:** the transpiled code gets the GL functions, the constants, `__tick`, `__log` and the shadowed browser names as parameters of `new Function`.
- **Emulator to renderers:** `G.commandList` is the only data shared between the emulator and the views. `flatten()` and `primitives()` read it.
- **Table and graph:** both read `currentVerts`; `hotIndex` links them.

**Evidence:** `index.html`, `styles.css`, `app.js` (section headers, lines 33 to 1015), `ARCHITECTURE.md` section 2
