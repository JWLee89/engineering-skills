# Handle task — Spec definition

Read during **Specify** phases of [SKILL.md](SKILL.md). Local paths from
`.handle-task/project.yaml` and the **spec approval gate**.

## When to use spec (vs skip)

- New feature or non-trivial change; multi-file work; > ~30 minutes expected
- **Skip:** trivial one-file fixes (orchestrator skips spec flow)

## When to run

- After Phase 1 (**`/review-ticket` complete** and ticket confirmed ready)
- Before any plan, committed memory setup, branch checkout, or code
- When resuming a ticket and scope has shifted — update spec first, re-run this gate

**Skip** for trivial one-file fixes (orchestrator skips the whole spec flow).

**Not the same as ticket approval:** `/review-ticket` validates the **tracker description**.
This phase produces an **implementation spec** in `{local_specs}`; the user must approve
**that document explicitly** before planning or coding — including after conversation
summaries or a prior “looks good” on the tracker description alone.

______________________________________________________________________

## Phase 2: Scope check (multi-capability)

When the ticket bundles **independently testable capabilities** (distinct consumers,
separate acceptance clusters, or one piece could ship without the others):

### Output paths (local — never commit)

Use `{local_specs}` and lowercase ticket key from config (e.g. `tasks/proj-123/` for `PROJ-123`).

| Situation         | Artifacts                                                          |
| ----------------- | ------------------------------------------------------------------ |
| Single capability | `{local_specs}/<ticket_key_lower>/SPEC-<slug>.md`                  |
| Multi-capability  | `{local_specs}/<ticket_key_lower>/CAPABILITY-MAP.md` + per-module specs |

Templates (read **one** file — index: [templates.md](templates.md)):

- [Spec template](references/templates/spec.md) · [index](templates.md#spec-local_specsticket_key_lowerspec-slugmd)
- [Capability map](references/templates/capability-map.md) · [index](templates.md#capability-map-local_specsticket_key_lowercapability-mapmd)

### Multi-module order

1. Write capability map only — **stop for map approval** (see gate below)
2. After map approved, write one module spec at a time
3. First module spec must be approved before planning that module

______________________________________________________________________

## Phase 4: Write the spec

Write the spec **before** any plan or code. Use the [spec template](references/templates/spec.md).

### Spec quality bar

| Good | Bad |
| ---- | --- |
| Testable acceptance criteria | Vague "make it work" |
| Explicit out of scope | Scope creep by omission |
| Links to existing code patterns | Greenfield assumptions without reading repo |
| External field names from schema SSOT ([design-tradeoffs.md](design-tradeoffs.md)) | Duplicated field-name lists |
| In-scope behavior = **production shipping** shape; deferred work = separate ticket ([design-tradeoffs.md](design-tradeoffs.md#production-vs-milestone-wording)) | RC/milestone-only code paths in spec |
| Test scenarios include realistic + stress cases ([test-driven-development.md](test-driven-development.md)) | Acceptance criteria with only happy-path checks |
| Removal / cleanup specs cite symbol audit (`rg` callers) and config keys affected | Tracker says “delete X” without verified zero production callers |
| Numeric or mapping specs state invariant failures (ordering, out-of-range, boundary inclusivity) | Only mid-range examples in acceptance criteria |

### Naming convention

```
{local_specs}/
  plan-<ticket_key_lower>.md      # written later — after spec approval
  todo-<ticket_key_lower>.md      # written later — after spec approval
  <ticket_key_lower>/
    CAPABILITY-MAP.md             # if multi-module
    SPEC-<module-slug>.md
```

### Required sections

Every spec must include:

- Issue link (`url_template`), branch name, base branch (`git.default_base` from config)
- **Assumptions I'm making** (numbered — ask for correction)
- Objective + success criteria (testable)
- **Commands** — real verify commands from config or discovered from the repo
- Boundaries: Always / Ask first / Never
- Out of scope (explicit)

### Codebase reading

Before writing, read relevant modules and adjacent patterns in the repo. Record
**current state** (with the template's **Fit** line), **requirement coverage**, and **expected file changes** in the spec — do not guess from the tracker alone.
When **Fit** is strained, follow [architecture strain](design-tradeoffs.md#architecture-strain-pre-code) before the approval gate.

External schemas, abstractions, and test patterns: [design-tradeoffs.md](design-tradeoffs.md) ·
[engineering-rubric.md](engineering-rubric.md) · [documentation-and-adrs.md](documentation-and-adrs.md) ·
[verification.md](verification.md#test-robustness).

**Optional formal requirements:** when the user asks for EARS or numbered functional requirements,
use [references/ears-syntax.md](references/ears-syntax.md) — default templates in
[templates.md](templates.md) remain the norm; EARS is not an extra approval gate.

______________________________________________________________________

## Spec approval gate (hard stop)

Run this **after** the spec (or capability map + first module spec) is written.

### 1. Summarize for the user

Provide:

- Paths to spec files under `{local_specs}`
- 3–5 bullet highlights (objective, approach, main risks)
- **Fit** verdict and requirement coverage (`full`, or `partial` + follow-up)
- When **Fit** is strained: the user-ranked priorities, the tradeoff table, and the chosen option
- Numbered assumptions still open
- Out-of-scope items explicitly deferred

### 2. Ask explicitly

Use wording like:

> Spec is at `{local_specs}/<ticket_key_lower>/SPEC-<slug>.md` \[and capability map at `...` if applicable\].
> **Approve to proceed to planning**, or tell me what to change.

For capability maps only:

> Capability map is at `{local_specs}/<ticket_key_lower>/CAPABILITY-MAP.md`.
> **Approve module boundaries and build order** before I write module specs.

### 3. Block until explicit approval

Do **not** proceed until the user gives **explicit confirmation** (e.g. "approve",
"proceed to planning", "looks good — plan it").

| Blocked until spec approved                              |     |
| -------------------------------------------------------- | --- |
| Writing `plan-*` or `todo-*` under `{local_specs}`     | Yes |
| Creating committed task memory or updating `memory.status` | Yes |
| Checking out ticket branch                             | Yes |
| Writing or modifying application code                    | Yes |

**Do not treat as approval:** silence, implied consent, or the agent continuing because
the task "seems obvious". If the user requests changes, revise the spec and re-prompt.

On approval → create each ticket marked `to create on approval` as a standalone ticket (**Create
ticket**, plus **Link issues** for a **Blocks** link — [adapter matrix](issue-tracker-adapters.md#adapter-matrix);
never a sub-task) and write its key into the spec. Then proceed to [plan-and-tasks.md](plan-and-tasks.md)
(strain decision **Refactor first**: pause until the prerequisite merges —
[architecture strain](design-tradeoffs.md#architecture-strain-pre-code)).

______________________________________________________________________

## Anti-patterns

| Mistake                                     | Fix                                         |
| ------------------------------------------- | ------------------------------------------- |
| Implementing before spec approval           | Stop; summarize spec; wait for explicit yes |
| "Explicit or implied" approval              | Require explicit user confirmation only     |
| Skipping spec for "obvious" multi-file work | Short spec still required                   |
| Committing `{local_specs}/*`                | Specs stay local; link from committed memory only |
| Full spec pasted into committed memory      | Bullet summary + pointer to local path      |
| Writing plan during spec phase              | Plan comes after spec approval only         |

______________________________________________________________________

## See also

- [SKILL.md](SKILL.md) — full orchestrator
- [plan-and-tasks.md](plan-and-tasks.md) — next phase after spec approval
- [pr-splitting.md](pr-splitting.md) — when to split before specifying
- [engineering-rubric.md](engineering-rubric.md) — implementation quality bar
