# C4 Level 2: Container, Coordinate Visualizer

This diagram zooms into the Coordinate Visualizer. It has one container, the Web App, which runs in the student's browser. It shows the browser canvas it draws on and the hosting that serves it. It is for technical people.

```mermaid
flowchart TB
    student(["<b>Student</b><br/>[Person]"])
    maintainer(["<b>Maintainer</b><br/>[Person]"])
    subgraph boundary ["Coordinate Visualizer [Software System]"]
        web["<b>Web App</b><br/>[Container: HTML5, CSS3, ES6 JavaScript]<br/>Transpiles, runs and draws the student's code in the browser"]
    end
    canvas["<b>Browser Canvas 2D API</b><br/>[External System: browser]<br/>Draws the graph and the GLUT view"]
    pages["<b>GitHub Pages</b><br/>[External System]<br/>Serves the static files over HTTPS"]
    actions["<b>GitHub Actions</b><br/>[External System]<br/>Runs the deploy workflow"]

    student -->|"Pastes code and reads the views using<br/>[HTTPS]"| web
    pages -->|"Serves index.html, styles.css and app.js using<br/>[HTTPS]"| web
    web -->|"Draws both views using<br/>[Canvas 2D calls]"| canvas
    maintainer -->|"Pushes to main, which starts<br/>[git]"| actions
    actions -->|"Publishes the repo root using<br/>[deploy-pages]"| pages

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class student,maintainer c4person
    class web c4container
    class canvas,pages,actions c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Student | Person | Browser | Pastes code and reads the views |
| Maintainer | Person | git | Pushes changes to `main` |
| Web App | Container | HTML5, CSS3, ES6 JavaScript | Transpiles, runs and draws the student's code. Has no server part |
| Browser Canvas 2D API | External system | Browser `CanvasRenderingContext2D` | Draws the graph and the GLUT view |
| GitHub Pages | External system | GitHub hosting | Serves the static files over HTTPS |
| GitHub Actions | External system | GitHub workflow runner | Publishes the files with `deploy.yml` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Student | Web App | Pastes code, presses Visualize, reads the views | HTTPS, browser |
| GitHub Pages | Web App | Serves the page, styles and script | HTTPS |
| Web App | Browser Canvas 2D API | Draws both views | Canvas 2D calls (`app.js` section 6) |
| Maintainer | GitHub Actions | Pushes to `main` | git |
| GitHub Actions | GitHub Pages | Publishes the repo root as an artifact | `upload-pages-artifact` and `deploy-pages` |

The Web App stores nothing. It has no database, no `localStorage` and no server (see [arc42 §8](../02-arc42/08-crosscutting-concepts.md#state-and-persistence)).

**Evidence:** `index.html`, `app.js` (sections 1 to 13), `.github/workflows/deploy.yml`
