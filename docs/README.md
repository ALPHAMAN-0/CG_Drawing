# Coordinate Visualizer (CG_Drawing): documentation

The Coordinate Visualizer is a browser-only study tool for computer graphics students. A student pastes OpenGL or GLUT C++ code and sees the vertex coordinates on labeled graph paper and the GLUT window output. It is plain HTML, CSS and ES6 JavaScript, with no build and no server.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

The project's own notes are at the repo root. This set does not change them.

- [README.md](../README.md): what the tool does, how to run and deploy it, the supported GL subset.
- [ARCHITECTURE.md](../ARCHITECTURE.md): a short architecture note.
- [CLAUDE.md](../CLAUDE.md): run commands and the files to read first, for coding agents.
- [Instruction.md](../Instruction.md): a setup prompt written for an AI agent. It is not a requirement and this set does not use it as a source.
- Component notes at the repo root: [AppShell.md](../AppShell.md), [GLEmulator.md](../GLEmulator.md), [Presets.md](../Presets.md), [Renderer.md](../Renderer.md), [Styles.md](../Styles.md), [Transpiler.md](../Transpiler.md), [UIController.md](../UIController.md), [VertexTable.md](../VertexTable.md).

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `e50bf36` | Whole repository. Migrated from the 2026-12-05 layout (arc42 in `architecture/`, ADRs in `adr/`, RTM in `requirements/`) to the five-pillar layout |
