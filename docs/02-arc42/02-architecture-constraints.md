# 2. Architecture constraints

The constraints below come from the README, the architecture note and the code. They limit the design choices in the rest of the architecture.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Plain HTML5, CSS3 and ES6 JavaScript. No framework. | `ARCHITECTURE.md` section 1; [ADR-0002](../04-adr/0002-plain-web-stack-no-build.md) |
| No build step, no npm, no package manifest. The repo has no `package.json`, and none appears in its history. | `README.md` ("Run locally"); `ARCHITECTURE.md` section 1; `git log --all -- package.json` is empty |
| Drawing uses the browser 2D canvas context. | `ARCHITECTURE.md` section 1; `app.js` section 6 |
| All work runs in the browser. There is no server-side part. | `README.md` ("How it works") |
| The site is static. It is published with GitHub Pages. A free account needs a public repo. | `README.md` ("Deployment"); `.github/workflows/deploy.yml` |
| Only the GL and GLUT subset listed in the README is emulated. | `README.md` ("Supported GL / GLUT subset"); `app.js` section 1 |
| No environment variables are read. The app needs no configuration. | `app.js` (no `process.env` or similar); `index.html` |

## Organisational constraints

- The tool was built for a university computer graphics course (`README.md`, "Credits").
- Not applicable: the repo records no team, budget, schedule or review process.

## Conventions

- All of `app.js` is one IIFE with `'use strict'` (`app.js` lines 9 and 10).
- The helper `$` looks up DOM elements by id (`app.js` line 13).
- Colours are stored internally as integers from 0 to 255. `glColor3f` scales its values by 255 (`app.js` section 1).
- Module boundaries are numbered comment sections, not files (`app.js` headers; [ADR-0006](../04-adr/0006-single-file-app-with-comment-sections.md)).
- `index.html` loads `app.js` with one script tag at the end of the body. There is no bundler (`index.html`).
- All styling lives in `styles.css`, linked from the `<head>` of `index.html`.
- Commits go straight to `main` in this repo. Documentation changes ship in the same commit as the code change they describe (inferred from the commit history; see [Docs as Code](../01-docs-as-code/README.md)).

**Evidence:** `README.md`, `ARCHITECTURE.md`, `app.js`, `index.html`, `styles.css`, `.github/workflows/deploy.yml`
