# 3. Context and scope

The system is one web page. It runs entirely in the student's browser. The only other parties are the GitHub hosting that serves the files, and the maintainer who pushes changes.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Student | Pasted OpenGL or GLUT C++ code, the preset choice, the Auto setting, mouse hover over the graph or table | Graph view, GLUT view, vertex table, status and error or warning messages |
| Course assignments | Screenshots of both views (taken by the student, outside the app) | Nothing. The student uses the screen output as submission material (`README.md`, "Presets") |
| Maintainer | Source changes pushed to `main` | The site is published again by GitHub Pages |

The app has no user accounts, no saved work and no data export. The student copies what they need from the screen.

## Technical context

The app calls no external API and uses no database. The browser APIs it uses are the DOM, the 2D canvas and `devicePixelRatio`. GitHub Pages serves the static files.

| External interface | Used for | Evidence |
|--------------------|----------|----------|
| Browser 2D canvas API | Drawing both views | `app.js` section 6 |
| Browser DOM and `devicePixelRatio` | Page wiring, sharp canvases | `app.js` sections 4 and 13 |
| GitHub Pages | Public HTTPS hosting of the static files | `.github/workflows/deploy.yml` |
| GitHub Actions | Runs the deploy workflow on push to `main` | `.github/workflows/deploy.yml` |

Environment variables: none. Endpoints, keys and tokens are not used by the app.

## Diagram

The system context diagram is [C4 Level 1: System Context](../03-c4-model/01-system-context.md). The container view is [C4 Level 2: Container](../03-c4-model/02-container.md).

## Scope

- **Inside the system:** the three static files (`index.html`, `styles.css`, `app.js`); the transpiler, GL emulator, renderers, vertex table and presets; the deploy workflow that publishes the files.
- **Outside the system:** the C++ compiler and the OpenGL and GLUT libraries (not used; the app emulates a subset); the student's own screenshots; GitHub and its Pages hosting (external, not owned by the repo).

**Evidence:** `app.js`, `index.html`, `README.md`, `.github/workflows/deploy.yml`
