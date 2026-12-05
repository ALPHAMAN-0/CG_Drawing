# C4 Level 3: Component, Web App

This diagram zooms into the Web App. Its parts are the page shell and styles, and the numbered sections of `app.js`. It is for developers. The Web App is the only container with a meaningful internal structure, so there is one section for it.

## Web App

```mermaid
flowchart TB
    student(["<b>Student</b><br/>[Person]"])
    canvas["<b>Browser Canvas 2D API</b><br/>[External System]"]
    subgraph webBoundary ["Web App [Container: HTML5, CSS3, ES6 JavaScript]"]
        shell["<b>Page Shell</b><br/>[Component: HTML5]<br/>Tabs, canvases, editor and vertex table markup"]
        styles["<b>Styles</b><br/>[Component: CSS3]<br/>Look of the shell, tabs, cards and table"]
        ui["<b>UI Controller</b><br/>[Component: JavaScript]<br/>Wiring, status pill, error strip, editor gutter, Visualize, Auto and Reset"]
        presets["<b>Presets</b><br/>[Component: JavaScript]<br/>Built-in example programs for the Preset dropdown"]
        runner["<b>Runner</b><br/>[Component: JavaScript]<br/>Runs the transpiled code in new Function and maps errors to messages"]
        transpiler["<b>Transpiler</b><br/>[Component: JavaScript regex]<br/>Rewrites the supported C++ subset to JavaScript and finds unknown calls"]
        emulator["<b>GL Emulator</b><br/>[Component: JavaScript]<br/>Stands in for GL and GLUT calls and records draw commands and budgets"]
        coords["<b>Coordinate Mapping</b><br/>[Component: JavaScript]<br/>Maps NDC to canvas pixels for both views"]
        prims["<b>Primitive Decomposition</b><br/>[Component: JavaScript]<br/>Splits each draw into points, lines and polygons"]
        renderers["<b>Renderers</b><br/>[Component: JavaScript]<br/>Paints the graph and the GLUT view"]
        table["<b>Vertex Table</b><br/>[Component: JavaScript]<br/>Builds the table rows and highlights a vertex"]
        hover["<b>Hover Reader</b><br/>[Component: JavaScript]<br/>Finds the nearest vertex within 8 pixels and shows a chip"]
    end

    student -->|"Loads the page with<br/>[HTTPS]"| shell
    shell -->|"Links the stylesheet and loads app.js at end of body"| styles
    shell -->|"Forwards clicks, typing and hover to"| ui
    ui -->|"Loads the selected example into the editor"| presets
    ui -->|"Runs the editor text with"| runner
    runner -->|"Rewrites the source using"| transpiler
    runner -->|"Runs the code with injected GL names on"| emulator
    ui -->|"Flattens the recorded calls and asks for drawing"| prims
    prims -->|"Passes polygons, lines and points to"| renderers
    renderers -->|"Maps every point with"| coords
    renderers -->|"Paints using<br/>[Canvas 2D calls]"| canvas
    ui -->|"Fills the table with"| table
    table -->|"Highlights a vertex on the graph through"| renderers
    hover -->|"Sets the hot vertex and redraws through"| renderers
    shell -->|"Sends pointer moves over the graph to"| hover

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class student c4person
    class canvas c4external
    class shell,styles,ui,presets,runner,transpiler,emulator,coords,prims,renderers,table,hover c4component
    style webBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Page Shell | Component | HTML5 | Tabs, canvases, editor and vertex table markup. Loads `app.js` at the end of `<body>` | `index.html` |
| Styles | Component | CSS3 | Look of the shell, tabs, cards, table and status pills | `styles.css` |
| UI Controller | Component | JavaScript | DOM wiring, status pill, error strip, editor gutter, Visualize, Auto and Reset (`app.js` sections 9, 10, 11, 13) | `app.js` |
| Presets | Component | JavaScript | Builds the example programs and loads them (`app.js` section 12, PRESET PROGRAMS) | `app.js` |
| Runner | Component | JavaScript | Runs the code in `new Function`, maps errors to messages (`app.js` section 3) | `app.js` |
| Transpiler | Component | JavaScript regex | Rewrites the C++ subset and finds unknown GL calls (`app.js` section 2) | `app.js` |
| GL Emulator | Component | JavaScript | Stands in for GL and GLUT calls, records draws, enforces budgets (`app.js` section 1) | `app.js` |
| Coordinate Mapping | Component | JavaScript | `ndcToPx()` and `setupCanvas()` (`app.js` section 4) | `app.js` |
| Primitive Decomposition | Component | JavaScript | `primitives()` and `flatten()` (`app.js` section 5) | `app.js` |
| Renderers | Component | JavaScript | `renderGraph()`, `renderGlut()`, `drawArrow()` (`app.js` section 6) | `app.js` |
| Vertex Table | Component | JavaScript | `buildTable()` and `setHot()` (`app.js` section 7) | `app.js` |
| Hover Reader | Component | JavaScript | `onGraphMove()` and the coordinate chip (`app.js` section 8) | `app.js` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Page Shell | Styles | Links the stylesheet | `<link>` tag |
| Page Shell | UI Controller | Loads the script and forwards DOM events | `<script>` tag, DOM events |
| UI Controller | Presets | Loads the chosen example into the editor | Function call |
| UI Controller | Runner | Runs the editor text | `runProgram()` |
| Runner | Transpiler | Rewrites the source | `transpile()` |
| Runner | GL Emulator | Runs the code with injected GL names | `new Function` parameters |
| UI Controller | Primitive Decomposition | Flattens the recorded calls | `flatten()` |
| Primitive Decomposition | Renderers | Passes the split shapes | `primitives()` |
| Renderers | Coordinate Mapping | Maps each point to pixels | `ndcToPx()` |
| Renderers | Browser Canvas 2D API | Paints both views | Canvas 2D calls |
| UI Controller | Vertex Table | Builds the rows | `buildTable()` |
| Vertex Table | Renderers | Highlights a row's vertex on the graph | `setHot()` |
| Hover Reader | Renderers | Redraws the graph with the hot vertex | `renderGraph()` |

Hover events come from the Page Shell's graph canvas to the Hover Reader. The Hover Reader does not own any state; it writes `hotIndex`, which the table and the renderers read.

**Evidence:** `index.html`, `styles.css`, `app.js` (sections 1 to 13 and PRESET PROGRAMS), `ARCHITECTURE.md` section 4

## Level 3 for other containers

Not applicable: the app has one container, so the Web App is the only container with components.
