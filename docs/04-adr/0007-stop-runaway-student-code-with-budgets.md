---
status: accepted
date: 2026-06-30
decision-makers: project maintainers
---

# Stop runaway student code with operation and loop budgets

## Context and Problem Statement

Students paste code that may never end, for example a loop that never finishes or GL calls inside an endless loop. The code runs on the page's own thread, so an endless run would freeze the tab. How should the app stop such runs and still show what was drawn before the stop?

## Decision Drivers

* A stopped run shows a message and keeps the partial drawing (FR-10)
* No extra page, worker or library
* Quick to check by reading the code

## Considered Options

* Count GL calls and loop iterations inside the page and throw when a budget is spent
* Run the student code in a Web Worker and stop it on a timeout
* Run the student code in a sandboxed iframe and stop it on a timeout

## Decision Outcome

Chosen option: "Count GL calls and loop iterations inside the page and throw when a budget is spent", because it needs no extra page or worker, keeps the partial drawing in the same state object, and stops the common case. `glOpTick()` in `app.js` section 1 counts GL calls, with a limit of 2,000,000. The transpiler adds `__tick()` at the top of braced `for` and `while` loops (section 2, step 9), and `__tick()` counts iterations with a limit of 6,000,000 set in `runProgram()` (section 3). Either limit throws a `GLError`, which the runner shows as a message.

### Consequences

* Good, because the common runaway case stops with a message and the partial drawing stays on screen.
* Good, because no extra page, worker or library is needed.
* Bad, because loops without braces, and loops whose condition contains `)`, are not counted. A loop like that can still hang the tab. See [R-02](../02-arc42/11-risks-and-technical-debt.md) and [NFR-04](../05-rtm/README.md#non-functional-requirements).
* Bad, because the limits count work, not time. A slow but finite run can still take a long time in the browser.

### Confirmation

Read `glOpTick()` and `__tick()` in `app.js` section 1, the loop rewrite in section 2, and the budget reset in section 3. There is no automated test of the limits. [QS-04](../02-arc42/10-quality-requirements.md) describes the expected behaviour.

## Pros and Cons of the Options

### Run the student code in a Web Worker and stop it on a timeout

* Good, because a timeout can stop any loop, including unbraced ones (inferred).
* Bad, because the drawing data would need to move from the worker to the page, which is more code (inferred).

### Run the student code in a sandboxed iframe and stop it on a timeout

* Good, because it also isolates the code from the page, which the name-shadowing sandbox does not do ([R-01](../02-arc42/11-risks-and-technical-debt.md)) (inferred).
* Bad, because it adds a second page and message passing for each run (inferred).

## More Information

Added on 2026-12-06. This decision was not in the earlier set of ADRs; it is recorded from the code, and its date is the first commit that shows it. Evidence: `app.js` sections 1, 2 and 3 (`glOpTick()`, `__tick()`, the loop rewrite in `transpile()`, and the budget in `runProgram()`); `git log -S'__tick' -- app.js` first shows the watchdog in commit `1ddfb6a` (2026-06-30). The original reasoning was not recorded; points marked (inferred) are reconstructed. The risks are in [11-risks-and-technical-debt.md](../02-arc42/11-risks-and-technical-debt.md).
