---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

The current design has several choices that are not obvious from the code: no build step, a regex transpiler, a canvas emulator and a single file. A future change could undo one of them without anyone knowing why it was made. The repo had short notes (`ARCHITECTURE.md`, `CLAUDE.md`) but no record of each decision with its options. How should decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* Decisions must stay in the repo with the code, in plain text
* Each record must show the options that were rejected, not only the result
* Records must be short enough to write for small changes

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* Keep the notes in `ARCHITECTURE.md` only
* A wiki page outside the repository

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, and its structure records the options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture comes with a new ADR in the same commit (or pull request) as the code change. The [ADR index](README.md) lists every record and is checked by hand in review (see [docs as code](../01-docs-as-code/README.md)).

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because the format is short (inferred).
* Bad, because it has no standard place for options and their pros and cons (inferred).

### Keep the notes in `ARCHITECTURE.md` only

* Good, because there is one file, and it already exists.
* Bad, because it has no status, no date and no record of rejected options. Changes overwrite the old reasoning.

### A wiki page outside the repository

* Good, because it is easy to edit in a browser.
* Bad, because it is not versioned with the code and can drift from it (inferred).

## More Information

The earlier record of this decision, `0001-record-architecture-decisions.md`, was written on 2026-12-05 in Nygard format. This record replaces it with the MADR format and keeps the same number and decision. The first commit that contains `docs/adr/` is `e50bf36` (2026-12-05), so the date is unchanged.

Decisions made before this ADR were backfilled from the code on 2026-12-05 and converted to MADR on 2026-12-06. See the [ADR index](README.md). MADR: https://adr.github.io/madr/
