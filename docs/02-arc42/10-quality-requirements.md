# 10. Quality requirements

The quality goals in [§1](01-introduction-and-goals.md) are made concrete here as scenarios. Each scenario names the NFR it supports in the [RTM](../05-rtm/README.md#non-functional-requirements).

## Quality tree

```mermaid
flowchart TD
    Q["Quality of the Coordinate Visualizer"]
    Q --> F["Functional suitability"]
    Q --> U["Usability"]
    Q --> R["Reliability"]
    Q --> P["Portability"]
    Q --> A["Accessibility"]
    Q --> M["Maintainability"]
    F --> F1["Coordinates match OpenGL y-up NDC (QS-01)"]
    U --> U1["Results on Visualize or after typing (QS-02)"]
    U --> U2["Hover links graph and table (QS-03)"]
    R --> R1["Unsupported calls warn (QS-05)"]
    R --> R2["Runaway code stops (QS-04)"]
    P --> P1["No build step (QS-06)"]
    P --> P2["Push to main deploys (QS-06)"]
    A --> A1["Status and errors are announced (QS-08)"]
    M --> M1["Tests for transpiler and primitives (QS-07)"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Functional suitability | The code calls `glVertex2f(0.5f, 0.5f)` on the default 560 by 560 graph. | The dot sits at pixel (420, 140) in the graph canvas, from `ndcToPx()` (`app.js` section 4, `renderGraph()`). | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-02 | Usability | The student edits code with Auto on and stops typing. | The program runs 500 ms after the last keystroke (`app.js` section 10). | NFR-07 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-03 | Usability | The student hovers near a drawn vertex. | The vertex is chosen when it is within 8 logical pixels (`app.js` section 8). | NFR-07 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-04 | Reliability | The student runs a loop that never ends. | Stops after 2,000,000 GL operations or 6,000,000 loop iterations in braced loops (`app.js` sections 1, 2 and 3). | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-05 | Reliability | The student calls a GL function the app does not implement. | The app runs the rest of the code and lists the ignored names (`app.js` sections 2 and 9). | FR-12 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-06 | Portability and deployability | A developer pushes to `main`. | The deploy workflow publishes the site. Not measured in this review (`.github/workflows/deploy.yml`). | NFR-01, NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-07 | Maintainability | A developer wants to test the transpiler. | Not measured: the repo has no test files. Open item: add tests for `transpile()` and `primitives()`. | None (no RTM row for maintainability) |
| QS-08 | Accessibility | A screen reader user runs the app and gets a status or error message. | The status pill is a `status` region and the error strip is an `alert` region (`index.html`). Contrast and keyboard flow are not measured. | NFR-08 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

Performance targets (frame time, maximum vertex count for smooth drawing) are not stated in the repo. Open item: decide and record them if they matter.

**Evidence:** `app.js`, `index.html`, `.github/workflows/deploy.yml`, repository file list (no test files)
