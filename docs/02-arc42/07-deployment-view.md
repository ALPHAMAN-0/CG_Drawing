# 7. Deployment view

The app runs in a browser from static files. It has two ways to run: from the repo folder on a developer machine, and from GitHub Pages. The deployment diagram is in [C4 Deployment](../03-c4-model/05-deployment.md).

## Build

Not applicable: the app has no build step. There is no package manifest, no bundler and no compiled output. The files in the repo are the files that run.

## Run locally

| Option | Command | Source |
|--------|---------|--------|
| Open the file | Open `index.html` in a browser | `README.md`, "Run locally" |
| Serve the folder (recommended) | `python3 -m http.server 8000` from the repo root, then open `http://localhost:8000` | `README.md`, "Run locally" |

## Production: GitHub Pages

The workflow `.github/workflows/deploy.yml` publishes the site.

- **Trigger:** a push to `main`, or a manual run from the Actions tab (`workflow_dispatch`).
- **Permissions:** `contents: read`, `pages: write` and `id-token: write`. The OIDC token is needed by `deploy-pages`.
- **Concurrency:** group `pages`. A running production deploy is never cancelled.
- **Steps:** checkout, `configure-pages` with `enablement: true` (turns Pages on with GitHub Actions as the source), `upload-pages-artifact` with path `.`, then `deploy-pages`.
- **Pages source:** GitHub Actions. The README asks for this setting once, unless `enablement` sets it.

## Environments

| Environment | How it is reached |
|-------------|-------------------|
| Local | Open `index.html`, or serve the repo folder on port 8000 |
| Production | GitHub Pages site for the repo (the live URL is not in the repo; see [R-10](11-risks-and-technical-debt.md)) |

There is no preview or staging environment in the repo.

## Configuration

Not applicable: the app reads no environment variables and has no configuration file. The deploy workflow uses only the action inputs shown above.

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| None | Not applicable | Not applicable |

## Notes for maintainers

- The workflow comment says only `index.html`, `styles.css`, `app.js` and the README ship, and that `.github` is excluded. The upload uses path `.`, which takes the whole repo root. So root Markdown files, the `.github` folder and the `docs` folder are published too (inferred from the YAML). See [R-05](11-risks-and-technical-debt.md).
- Hosting: GitHub Pages. No container, no Dockerfile, no compose file, no server.

**Evidence:** `README.md`, `.github/workflows/deploy.yml`, `index.html`, `ARCHITECTURE.md` section 5
