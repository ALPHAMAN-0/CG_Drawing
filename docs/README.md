# CG_Drawing documentation

This folder holds the project's architecture and requirements docs. The docs follow the docs-as-code approach: they live in the repo next to the code and change with it.

## What is here

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/README.md](architecture/README.md) | arc42 architecture docs, sections 1 to 12 |
| [adr/README.md](adr/README.md) | Architecture decision records (ADRs), with an index and a template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): requirement, design, code, tests, status |

Existing project docs at the repo root. This set does not change them:

- [README.md](../README.md): what the tool does, how to run and deploy it, supported GL subset.
- [ARCHITECTURE.md](../ARCHITECTURE.md): a short architecture note written earlier.
- [CLAUDE.md](../CLAUDE.md): commands and reading order for coding agents.
- Component notes at the repo root (for example [Renderer.md](../Renderer.md) and [Transpiler.md](../Transpiler.md)).

## Docs as code

- Docs live in this repo next to the code. They are Markdown. Diagrams use Mermaid, which GitHub renders.
- A change to behaviour, structure or deployment ships in the same pull request as the code it describes.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. Write a new ADR that supersedes it, and mark the old one as superseded.
- Every new requirement gets a row in the [traceability matrix](requirements/traceability-matrix.md).
- Facts that the code does not show are marked `(inferred)` or left as `TODO`.
- Dates stay `unknown` unless a file in the repo shows them.

The arc42 set, the ADRs and the matrix were reconstructed from the code on 2026-12-05. Check them against the code when you change it.
