# 6. Runtime view

Four scenarios cover the main paths. Function names refer to `app.js`.

## 6.1 Visualize pasted code

The student presses Visualize or Ctrl+Enter. Auto mode calls the same path after 500 ms of no typing.

```mermaid
sequenceDiagram
    participant S as "Student"
    participant W as "Wiring and visualize"
    participant T as "transpile"
    participant E as "GL emulator"
    participant R as "Renderers and table"
    S->>W: press Visualize
    W->>T: runProgram with the source text
    T-->>W: JavaScript code
    W->>E: run code with injected gl functions
    E-->>W: command list of draw calls
    W->>R: flatten vertices and paint both views
    R-->>S: graph, GLUT view and vertex table
    W-->>S: status pill shows vertex count
```

If the C++ cannot be rewritten or parsed, `runProgram()` returns an error. The app shows the error in the error strip and keeps any shapes drawn before the error.

## 6.2 Load a preset

```mermaid
sequenceDiagram
    participant S as "Student"
    participant P as "Preset loader"
    participant W as "visualize"
    S->>P: choose a preset in the dropdown
    P->>P: find program by id in PRESETS
    P->>W: put program text in the editor and run it
    W-->>S: draw result on the Graph tab
```

On start, the page loads the `lab-trapezoid` preset in the same way.

## 6.3 Hover on the graph

```mermaid
sequenceDiagram
    participant S as "Student"
    participant H as "onGraphMove"
    participant R as "renderGraph"
    S->>H: move mouse over graph canvas
    H->>H: find nearest vertex within 8 pixels
    alt vertex found
        H->>R: set hot index and redraw
        H-->>S: chip shows number, x and y
    else no vertex
        H-->>S: chip shows the NDC position
    end
```

Hovering a row in the vertex table calls the same `setHot()` function. Then the graph highlights that vertex.

## 6.4 Runaway code is stopped

```mermaid
sequenceDiagram
    participant S as "Student"
    participant F as "run code in new Function"
    participant G as "GL call or loop tick"
    S->>F: run code with an endless loop
    loop each iteration
        F->>G: tick or GL call
    end
    G-->>F: budget exceeded throws GLError
    F-->>S: error strip shows message and partial drawing
```

The budgets are 2,000,000 GL operations (`glOpTick`) and 6,000,000 loop iterations (`__tick`, only in braced loops). See [08-crosscutting-concepts.md](08-crosscutting-concepts.md) for the limits of this guard.
