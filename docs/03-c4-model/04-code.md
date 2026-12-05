# C4 Level 4: Code

Not applicable: the app has no domain entities, ORM models, schema or migrations. Its main data structure is the in-memory GL state object `G` (created by `resetGL()` in `app.js` section 1), which holds the recorded draw commands for one run. A class diagram of that object would only repeat the fields listed in [C4 Level 3](03-component.md) and [arc42 §8](../02-arc42/08-crosscutting-concepts.md#state-and-persistence).

**Evidence:** `app.js` (section 1, `resetGL()`, `G`)
