# 7. Deployment view

## Build

Not applicable: the app has no build step. There is no package manifest, no bundler and no compiled output. The files in the repo are the files that run.

## Run locally

| Option | Command | Source |
|--------|---------|--------|
| Open the file | Open `index.html` in a browser | `README.md`, "Run locally" |
| Serve the folder (recommended) | `python3 -m http.server 8000` from the repo root, then open `http://localhost:8000` | `README.md`, "Run locally" |

Environment variables: none. The app reads no environment variables and needs no configuration.

## Production: GitHub Pages

The workflow `.github/workflows/deploy.yml` publishes the site.

- **Trigger:** a push to `main`, or a manual run from the Actions tab (`workflow_dispatch`).
- **Permissions:** `contents: read`, `pages: write` and `id-token: write`. The OIDC token is needed by `deploy-pages`.
- **Concurrency:** group `pages`. A running production deploy is never cancelled.
- **Steps:** checkout, `configure-pages` with `enablement: true` (turns Pages on with GitHub Actions as the source), `upload-pages-artifact` with path `.`, then `deploy-pages`.
- **Pages source:** GitHub Actions. The README asks for this setting once, unless `enablement` sets it.

```mermaid
flowchart LR
    Dev["Developer pushes to main"] --> Repo["GitHub repository"]
    Repo -->|"push or manual run"| Wf["deploy.yml workflow"]
    Wf -->|"uploads path dot as artifact"| Art["Pages artifact"]
    Art -->|"deploy-pages"| Site["GitHub Pages site"]
    Site -->|"HTTPS"| Browser["Student browser"]
```

## Notes for maintainers

- The workflow comment says only `index.html`, `styles.css`, `app.js` and the README ship. The upload uses path `.`, which takes the whole repo root. Root Markdown files and the new `docs` folder are therefore published too (inferred from the YAML). See risk R-05 in [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md).
- The live URL in the README is a placeholder that still shows the template form with user and repo names. The real URL is not in the repo.
- Hosting: GitHub Pages. No container, no Dockerfile, no compose file, no server.
