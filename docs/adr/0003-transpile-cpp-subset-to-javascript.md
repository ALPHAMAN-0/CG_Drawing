# ADR-0003: Transpile a C++ subset to JavaScript and run it in the browser

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Students paste real OpenGL and GLUT C++ code. The tool must run it and show its vertices. The app has no server, so it cannot compile C++ remotely. A browser cannot run a C++ compiler without a large toolchain. The supported code is small: a `display` function, a `main` that calls GLUT, and a few GL calls.

## Decision
We rewrite the supported C++ subset to JavaScript with regular expressions (`transpile()` in `app.js` section 2). We run the result with `new Function`, passing in the emulated GL functions as parameters.

## Alternatives Considered
### Alternative 1: Compile the C++ to WebAssembly (for example with Emscripten)
- **Pros**: Runs real C++. Behaviour is closer to a native build.
- **Cons**: Needs a large toolchain and a binary download. Real GLUT needs a GL context that the browser does not give in this form (inferred).
- **Why not**: (inferred) The repo has no build or toolchain, and the README says "no install".

### Alternative 2: Run the code on a server
- **Pros**: Could use a real compiler and real GL.
- **Cons**: Needs hosting, security work and a running server.
- **Why not**: The README says "no server" (inferred from "Everything runs in your browser").

### Alternative 3: A real C++ parser in JavaScript
- **Pros**: More correct than regular expressions.
- **Cons**: Large effort for a small subset.
- **Why not**: (inferred) The subset is small and the rules are short. The code uses regular expressions for it.

## Consequences
### Positive
- No toolchain. The code runs in the page.
- Students see the vertices immediately.

### Negative
- Only the listed subset works. Other C++ gives a syntax error or a wrong result.
- Regular expressions are hard to change without breaking another rule.

### Risks
- Student code runs in the page origin with only name shadowing as a guard. See [R-01](../architecture/11-risks-and-technical-debt.md).
- Braced loops are guarded, but some loop forms are not. See [R-02](../architecture/11-risks-and-technical-debt.md).
