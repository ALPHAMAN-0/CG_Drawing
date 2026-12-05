# 5. Building block view

## Level 1: files

```mermaid
flowchart TD
    Page["index.html page shell"]
    Styles["styles.css styling"]
    App["app.js application logic"]
    Page -->|"links stylesheet"| Styles
    Page -->|"loads script at end of body"| App
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Page shell | Header, Graph, GLUT and Code tabs, canvases, editor textarea, vertex table markup | `index.html` |
| Styling | Look of the app shell, tabs, cards, table and status pills | `styles.css` |
| Application logic | Transpiler, GL emulator, renderers, vertex table, presets, UI wiring | `app.js` |

## Level 2: sections of `app.js`

`app.js` is 1015 lines in one IIFE. The sections are marked by comment headers. The diagram shows how they call each other.

```mermaid
flowchart TD
    Wiring["13 Wiring and 10 orchestration"]
    Editor["11 Editor gutter and Tab key"]
    Presets["12 Presets and PRESET PROGRAMS"]
    Runner["3 Runner runProgram"]
    Transpiler["2 Transpiler transpile"]
    Emulator["1 GL emulator GL_FUNCS"]
    Prims["5 Primitive decomposition primitives"]
    Coords["4 Coordinate mapping ndcToPx"]
    Renderers["6 Renderers renderGraph and renderGlut"]
    Table["7 Vertex table buildTable"]
    Hover["8 Hover to read onGraphMove"]
    Status["9 Status and error UI"]

    Wiring -->|"reads editor"| Editor
    Wiring -->|"loads presets"| Presets
    Presets -->|"visualize on load"| Wiring
    Wiring -->|"visualize runs code"| Runner
    Wiring -->|"shows result"| Status
    Wiring -->|"builds table"| Table
    Runner -->|"rewrites source"| Transpiler
    Runner -->|"runs with injected GL names"| Emulator
    Emulator -->|"recorded command list"| Prims
    Prims -->|"polygons and lines"| Renderers
    Coords -->|"pixel mapping"| Renderers
    Table -->|"hover sets index"| Hover
    Hover -->|"redraws graph"| Renderers
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| 1 GL emulator | `GL_FUNCS`, `GL_CONSTS`, `resetGL()`, state `G`. Records draw commands. | `app.js` section 1 |
| 2 Transpiler | `transpile()` rewrites C++ subset to JavaScript. `scanUnsupported()` finds unknown GL calls. | `app.js` section 2 |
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
| Preset programs | `wrap()` and `buildPresets()`. Tutorial, Lab Task-1, Class Task-1 and Assignment programs. | `app.js` PRESET PROGRAMS section |
