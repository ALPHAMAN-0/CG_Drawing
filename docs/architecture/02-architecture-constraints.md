# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| Plain HTML5, CSS3 and ES6 JavaScript. No framework. | `ARCHITECTURE.md` section 1 |
| No build step, no npm, no package manifest. | `README.md` ("Run locally"), `ARCHITECTURE.md` section 1 |
| Drawing uses the browser 2D canvas context. | `ARCHITECTURE.md` section 1, `app.js` section 6 |
| All work runs in the browser. There is no server-side part. | `README.md` ("How it works") |
| The site is static. It is published with GitHub Pages. A free account needs a public repo. | `README.md` ("Deployment"), `.github/workflows/deploy.yml` |
| Only the GL and GLUT subset listed in the README is emulated. | `README.md` ("Supported GL / GLUT subset"), `app.js` section 1 |

## Organisational constraints

- The tool was built for a university computer graphics course. (`README.md`, "Credits")
- Not applicable: the repo records no team, budget, schedule or review process.

## Conventions

- All of `app.js` is one IIFE with `'use strict'`. (`app.js` lines 9 and 10)
- The helper `$` looks up DOM elements by id. (`app.js` line 13)
- Colours are stored internally as integers from 0 to 255. `glColor3f` scales its values by 255. (`app.js` section 1)
- Module boundaries are numbered comment sections, not files. (`app.js` headers, `ARCHITECTURE.md` section 6)
- `index.html` loads `app.js` with one script tag at the end of the body. There is no bundler. (`index.html`)
- All styling lives in `styles.css`. (`index.html` `<link>` tag)
