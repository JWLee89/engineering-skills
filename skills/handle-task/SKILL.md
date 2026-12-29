---
name: handle-task
version: "1.2.0"
domain: workflow
role: orchestrator
scope: ticket-to-ship
triggers:
  - /handle-task
  - work a ticket
  - implement issue
related-skills:
  - review-ticket
  - create-ticket
  - pull-request
  - code-review
description: >-
  Ticket-to-ship: load .handle-task/project.yaml, /review-ticket, spec + plan gates,
  implement with engineering rubric, agentic verify, /pull-request draft, /code-review, ready.
disable-model-invocation: true
---

# Handle task

**Invoke:** `/handle-task` · **Entry:** [QUICKSTART.md](QUICKSTART.md) · **Map:** [references/workflow-map.md](references/workflow-map.md) · **Config:** [project-config.md](project-config.md)

Load **`.handle-task/project.yaml`** first. **Quality over token savings** — read only the delegates for the **current phase** ([lazy load](#lazy-load-do-not-read-the-whole-bundle)).

```
INTAKE → /review-ticket ✓ → SPECIFY → SPEC ✓ → PLAN → PLAN ✓ → MEMORY → IMPLEMENT → VERIFY
  → /pull-request (draft) → /code-review ✓ → /pull-request (ready)
```

## Mandatory gates

One **quality bar** for the work:

1. **Right problem** — solves what the ticket asks, nothing else.
2. **Correct and proven** — tests catch the failures the ticket names.
3. **Maintainable** — a new reader can follow it; the structure does not block the next change.
4. **Only what's needed** — no duplication, dead code, speculative abstraction, or unneeded dependency.

The ticket gate checks 1 and 4 (scope); spec and plan gates check 1, 4, and 3 for structure only (spec **Fit**, plan likely-to-change column); all later gates check all four.

| Gate | When | Source |
| ---- | ---- | ------ |
| Ticket quality | Before spec | **`/review-ticket`** — [review-ticket/workflow.md](../review-ticket/workflow.md) |
| Implementation spec | Before plan/code | [specify.md](specify.md) — explicit user approval |
| Plan + todo | Before branch/code | [plan-and-tasks.md](plan-and-tasks.md) — explicit approval |
| Feature isolation | Behavioral slices | [feature-gating.md](feature-gating.md) |
| Simplification pass | End of Implement, before Verify | [simplification.md](simplification.md) — simplify, deduplicate, named constants, reuse; behavior unchanged |
| Agentic verify | Phase 8 | [verification.md](verification.md) — **bug-detecting tests**; patch coverage + [mutation-testing.md](mutation-testing.md) (tool or break-it check) |
| Deep code review | After draft PR | **`/code-review`** — [code-review/workflow.md](../code-review/workflow.md) |
| Pull request | Phases 9–10 | **`/pull-request`** — [pull-request/workflow.md](../pull-request/workflow.md) |

Tracker issues: always **`/review-ticket`** in Phase 1. **Skip** full flow only for trivial one-file fixes.

**Resume:** re-present spec (path + bullets) and wait for explicit approval before coding.

## Lazy load (do not read the whole bundle)

| Phase | Read | Defer |
| ----- | ---- | ----- |
| Intake | This file, [review-ticket/workflow.md](../review-ticket/workflow.md) | `specify.md`, implement/PR/review workflows |
| Specify | [specify.md](specify.md) + one [templates.md](templates.md) anchor | Plan, rubric, PR workflows |
| Plan | [plan-and-tasks.md](plan-and-tasks.md) + plan/todo template anchors | PR/code-review until Phase 9 |
| Implement | [incremental-implementation.md](incremental-implementation.md), [engineering-rubric.md](engineering-rubric.md), [design-tradeoffs.md](design-tradeoffs.md), slice delegates from todo; [simplification.md](simplification.md) once slices are green | Full [code-review/workflow.md](../code-review/workflow.md) |
| Verify | [verification.md](verification.md), [spec-adherence.md](spec-adherence.md), [mutation-testing.md](mutation-testing.md) when `verify.mutation` or user asks | — |
| Draft PR | [pull-request/workflow.md](../pull-request/workflow.md) Phases 0–4 + [pull-request/references/reviewer-friendly-pr-body.md](../pull-request/references/reviewer-friendly-pr-body.md) | Later PR phases until ready; full rubric until `/code-review` |
| Deep review | [code-review/workflow.md](../code-review/workflow.md), [code-review/rubric.md](../code-review/rubric.md) | — |

Optional: `/create-ticket` → [create-ticket/workflow.md](../create-ticket/workflow.md).

## Delegates (by need)

| Topic | File |
| ----- | ---- |
| Issue fetch | [issue-tracker-adapters.md](issue-tracker-adapters.md) · [issue-transitions.md](issue-transitions.md) |
| Split / subtasks | [pr-splitting.md](pr-splitting.md) · [subtask-template.md](subtask-template.md) |
| TDD | [test-driven-development.md](test-driven-development.md) |
| Mutation testing / test effectiveness | [mutation-testing.md](mutation-testing.md) |
| ADRs / external schemas | [documentation-and-adrs.md](documentation-and-adrs.md) |
| Abstractions & tensions | [design-tradeoffs.md](design-tradeoffs.md) |
| Simplify / dedupe / constants / reuse | [simplification.md](simplification.md) |
| Tracker body updates | [issue-tracker-adapters.md](issue-tracker-adapters.md#safe-description-updates-jira--github-body) |
| Author self-review | [engineering-rubric.md](engineering-rubric.md) ([code-review.md](code-review.md) pointer) |
| Perf | [performance-optimization.md](performance-optimization.md) |
| Business impact (optimizations) | [business-impact.md](business-impact.md) |
| Skill fixes (reactive) | [self-improvement.md](self-improvement.md) |
| Skillbase add/change | [update-skills/SKILL.md](../update-skills/SKILL.md) |
| Orchestrator anti-patterns | [references/anti-patterns.md](references/anti-patterns.md) |

## Artifacts

| Artifact | Path | Commit? |
| -------- | ---- | ------- |
| Spec, plan, todo | `memory.local_specs` | Never |
| Task scratchpad | `memory.committed_tasks` | Yes |
| Status / decisions | `memory.status`, `memory.decisions` | Yes |

## Phases (detail in linked files)

1. **Intake** — fetch issue; **`/review-ticket`**; user confirms ticket ready.
2. **Specify** — [specify.md](specify.md); user approves local spec.
3. **Plan** — [plan-and-tasks.md](plan-and-tasks.md); user approves plan + todo.
4. **Memory** — concise scratchpad; link spec path.
5. **Implement** — todo slices + [engineering-rubric.md](engineering-rubric.md); finish with the [simplification pass](simplification.md).
6. **Verify** — agent runs checks; evidence + spec matrix.
7. **Draft PR (9a)** — **`/pull-request`** Phases 1–4; no `gh pr ready` yet ([pull-request/workflow.md](../pull-request/workflow.md)).
8. **Deep review (9b)** — **`/code-review`** on the task PR; user approves draft; fix **Blockers** before ready.
9. **Ready (10)** — **`/pull-request`** CI green, [engineering-rubric.md](engineering-rubric.md) author pass, `gh pr ready`, issue transition.

## Anti-patterns

See [references/anti-patterns.md](references/anti-patterns.md) (orchestrator-level). Phase-specific tables stay in delegate files.
