# 6. Runtime view

Four scenarios cover the main paths. Function names refer to `app.js`. The component names match [C4 Level 3](../03-c4-model/03-component.md).

## 6.1 Visualize pasted code

The student presses Visualize or Ctrl+Enter. Auto mode calls the same path 500 ms after the last keystroke.

```mermaid
sequenceDiagram
    participant S as "Student"
    participant U as "UI Controller"
    participant T as "Transpiler"
    participant E as "GL Emulator"
    participant R as "Renderers and Vertex Table"
    S->>U: press Visualize
    U->>T: transpile the source text
    T-->>U: JavaScript code
    U->>E: run code with injected GL functions
    E-->>U: command list of draw calls
    U->>R: flatten vertices and paint both views
    R-->>S: graph, GLUT view and vertex table
    U-->>S: status pill shows vertex count
```

If the C++ cannot be rewritten or parsed, `runProgram()` returns an error. The app shows the error in the error strip and keeps any shapes drawn before the error.

## 6.2 Load a preset

```mermaid
sequenceDiagram
    participant S as "Student"
    participant P as "Presets"
    participant U as "UI Controller"
    S->>P: choose a preset in the dropdown
    P->>P: find program by id in PRESETS
    P->>U: put program text in the editor and run it
    U-->>S: draw result on the Graph tab
```

On start, the page loads the `lab-trapezoid` preset in the same way.

## 6.3 Hover on the graph

```mermaid
sequenceDiagram
    participant S as "Student"
    participant H as "Hover Reader"
    participant R as "Renderers"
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
    participant F as "Runner"
    participant G as "GL Emulator"
    S->>F: run code with an endless loop
    loop each iteration
        F->>G: tick or GL call
    end
    G-->>F: budget exceeded throws GLError
    F-->>S: error strip shows message and partial drawing
```

The budgets are 2,000,000 GL operations (`glOpTick`) and 6,000,000 loop iterations (`__tick`, only in braced loops). The decision is in [ADR-0007](../04-adr/0007-stop-runaway-student-code-with-budgets.md). The limits of this guard are in [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md).

**Evidence:** `app.js` (sections 1, 2, 3, 8, 10 and 12), `index.html`
