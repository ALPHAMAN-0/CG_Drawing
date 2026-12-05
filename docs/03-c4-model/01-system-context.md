# C4 Level 1: System Context, Coordinate Visualizer

This diagram shows the Coordinate Visualizer as one box, the people who use it or maintain it, and the external systems it depends on for hosting. It is for everyone.

```mermaid
flowchart TB
    student(["<b>Student</b><br/>[Person]<br/>Pastes OpenGL C++ and studies the graph and the GLUT view"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Changes the code and pushes it to main"])
    viz["<b>Coordinate Visualizer</b><br/>[Software System]<br/>Shows which coordinates produce a GL shape, on a graph and in a GLUT-sized view"]
    pages["<b>GitHub Pages</b><br/>[External System]<br/>Serves the static files over HTTPS"]
    actions["<b>GitHub Actions</b><br/>[External System]<br/>Runs the deploy workflow on each push to main"]

    student -->|"Pastes code and reads the views using<br/>[HTTPS, browser]"| viz
    maintainer -->|"Pushes to main, which starts<br/>[git over HTTPS]"| actions
    actions -->|"Publishes the repo root as a Pages artifact using<br/>[deploy-pages action]"| pages
    pages -->|"Serves index.html, styles.css and app.js to<br/>[HTTPS]"| student

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class student,maintainer c4person
    class viz c4system
    class pages,actions c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Student | Person | Browser | Pastes OpenGL or GLUT C++ and studies the graph and the GLUT view |
| Maintainer | Person | git | Changes the code and pushes it to `main` |
| Coordinate Visualizer | Software system | HTML, CSS, JavaScript | Turns the supported C++ subset into a coordinate graph and a GLUT-sized view |
| GitHub Pages | External system | GitHub hosting | Serves the static files over HTTPS |
| GitHub Actions | External system | GitHub workflow runner | Runs `deploy.yml` on push to `main` and on manual run |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Student | Coordinate Visualizer | Pastes code and reads the views | HTTPS, browser |
| Maintainer | GitHub Actions | Pushes to `main`, which starts the deploy workflow | git over HTTPS |
| GitHub Actions | GitHub Pages | Publishes the repo root as a Pages artifact | `deploy-pages` action (`.github/workflows/deploy.yml`) |
| GitHub Pages | Student | Serves `index.html`, `styles.css` and `app.js` | HTTPS |

No external API, database or authentication service is used (see [arc42 §3](../02-arc42/03-context-and-scope.md)).

**Evidence:** `README.md`, `.github/workflows/deploy.yml`, `index.html`, `app.js`
