# 11. Risks and technical debt

| ID | Type | Risk or debt | Evidence | Suggested mitigation |
|----|------|--------------|----------|----------------------|
| R-01 | Risk | The sandbox only shadows names. Code runs in the page origin and is not isolated. | `app.js` section 3, `SHADOWS` list | Run the student code in a sandboxed iframe or a Web Worker. Add a Content Security Policy. Only paste code you trust. |
| R-02 | Risk | Loops without braces, and loops whose condition contains `)`, get no tick. A `while (x) i++;` or `for (...sqrt(n)...) {` can hang the tab. | `app.js` section 2, step 9: the regex needs `{` after the header and no `)` in the condition | Add the tick to every loop form, or run the code in a Worker with a timeout. |
| R-03 | Risk | The transpiler uses regular expressions. C++ outside the listed subset gives a wrong result or a syntax error. | `app.js` section 2 | Keep the supported subset in the README. Add a fixture test for each rule. Consider a real C++ parser later. |
| R-04 | Debt | No automated tests. Behaviour is checked by hand only. | Repo listing: no test files, no test script | Add unit tests for `transpile()`, `primitives()` and `ndcToPx()`. |
| R-05 | Risk | The Pages workflow uploads path `.`. The comment says only four files ship, so root Markdown and the `docs` folder go public too. (inferred from the YAML) | `.github/workflows/deploy.yml` lines 40 to 45 | Upload a folder that holds only the site files, or update the comment to match what is published. |
| R-06 | Debt | `app.js` is one file of 1015 lines. Sections are comments, not modules. | `app.js`, `ARCHITECTURE.md` section 6 | Split into ES modules when the next feature adds size. No bundler is needed for ES modules. |
| R-07 | Debt | Four NUL bytes sit in `app.js` at the string placeholders in `transpile()`. Some editors and tools refuse the file. | `app.js` lines 165 and 225 | Replace the NUL marker with a plain-text marker that cannot appear in code. |
| R-08 | Debt | `G.logs` is filled by `__log()` but never shown. | `app.js` lines 55, 75 and 76 | Show the log in the UI, or remove `__log` from the injected names. |
| R-09 | Risk | `buildTable()` uses `innerHTML`. Safe today, because only numbers and fixed names go in. | `app.js` line 500 | Build the cells with `textContent`, or escape any value that is added later. |
| R-10 | Debt | The README live-demo link is a placeholder. | `README.md` "Live demo" | Put the real Pages URL in the README after the first deploy. |
| R-11 | Debt | The UI has no saved state. Long code is lost on reload. | `app.js` section 13, `index.html` textarea | Save the editor text in `localStorage` if students need it. (optional) |
