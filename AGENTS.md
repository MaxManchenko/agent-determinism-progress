# AGENTS.md

This repository holds the content of an ADN lab **research project**. The content
is organized as numbered **epics** at the repository root, plus one
**`deliverables/`** directory that groups the project's core analysis documents
and all deliverables.

Follow the rules below whenever you read, create or edit content here.

## 1. Repository layout

- The **repository root `README.md`** is the project overview and index of all
  epics and deliverables. Keep it up to date.
- Every **top-level directory** other than `deliverables/` is an *epic* named
  `XX-<title>`, where `XX` is a zero-padded order number (`01`, `02`, ...
  `10`, `11`, ...). Epics are numbered in the root scope.
- **`deliverables/`** is a single directory at the root. It contains the core
  project documents and the deliverables, numbered in their own scope:
  - `01-requirement-analysis`
  - `02-technical-insight`
  - `03-overall-solution-design`
  - `04-<deliverable>`, `05-<deliverable>`, ... (project-level deliverables)
- Every **content directory** — each root epic, `deliverables/` itself, and each
  document under it — **must contain a `README.md`**, which carries the document
  body. Any auxiliary directories inside them (code, `images/`, `assets/`, ...)
  are up to the implementer.
- Order numbers define reading order. Once assigned, a number is stable: never
  renumber existing directories (see §5).

### Directory naming

All directory names are **lowercase** and contain **no whitespace**:

- Format: `XX-<title>`, with the number, a single hyphen, then the title.
- The title is a hyphen-separated slug of lowercase words, e.g.
  `01 - Requirement analysis` becomes `01-requirement-analysis`.
- Use only `a-z`, `0-9` and `-`. No spaces, underscores or other separators.
- Keep the human-readable title in the document itself, not in the directory
  name.

| Element | Location |
| --- | --- |
| Project overview and index | `README.md` at repo root |
| Epic | root-level `XX-<title>/` + `README.md` |
| Deliverables container | `deliverables/` + `README.md` |
| Core document | `deliverables/XX-<title>/` + `README.md` |
| Deliverable | `deliverables/XX-<title>/` + `README.md` |
| Document body | the directory's `README.md` |
| Document title | directory name without the `XX-` prefix, hyphens read as spaces |

## 2. Canonical project skeleton

The root and the `deliverables/` directory are numbered independently.

**Root epics** (grow over time; `01`, `02`, `03` are examples):

| Number | Directory | Purpose |
| --- | --- | --- |
| `01` | `01-<epic-name-x>/` | Epic: a self-contained chunk of work |
| `02` | `02-<epic-name-y>/` | Epic: a self-contained chunk of work |
| `03` | `03-<epic-name-z>/` | Epic: a self-contained chunk of work |
| ... | `XX-<epic-name>/` | Further epics |

**`deliverables/`** (fixed core documents first, then deliverables):

| Number | Directory | Purpose |
| --- | --- | --- |
| `01` | `deliverables/01-requirement-analysis/` | *Plan*: scenarios, targets, issues, challenges |
| `02` | `deliverables/02-technical-insight/` | *Why*: methods, comparison, selected approach |
| `03` | `deliverables/03-overall-solution-design/` | *How*: design, key technologies, acceptance, risks |
| `04`+ | `deliverables/XX-<deliverable>/` | Benchmark results, verification results, code architecture, ... |

Do not reorder or delete epics, core documents or deliverables. New work that is
not a deliverable is added as a new root-level `XX-<epic-name>`.

## 3. Document templates

These templates are the baseline. Fill in the sections and remove the hints once
done; sections marked *optional* may be removed when not applicable. Keep the
headings you use stable so documents stay comparable across projects.

### Root epic: `XX-<epic-name>`

```
## Targets (optional)

*[If the epic is motivated by new local-scope targets from stakeholders, list them below. Remove this section if these targets has the global scope (e.g., project-level targets) -- modify global requirement analysis (deliverables/01-requirement-analysis) instead]*

| Target | Description |
| --- | --- |
| [T1] |  |
| [T2] |  |
| [T3] |  |

## Plan

*[Describe in up to 5 sentences/bullet points what you are planning to do (filled when the epic is created).]*

## Why

*[Describe in up to 5 sentences/bullet points your motivation behind the epic (filled when the epic is created).]*

## What was done

*[Describe what was actually done up until now following any concise format. Update this section continuously during the execution.]*

## Target progress (optional)

*[Describe what the epic-related progress is towards any subset of the targets. Remove this section if the epic does not imply any progress (e.g., "infrastructure work")]*

| Target | Progress |
| --- | --- |
| [S1-T1] |  |
| [S2-T2] |  |
| [S3-T3] |  |

## Deliverables (optional)

*[Reference the deliverables (stored under deliverables/) that are implied by the epic. Remove this section otherwise]*
```

### `deliverables/`

`deliverables/README.md` is the container overview and indexes the core
documents and deliverables.

### `deliverables/01-requirement-analysis`

```
## Scenarios and targets

*[Targets are SMART objectives set by stakeholders. A scenario is an abstraction to group multiple targets introduced for the sake of convenience (e.g., it may be natural to group the targets by models, hardware or datasets). If this abstaction is useless, just drop it and keep only one table with targets]*

### Scenario [S1]

| Target | Description |
| --- | --- |
| [T1] |  |
| [T2] |  |
| [T3] |  |

### Scenario [S2]

...

## Key project issues

*[This section elaborates targets with more technical details. A "project issue" is what actually gives raise to the target -- e.g., "model inference is too slow which was measured by ... and resulted in target T1"]*

| Issue as stated by stakeholders | Related target | Our assessment | Decision (accept/reject) |
| --- | --- | --- | --- |
| XXX | [S1-T1] | XXX | XXX |
| XXX | [S1-T2] | XXX | XXX |
| XXX | [S1-T3] | XXX | XXX |

**Conclusion:** XXX

## Challenges

*[This section clarifies why the project issues cannot be resolved quickly by using a conventional method or just asking an AI agent to fix them]*

| Challenge | Description | Related scenario and/or target  |
| --- | --- | --- |
| [C1] | XXX | [S1-T1] |
| [C2] | XXX | [S1-T2] |
| [C3] | XXX | [S1-T3] |

**Conclusion:** XXX

## Changelog

*[Add a subsection here when scenarios, targets, key issues or challenges have changed while applying the in-place changes]*

### YYYY-MM-DD

- XXX
- XXX
- XXX
```

### `deliverables/02-technical-insight`

```
## Map of methods

*[Provide a map of possible methods/solutions/models used to solve the project task in general. Such a map is instrumental in providing the context for a future proposal. Note that some projects are focused on a very specific problem whose context is well known or absent. The map is thus not required.]*

## Comparison

| Method / approach / technology / model | Related challenge | Feature 1 $\uparrow$ | Feature 2 $\downarrow$ | ... |
| --- | --- | --- | --- | --- |
| XXX | [C1] |  |  |  |
| XXX | [C2] |  |  |  |
| XXX | [C3] |  |  |  |

## Conclusion

**Selected approach**: XXX

**Why**: XXX
```

### `deliverables/03-overall-solution-design`

```
## Problem statement

XXX

*[Mathematically/technically formal description]*

## High-level design

XXX

*[Mermaid is preferable]*

## Core components / key technologies

XXX

## Acceptance criteria

XXX

## Risks and mitigations

| Risk | Likelihood | Mitigation |
| --- | --- | --- |
| XXX | Low/medium/high | XXX |
| XXX | Low/medium/high | XXX |
| XXX | Low/medium/high | XXX |

## Deliverables

XXX
```

### `deliverables/XX-<deliverable>`

```
*[Any project-level deliverable. Typical examples are: benchmark results, verification results, code architecture]*
```

## 4. Cross-references and identifiers

- Scenarios, targets and challenges use stable IDs: `[S1]`, `[T1]`, `[C1]`.
  Reference them elsewhere as `[S1-T1]`, `[C1]`, etc.
- Link between documents with **relative Markdown links** to the target
  `README.md`, never with external URLs, so the repo stays self-contained.
- Every deliverable listed in `deliverables/03-overall-solution-design` must
  resolve to an actual `deliverables/XX-<deliverable>/README.md`.

## 5. Changelog and stability rules

- Scenarios, targets, key issues, challenges and conclusions may change while
  the work is in progress (in-place edits). When they do, append a dated
  subsection under `## Changelog` in
  `deliverables/01-requirement-analysis`: `### YYYY-MM-DD` followed by bullet
  points describing what changed and why.
- Never renumber existing directories or IDs. New targets use the next free
  number; removed ones are recorded in the changelog, not reused.
- Edit content in place; do not leave stale duplicates of a document.

## 6. Agent rules

- Read the root `README.md`, the root epics and the three core documents in
  `deliverables/` (`01`–`03`) before making changes; they define the plan, the
  rationale and the design.
- Preserve the required layout, numbering, directory naming and IDs described
  above. Do not invent targets or claim results that are not backed by a
  deliverable document.
- When adding an epic, pick the next free root number, create the top-level
  directory with a `README.md` from the epic template, and add it to the root
  `README.md` index.
- When adding a deliverable, create `deliverables/XX-<deliverable>/README.md`
  using the next free number in the `deliverables/` scope, reference it from
  `deliverables/03-overall-solution-design`, and add it to both the root
  `README.md` and `deliverables/README.md` indexes.
- Keep `README.md` files as the single source of truth; put implementation artifacts inside the relevant epic/deliverable directory and link them from the document.
- Write content in English.
