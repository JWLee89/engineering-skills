---
name: create-ticket
version: "1.1.0"
domain: workflow
role: analyst
scope: issue-tracker
triggers:
  - /create-ticket
  - create ticket
  - draft issue
related-skills:
  - review-ticket
  - handle-task
description: >-
  Create well-documented tracker tickets by combining context from related tickets,
  user-supplied context banks, wiki/docs, and skill memory. Each ticket includes a
  layman-terms Description and a Verification plan that traces every DoD item and business
  rule to a falsifiable check, names consumers and reference code, and lists edge cases;
  then passes the five-point quality review via /review-ticket. Works with any configured issue tracker or manual
  creation. Use when the user asks to create, draft, or write a ticket from a brief.
disable-model-invocation: true
---

# Create ticket

**Invoke:** `/create-ticket` · **Companions:** `/review-ticket`, `/handle-task` ·
**Entry:** [workflow.md](workflow.md) by phase ([Load when](#load-when)).

Load **`.handle-task/project.yaml`** first — schema in
[../project-config.md](../handle-task/project-config.md).

```
INTAKE CONTEXT → DRAFT → CREATE → /review-ticket → [SPLIT?] → CONFIRM
```

## Load when

| Phase | Read | Defer |
| ----- | ---- | ----- |
| Start | This file, [ticket-template.md](ticket-template.md) | workflow until drafting |
| Draft / create | [workflow.md](workflow.md) Phases 1–3 | review-ticket until ticket exists |
| Quality pass | [../review-ticket/quality-gate.md](../review-ticket/quality-gate.md) or `/review-ticket` | handle-task |

## Single source of truth

Canonical path: `skills/create-ticket/`. Edits apply globally via
`../scripts/install-skills.sh`.

## What this skill does

1. **Gather context** from a flexible mix — related tickets (via adapter), pasted briefs,
   local files, wiki links, and skill/repo memory — until enough to write a complete ticket.
2. **Draft** a ticket whose description has all required sections, including **Description**
   in layman terms and a detailed **Verification plan**
   ([ticket-template.md](ticket-template.md)).
3. **Create** the ticket via the issue tracker adapter
   ([../issue-tracker-adapters.md](../handle-task/issue-tracker-adapters.md)).
4. **Review** — run `/review-ticket` (or inline [../review-ticket/quality-gate.md](../review-ticket/quality-gate.md))
   on the created ticket.
5. If too big, **propose sub-task split** (approval-first) per
   [../subtask-template.md](../handle-task/subtask-template.md).
6. If any quality check fails, **ask clarifying questions**, backfill, and confirm.

## Required description sections

| Section | Purpose |
| ------- | ------- |
| **Background** | Why this ticket exists; linked parent/epic/blockers; baseline state. |
| **Description** | What needs to be done, **in layman terms** — for agents and humans. Git branch: `{TICKET-KEY}`. |
| **Scope** | In scope / out of scope table. |
| **DoD (Definition of Done)** | Testable checklist; PR merge target. |
| **Verification plan** | What must be proven: each DoD item and business rule → a check that fails on the wrong behavior; consumers, references, edge cases ([check 5](../review-ticket/quality-gate.md#verification-plan-rubric-check-5)). |

Full template: [ticket-template.md](ticket-template.md).

## Boundaries

- **Always:** Description + Verification plan; ask when context is thin — including who uses
  the feature and which code or third-party repo defines correct behavior; run quality review
  after creation; branch = real ticket key.
- **Never:** create without required sections; skip review; auto-create sub-tasks; invent
  ticket keys, assignees, consumers, or reference repos.
- **Ask first:** issue type, assignee, epic/parent link, splitting into sub-tasks.

## See also

- [workflow.md](workflow.md) — full phase workflow
- [ticket-template.md](ticket-template.md) — required sections + field guidance
- [../review-ticket/quality-gate.md](../review-ticket/quality-gate.md) — five-point review
- [../issue-tracker-adapters.md](../handle-task/issue-tracker-adapters.md) — create/update by tracker type
- [../subtask-template.md](../handle-task/subtask-template.md) — sub-task split conventions
