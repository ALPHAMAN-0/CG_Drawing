# ADR-0005: Publish the static site with GitHub Pages from main

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app is static files and needs no server. The repo is on GitHub. `README.md` describes the deploy: push to `main`, and the site is published. It notes that a free account needs a public repo for Pages.

## Decision
We publish the repo root to GitHub Pages with the workflow `.github/workflows/deploy.yml`. The workflow runs on push to `main` and on manual run. It uploads the files as they are, with no build step.

## Alternatives Considered
### Alternative 1: Netlify or Vercel
- **Pros**: Preview deploys and more hosting options.
- **Cons**: Another account and another service to set up.
- **Why not**: (inferred) The repo is already on GitHub and needs no other service.

### Alternative 2: A `gh-pages` branch
- **Pros**: Simple to read in the repo.
- **Cons**: Adds a generated branch that must be kept in sync.
- **Why not**: (inferred) The workflow uses the Pages artifact action, which needs no branch.

## Consequences
### Positive
- Each push to `main` publishes the site with no manual step.
- The workflow runs with the least permissions it needs.

### Negative
- Pages needs a public repo on a free account.
- Uploading path `.` publishes everything in the root, not only the site files. See [R-05](../architecture/11-risks-and-technical-debt.md).

### Risks
- The live URL is not in the repo. See [R-10](../architecture/11-risks-and-technical-debt.md).
