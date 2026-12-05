---
status: accepted
date: 2026-06-30
decision-makers: project maintainers
---

# Publish the static site with GitHub Pages from main

## Context and Problem Statement

The app is static files and needs no server. The repo is on GitHub. Each push to `main` should publish the site with no manual step. How should the files be published?

## Decision Drivers

* No manual step after a push to `main`
* No extra service or account
* Least permissions for the workflow

## Considered Options

* GitHub Pages, deployed by the workflow `.github/workflows/deploy.yml` from the repo root
* Netlify or Vercel
* A `gh-pages` branch

## Decision Outcome

Chosen option: "GitHub Pages, deployed by the workflow `.github/workflows/deploy.yml` from the repo root", because the repo is already on GitHub and the workflow uploads the files as they are, with no build step.

### Consequences

* Good, because each push to `main` publishes the site with no manual step.
* Good, because the workflow runs with the least permissions it needs (`contents: read`, `pages: write`, `id-token: write`).
* Bad, because Pages needs a public repo on a free account.
* Bad, because uploading path `.` publishes everything in the root, not only the site files. See [R-05](../02-arc42/11-risks-and-technical-debt.md).

### Confirmation

The workflow file is in the repo, and its permissions and concurrency settings are visible in it. A live deploy was not checked in this review. The live URL is not in the repo (see [R-10](../02-arc42/11-risks-and-technical-debt.md)).

## Pros and Cons of the Options

### Netlify or Vercel

* Good, because they offer preview deploys and more hosting options.
* Bad, because they need another account and another service to set up (inferred). The repo is already on GitHub.

### A `gh-pages` branch

* Good, because it is simple to read in the repo.
* Bad, because it adds a generated branch that must be kept in sync (inferred). The workflow uses the Pages artifact action, which needs no branch.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `.github/workflows/deploy.yml`, `README.md` ("Deployment (GitHub Pages)"), commit `1ddfb6a` (2026-06-30, "Move static site to repo root so GitHub Pages can deploy"), commit `256f842` (2026-06-30, auto-enable Pages). The original reasoning was not recorded; points marked (inferred) are reconstructed.
