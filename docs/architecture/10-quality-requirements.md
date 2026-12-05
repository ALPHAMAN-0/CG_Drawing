# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Q["Quality of CG_Drawing"]
    Q --> F["Fidelity"]
    Q --> U["Usability"]
    Q --> R["Robustness"]
    Q --> D["Deployability"]
    Q --> M["Maintainability"]
    F --> F1["Coordinates match OpenGL y-up NDC"]
    U --> U1["Results on Visualize or after typing"]
    U --> U2["Hover links graph and table"]
    R --> R1["Unsupported calls warn"]
    R --> R2["Runaway code stops"]
    D --> D1["No build step"]
    D --> D2["Push to main deploys"]
    M --> M1["Changes are easy to find"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Evidence |
|----|---------|----------|---------|----------|
| QS-01 | Fidelity | The code calls `glVertex2f(0.5f, 0.5f)` on the default 560 by 560 graph. | The dot sits at pixel `(420, 140)` in the graph canvas, from `ndcToPx()`. | `app.js` section 4 and `renderGraph()` |
| QS-02 | Usability | The student edits code with Auto on and stops typing. | The program runs 500 ms after the last keystroke. | `app.js` section 10 |
| QS-03 | Usability | The student hovers near a drawn vertex. | The vertex is chosen when it is within 8 logical pixels. | `app.js` section 8 |
| QS-04 | Robustness | The student runs a loop that never ends. | Stops after 2,000,000 GL operations or 6,000,000 loop iterations in braced loops. | `app.js` sections 1, 2 and 3 |
| QS-05 | Robustness | The student calls a GL function the app does not implement. | The app runs the rest of the code and lists the ignored names. | `app.js` sections 2 and 9 |
| QS-06 | Deployability | A developer pushes to `main`. | The deploy workflow publishes the site. Not measured in this review. | `.github/workflows/deploy.yml` |
| QS-07 | Maintainability | A developer wants to test the transpiler. | Not measured: the repo has no test files. TODO: add tests for `transpile()` and `primitives()`. | Repo listing |

Performance targets (frame time, maximum vertex count for smooth drawing) are not stated in the repo. TODO: decide and record them if they matter.
