# Work file template

One file per run: `.software-eng/<slug>.md` ([workflow.md Phase 0](../workflow.md#phase-0-intake)). The brief is the user-owned requirement; the design follows it; the baseline is saved before the first edit; the report is appended at the end. Never commit it.

## Rules

- **Source** on every requirement row: `user` (stated or confirmed in words), `work item`, `repo` (`file:line`, facts only), or `proposed`. A `proposed` row blocks BRIEF ✓.
- Keep the user's wording. Rephrase only to make a row observable, and show the rephrased row.
- Link the work item; do not copy it.

## Template

```markdown
# <title>

**Slug / work item:** <slug | key + link> · **Size:** <small | standard> — <reason>
**Repo / base:** <repo> @ <branch> `<sha>`
**Brief status:** draft | approved <date> — "<user's words>"
**Design status:** draft | approved <date> — "<user's words>"

> <verbatim request>

## Brief

**Business outcome** (source): <who benefits> · <what changes for them> · <why now>
**Consumers and contracts:** <who calls or reads it> · must not change: <… | none (user)>
**Constraints:** <compatibility, budgets, dependencies, deadline | none (user)>

| In scope | Out of scope |
| -------- | ------------ |

| ID | Acceptance criterion or business rule (observable) | Fails if… | Source |
| -- | -------------------------------------------------- | --------- | ------ |
| A1 | … | … | user |

| Edge case or failure | Expected behavior | Source |
| -------------------- | ----------------- | ------ |

**Behavior to preserve:** <existing behavior that must not change>
**Commands:** <test / lint / type / format> (source: Makefile | CI | docs | user)
**Deferred (user-acked):** <item — "user's words">

## Design

**Fit:** <component or boundary changed; adjacent parts left alone> · <fits | strained — where>
**Priorities (user-ranked) · Strain options and decision:** <n/a when Fit fits>
**Reuse:** <extend `file:symbol` | new — why>
**Change:** <what changes, where> · **Smallest change:** <why this option; simpler option rejected because …>
**Boundaries:** <units and their single responsibility; dependency direction>
**Testable by design:** <effects and how tests replace them>
**Regression surface:** <callers and contracts kept> (uncovered paths are found in Phase 3)
**Likely to change:** <named change → where isolated | none>

| Slice | Closes rows | Test layer | Verify command |
| ----- | ----------- | ---------- | -------------- |

## Baseline

**Base SHA:** `<sha>` · **Pre-existing failures:** <ids | none>

| Command | Exit | Pass / fail / skip | Failing ids |
| ------- | ---- | ------------------ | ----------- |

**Uncovered paths (→ slice 1):** <path — injected fault, no test failed — characterization test id — pass at base: command, exit>
```
