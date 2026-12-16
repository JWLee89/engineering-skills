---
name: review-ticket
version: "1.1.0"
domain: workflow
role: analyst
scope: issue-tracker
triggers:
  - /review-ticket
  - review ticket
  - ticket quality
related-skills:
  - handle-task
  - create-ticket
description: >-
  Review and improve existing tracker tickets for onboarder-readability, scope,
  background, definition of done, and verification plan rigor. Runs the five-point quality gate, asks
  clarifying questions, backfills descriptions, and proposes sub-task splits when
  work is too large. Works with any configured issue tracker or pasted content.
  Use when the user asks to review, improve, or quality-check a ticket, or when
  /handle-task intake finds an under-documented ticket.
disable-model-invocation: true
---

# Review ticket

**Invoke:** `/review-ticket` · **Companions:** `/handle-task`, `/create-ticket` ·
**Entry:** [workflow.md](workflow.md) by phase ([Load when](#load-when)).

Load **`.handle-task/project.yaml`** first — schema in
[../project-config.md](../handle-task/project-config.md).

```
LOAD CONFIG → FETCH TICKET → FIVE-POINT REVIEW → [SPLIT?] → BACKFILL → CONFIRM
```

## Load when

| Phase | Read | Defer |
| ----- | ---- | ----- |
| Start | This file, [quality-gate.md](quality-gate.md) | create-ticket, handle-task |
| Review | [workflow.md](workflow.md) Phases 1–2 | Split/backfill templates until scope fails |
| Split | [workflow.md](workflow.md) Phase 3 + [../handle-task/subtask-template.md](../handle-task/subtask-template.md) | handle-task implement docs |
| Backfill | [workflow.md](workflow.md) Phases 4–5 + [../create-ticket/ticket-template.md](../create-ticket/ticket-template.md) | Full templates index |

## Single source of truth

Canonical path: `skills/review-ticket/`. Install: repo root `./scripts/install-skills.sh`.

## What this skill does

1. **Fetch** the ticket via the issue tracker adapter
   ([../issue-tracker-adapters.md](../handle-task/issue-tracker-adapters.md)) or user-pasted content.
2. **Review** against the five-point quality gate ([quality-gate.md](quality-gate.md)):
   - Enough background for the assignee?
   - Well-defined scope? (too big → propose sub-tasks)
   - Definition of done and required steps clear?
   - Can a new onboarder complete the task from the ticket alone?
   - Does the Verification plan trace every DoD item and business rule to a check that fails on
     the wrong behavior, name consumers and references, and cover edge cases?
3. **Ask clarifying questions** for any gap — do not guess.
4. **Backfill** the ticket description (via adapter or user-applied paste).
5. **Propose splits** when scope is too large — approval-first, real child tickets only
   ([../subtask-template.md](../handle-task/subtask-template.md)).
6. **Confirm** with the caller before declaring the ticket ready.

## Invoked from other skills

| Caller | When |
| ------ | ---- |
| `/handle-task` | **Phase 1 — mandatory** for every external tracker issue; do not substitute an inline review |
| `/create-ticket` | After creating a ticket — mandatory quality pass |

When invoked standalone, the user provides a ticket key/number or pastes the full description.

## Boundaries

- **Always:** run all five checks; report pass/fail table; preserve required sections
  when backfilling ([../create-ticket/ticket-template.md](../create-ticket/ticket-template.md)).
- **Never:** proceed to implementation on a failing ticket; auto-create sub-tasks without approval;
  duplicate quality criteria outside [quality-gate.md](quality-gate.md).
- **Ask first:** splitting a ticket; accepting unresolved gaps as assumptions.

## See also

- [workflow.md](workflow.md) — phase workflow
- [quality-gate.md](quality-gate.md) — five-point review (single source of truth)
- [../issue-tracker-adapters.md](../handle-task/issue-tracker-adapters.md) — fetch / update by tracker type
- [../subtask-template.md](../handle-task/subtask-template.md) — sub-task split conventions
