---
status: accepted
date: 2026-06-30
decision-makers: project maintainers
---

# Transpile a C++ subset to JavaScript and run it in the browser

## Context and Problem Statement

Students paste real OpenGL and GLUT C++ code. The tool must run it and show its vertices. The app has no server, so it cannot compile C++ remotely, and a browser cannot run a C++ compiler without a large toolchain. The supported code is small: a `display` function, a `main` that calls GLUT, and a few GL calls. How can the app run that code in the page?

## Decision Drivers

* No server and no toolchain
* Students see the vertices immediately
* The subset is small and its rules are short

## Considered Options

* Rewrite the supported C++ subset to JavaScript with regular expressions, then run it with `new Function`
* Compile the C++ to WebAssembly (for example with Emscripten)
* Run the code on a server
* A real C++ parser in JavaScript

## Decision Outcome

Chosen option: "Rewrite the supported C++ subset to JavaScript with regular expressions", because it needs no toolchain, runs in the page, and matches the small subset. `transpile()` in `app.js` section 2 does the rewrite, and `runProgram()` in section 3 runs the result with `new Function`, passing the emulated GL functions in as parameters.

### Consequences

* Good, because there is no toolchain and the code runs in the page.
* Good, because students see the vertices immediately.
* Bad, because only the listed subset works. Other C++ gives a syntax error or a wrong result.
* Bad, because regular expressions are hard to change without breaking another rule.
* Bad, because student code runs in the page origin with only name shadowing as a guard. See [R-01](../02-arc42/11-risks-and-technical-debt.md).

### Confirmation

`runProgram()` in `app.js` is the only place that builds the function (`new Function(...INJECT_NAMES, ...)`). Changes to the transpiler are checked by reading the presets in `buildPresets()`, because the repo has no tests (see [R-04](../02-arc42/11-risks-and-technical-debt.md)).

## Pros and Cons of the Options

### Compile the C++ to WebAssembly (for example with Emscripten)

* Good, because it runs real C++, closer to a native build.
* Bad, because it needs a large toolchain and a binary download (inferred).
* Bad, because real GLUT needs a GL context that the browser does not give in this form (inferred).

### Run the code on a server

* Good, because it could use a real compiler and real GL.
* Bad, because it needs hosting, security work and a running server. The README says there is no server (inferred from "Everything runs in your browser").

### A real C++ parser in JavaScript

* Good, because it is more correct than regular expressions.
* Bad, because it is a large effort for a small subset (inferred). The code uses regular expressions for the subset.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `app.js` sections 2 and 3 (`transpile()`, `runProgram()`), `README.md` ("How it works"), `git log --diff-filter=A -- app.js` (first added 2026-06-30). The original reasoning was not recorded; points marked (inferred) are reconstructed.
