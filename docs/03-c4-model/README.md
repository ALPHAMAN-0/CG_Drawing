# C4 model: diagrams of the Coordinate Visualizer

The C4 model (https://c4model.com, by Simon Brown) shows the architecture as maps at different zoom levels, like a map service. Each page here is one zoom level. [arc42](../02-arc42/README.md) links to these pages instead of copying the diagrams.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System Context](01-system-context.md) | The system as one box, its people and the external systems it works with | Everyone |
| 2 | [Container](02-container.md) | The Web App, the browser canvas and the hosting around it | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the Web App (the sections of `app.js`, the page shell and the styles) | Developers |
| 4 | [Code](04-code.md) | Classes or entities of one component. Not applicable here | Developers, only where it helps |
| + | [Deployment](05-deployment.md) | Where the files run: the developer machine, GitHub Actions and GitHub Pages | Developers, operators |

## Names used on every page

| Kind | Name |
|------|------|
| Person | Student, Maintainer |
| Software system | Coordinate Visualizer |
| Container | Web App |
| Components | Page Shell, Styles, UI Controller, Presets, GL Emulator, Transpiler, Runner, Coordinate Mapping, Primitive Decomposition, Renderers, Vertex Table, Hover Reader |
| External systems | GitHub Pages, GitHub Actions, Browser Canvas 2D API |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

The app has no data store. Its state is in memory only (see [arc42 §8](../02-arc42/08-crosscutting-concepts.md#state-and-persistence)), so the legend's data store shape does not appear on the other pages.

## Notation rules used here

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase and the protocol or technology.
3. Every diagram has a heading that gives its level and scope.
4. At most about 15 to 20 elements per diagram.
5. The same names are used on every level, in arc42, in the ADRs and in the RTM.
6. Only what exists. Every element and arrow is backed by code, a config file or the README. Platform behaviour the code calls directly (the canvas API) is shown as an external system. Arrows that are inferred are marked `(inferred)`.

**Evidence:** `app.js`, `index.html`, `styles.css`, `.github/workflows/deploy.yml`, `README.md`
