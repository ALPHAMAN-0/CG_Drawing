# 8. Crosscutting concepts

These concepts apply across several sections of `app.js`. Each one says how it works and where the code is.

## Input handling and transpiling

`transpile()` in `app.js` section 2 uses regular expressions, not a C++ parser. It works in this order:

1. Hide string literals so comment stripping does not change them.
2. Remove block and line comments, preprocessor lines and `using namespace` lines.
3. Remove `f`, `F`, `l` and `L` suffixes on numbers, but not on names such as `glVertex2f`.
4. Remove function prototypes and turn function definitions into JavaScript functions.
5. Turn array and local declarations into `let`.
6. Map C math names (`sin`, `sqrt`, `M_PI`) to `Math`.
7. Add a tick call at the top of braced `for` and `while` loops.
8. Restore strings and add the call to `main`, or to `initGL` and `display`.

Limits of this approach are listed in [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md).

## Sandbox for user code

`runProgram()` in `app.js` section 3 builds the code with `new Function`. The GL functions, the constants, `__tick` and `__log` are passed in as parameters. Browser globals such as `window`, `document`, `fetch`, `XMLHttpRequest` and `localStorage` are passed in as `undefined`. The sandbox body uses `'use strict'`.

This is name shadowing, not isolation. The code still runs in the page's origin. Built-in object constructors can still reach the page (inferred). Treat the sandbox as a guard against accidents in a student's own code, not as a security boundary. The risk is listed as [R-01](11-risks-and-technical-debt.md).

## Budgets against runaway code

Two counters stop endless runs. `glOpTick()` counts GL calls and throws after 2,000,000. `__tick()` counts iterations of braced loops and throws after 6,000,000. Both throw a `GLError`, which the runner shows as a message. The decision is in [ADR-0007](../04-adr/0007-stop-runaway-student-code-with-budgets.md).

## Error handling

| Kind | Where | What the student sees |
|------|-------|-----------------------|
| Transpile failure | `runProgram()` | `Could not transpile` message in the error strip |
| Syntax error after transpiling | `runProgram()` | `Syntax error after transpiling` message with the parser text |
| Unknown identifier | `friendlyRuntime()` | `Unsupported or undefined` message with the list of supported `gl` names |
| Budget exceeded | `glOpTick()`, `__tick()` | Stopped with a `GLError` message |
| Unknown GL or GLUT call that does not crash | `scanUnsupported()` | Status `Ran with warnings`, names of ignored calls |
| Other runtime errors | `friendlyRuntime()` | `Runtime error` message and the partial drawing |

The error strip uses three states: `is-error`, `is-warn` and `is-clean` (`app.js` section 9).

## Logging

Student code can call `__log`, which pushes text into `G.logs`. Nothing displays `G.logs`. The app has no console logging and no analytics (observed in `app.js`).

## State and persistence

- All GL state lives in the in-memory object `G`. `resetGL()` creates it for each run.
- The editor text lives in the textarea. Nothing is saved. A reload loses the text and reloads the `lab-trapezoid` preset.
- The app does not use `localStorage`, `sessionStorage`, cookies or a server.

## Input values

GL functions coerce their arguments with `Number()`. Zero or missing values fall back to 1 for sizes, for example `glPointSize` (`app.js` section 1).

## Rendering and display

- `setupCanvas()` sets the canvas to the device pixel ratio, so lines look sharp on high-density screens (`app.js` section 4).
- The graph uses half-pixel offsets for gridlines and axes so they render crisp (`app.js` section 6).
- The GLUT view shows a note when the window is not square, because OpenGL stretches the shape without `gluOrtho2D` (`index.html`, `aspectNote`).

## Accessibility

The status pill and the error strip use `role="status"` and `role="alert"`. The tabs use `role="tab"` and `aria-selected`. The editor has an `aria-label` (`index.html`). See [NFR-08](../05-rtm/README.md#non-functional-requirements).

## Output escaping

`buildTable()` writes rows with `innerHTML`. The values are numbers, fixed primitive names and colour strings built from numbers, so no user text reaches it today. Any future change that puts user text into this template must escape it. The risk is [R-09](11-risks-and-technical-debt.md).

## Internationalisation

Not applicable: the UI and the comments are in English only. No translation library is used.

## Authentication and authorisation

Not applicable: the app has no users, accounts or protected data.

## Testing

Not applicable for this section: the repo has no automated test suite (see [10-quality-requirements.md](10-quality-requirements.md)).

**Evidence:** `app.js` (sections 1 to 4, 6, 9), `index.html`, `ARCHITECTURE.md` section 6
