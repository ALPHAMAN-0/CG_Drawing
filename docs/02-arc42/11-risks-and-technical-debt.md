# 11. Risks and technical debt

Highest priority first. Each item is taken from the code, the history or the workflow. Nothing here is a security audit.

| ID | Type | Risk or debt | Evidence | Suggested mitigation |
|----|------|--------------|----------|----------------------|
| R-01 | Risk | The sandbox only shadows names. Code runs in the page origin and is not isolated. | `app.js` section 3, `SHADOWS` list | Run the student code in a sandboxed iframe or a Web Worker. Add a Content Security Policy. Only paste code you trust. |
| R-02 | Risk | Loops without braces, and loops whose condition contains `)`, get no tick. A `while (x) i++;` or a `for (...sqrt(n)...) {` can hang the tab. | `app.js` section 2, step 9: the regex needs `{` after the header and no `)` in the condition | Add the tick to every loop form, or run the code in a Worker with a timeout. |
| R-03 | Risk | The transpiler uses regular expressions. C++ outside the listed subset gives a wrong result or a syntax error. | `app.js` section 2 | Keep the supported subset in the README. Add a fixture test for each rule. Consider a real C++ parser later. |
| R-04 | Debt | No automated tests. Behaviour is checked by hand only. | Repo file list: no test files, no test script | Add unit tests for `transpile()`, `primitives()` and `ndcToPx()`. |
| R-05 | Risk | The Pages workflow uploads path `.`. Root Markdown, the `.github` folder and the `docs` folder are published with the site. The workflow comment says `.github` is excluded, which is not what the path does (inferred from the YAML). | `.github/workflows/deploy.yml`, "Upload static site artifact" step | Upload a folder that holds only the site files, or fix the comment and decide whether `docs/` should be public. |
| R-06 | Debt | `app.js` is one file of 1015 lines. Sections are comments, not modules. | `app.js`, `ARCHITECTURE.md` section 6 | Split into ES modules when the next feature adds size. No bundler is needed for ES modules. |
| R-07 | Debt | Four NUL bytes sit in `app.js`. Some editors and tools refuse the file, and the edit tools in this environment refuse it too. | `app.js` (byte count checked in this review) | Replace the NUL marker in `transpile()` with a plain-text marker that cannot appear in code. |
| R-08 | Debt | `G.logs` is filled by `__log()` but never shown. | `app.js` lines 55, 75 and 76 | Show the log in the UI, or remove `__log` from the injected names. |
| R-09 | Risk | `buildTable()` uses `innerHTML`. Safe today, because only numbers and fixed names go in. | `app.js` line 500 | Build the cells with `textContent`, or escape any value that is added later. |
| R-10 | Debt | The README live-demo link is a placeholder. The real Pages URL is not in the repo. | `README.md`, "Live demo" | Put the real Pages URL in the README after the first deploy. |
| R-11 | Debt | The UI has no saved state. Long code is lost on reload. | `app.js` section 13, `index.html` textarea | Save the editor text in `localStorage` if students need it (optional). |
| R-12 | Risk | Commit `b6991eb` (2026-11-01, message "fix: remove injected malware") deleted editor task files and a `public/fonts` folder from the tree. The current tree has neither. The files read in this review (`app.js`, `index.html`, `styles.css`) contain no network calls, no `eval` and no external script or style URL. This is a read, not a security audit. | `git show --stat b6991eb`; `app.js`, `index.html`, `styles.css` | Check the history before any new contributor runs code from the repo. Re-scan `app.js` and `index.html` after each change. |
| R-13 | Debt | Two sets of notes overlap: the root `ARCHITECTURE.md`, `CLAUDE.md`, component notes and `Instruction.md` describe the same parts as this set. Each change needs two edits. | Repo root files | Keep one source. Link the root notes to these pages, or fold them in. |

**Evidence:** `app.js`, `index.html`, `styles.css`, `.github/workflows/deploy.yml`, `README.md`, git history (`git log`)
