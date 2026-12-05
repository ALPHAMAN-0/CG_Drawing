# 3. Context and scope

## Business context

| Partner | Input | Output |
|---------|-------|--------|
| Student | Pasted OpenGL or GLUT C++ code, preset choice, hover and Auto settings | Graph view, GLUT view, vertex table, error or warning messages |
| Course assignments | Screenshots of both views (the student takes them) | Submission material (`README.md`, "Load a task, screenshot both views") |

The app has no user accounts, no saved work and no data export. The student copies what they need from the screen.

## Technical context

The app talks to the browser and to GitHub. It calls no external API and uses no database.

```mermaid
flowchart LR
    Student["Student in a web browser"] -->|"pastes C++ and clicks Visualize"| Page["CG_Drawing page index.html with app.js"]
    Page -->|"draws two canvases"| Canvas["Browser 2D canvas API"]
    Page -->|"reads the code from the textarea"| Student
    Pages["GitHub Pages site"] -->|"serves index.html styles.css app.js"| Student
    Dev["Developer"] -->|"pushes to main"| Repo["GitHub repository"]
    Repo -->|"runs deploy workflow"| Pages
```

| External interface | Used for | Evidence |
|--------------------|----------|----------|
| Browser 2D canvas API | Drawing both views | `app.js` section 6 |
| Browser DOM and `devicePixelRatio` | Page wiring, sharp canvases | `app.js` sections 4 and 13 |
| GitHub Pages | Public hosting of the static files | `.github/workflows/deploy.yml` |
