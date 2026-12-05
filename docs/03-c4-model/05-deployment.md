# C4 Deployment: where the Coordinate Visualizer runs

This supplementary diagram shows the two ways the Web App runs: from the repo folder on a developer machine, and from GitHub Pages after the deploy workflow. It is for developers and operators.

```mermaid
flowchart TB
    subgraph devbox ["Developer machine [Deployment node: browser and local server]"]
        localWeb["<b>Web App</b><br/>[Container: HTML5, CSS3, ES6 JavaScript]<br/>Served from the repo folder or opened as a file"]
    end
    subgraph github ["GitHub [Deployment node: git hosting]"]
        repo["<b>Repository</b><br/>[Container: git repository, branch main]<br/>Holds index.html, styles.css, app.js and the workflow"]
        subgraph runner ["GitHub Actions runner [Deployment node: ubuntu-latest]"]
            workflow["<b>Deploy workflow</b><br/>[Container: deploy.yml]<br/>Uploads the repo root as a Pages artifact"]
        end
        subgraph pagesNode ["GitHub Pages [Deployment node: static hosting]"]
            site["<b>Web App</b><br/>[Container: static files]<br/>Served over HTTPS"]
        end
    end
    studentBrowser["<b>Student browser</b><br/>[External System]<br/>Runs the page"]

    repo -->|"Starts on push to main<br/>[GitHub Actions]"| workflow
    workflow -->|"Deploys the artifact using<br/>[deploy-pages, OIDC token]"| site
    site -->|"Serves files to<br/>[HTTPS]"| studentBrowser
    localWeb -->|"Opened by<br/>[file or python http.server on port 8000]"| studentBrowser

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class localWeb,repo,workflow,site c4container
    class studentBrowser c4external
    style devbox fill:none,stroke:#444444
    style github fill:none,stroke:#444444
    style runner fill:none,stroke:#444444
    style pagesNode fill:none,stroke:#444444
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer machine | Deployment node | Browser, optional Python | Opens `index.html`, or serves the folder with `python3 -m http.server 8000` |
| Repository | Container | git on GitHub | Stores the three site files and the workflow |
| GitHub Actions runner | Deployment node | `ubuntu-latest` | Runs `deploy.yml` (checkout, configure, upload, deploy) |
| Deploy workflow | Container | GitHub Actions YAML | Uploads path `.` and deploys it with `deploy-pages` |
| GitHub Pages | Deployment node | GitHub static hosting | Serves the files over HTTPS |
| Web App (on Pages) | Container | Static files | The same files as on the developer machine |
| Student browser | External system | Any modern browser | Runs the page |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Repository | Deploy workflow | Starts on push to `main`, or by manual run | GitHub Actions |
| Deploy workflow | Web App (on Pages) | Deploys the artifact | `deploy-pages`, OIDC token |
| Web App (on Pages) | Student browser | Serves the files | HTTPS |
| Developer machine | Student browser | Opened by file or local server | File URL or `http://localhost:8000` |

## Notes

- No build node appears because the app has no build step (see [arc42 §7](../02-arc42/07-deployment-view.md)).
- The deploy uses path `.`, so the artifact also contains root Markdown and the `docs` folder (see [R-05](../02-arc42/11-risks-and-technical-debt.md)).
- The live URL is not in the repo (see [R-10](../02-arc42/11-risks-and-technical-debt.md)).

**Evidence:** `.github/workflows/deploy.yml`, `README.md` ("Run locally", "Deployment"), `index.html`
