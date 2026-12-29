---
name: software-eng
version: "1.0.0"
domain: workflow
role: engineer
scope: request-to-verified-change
triggers:
  - /software-eng
  - engineer this request
related-skills:
  - pull-request
  - code-review
description: >-
  Request-to-verified-change engineering. Turns a user-defined request (free-form, or a work
  item: issue, task, user story, or ticket from any tracker) into the smallest correct, tested
  change. Asks clarifying questions until the user has defined the business outcome, scope,
  acceptance criteria, and failure behavior; gets a design approved before code; implements in
  test-first slices; and proves the result with agent-run tests, a regression comparison,
  break-it checks, and an independent review. Needs no tracker, project config, or PR. Use when
  the user invokes /software-eng.
disable-model-invocation: true
---

# Software engineering

**Invoke:** `/software-eng <request | work-item key, URL, or text>` · **Entry:** [workflow.md](workflow.md) · **Templates:** [references/brief.md](references/brief.md) · **Regressions:** [references/regression-baseline.md](references/regression-baseline.md)

Input: a free-form request, or a work item (issue, task, user story, or ticket) from any tracker.
Standalone: no tracker, project config, or other skill is required.

```
INTAKE → CLARIFY → BRIEF ✓ → DESIGN ✓ → BASELINE → IMPLEMENT → VERIFY → INDEPENDENT CHECK → REPORT
```

## Hard rules

1. **The user defines the requirement.** Business outcome, acceptance criteria, business rules, and edge-case behavior come from the user or the work item. A row the agent drafts is `proposed` and counts only after the user confirms it in words. Never fill a gap with a guess.
2. **No code before DESIGN ✓.** Approval is an explicit reply ("approve", "go ahead"). Silence, "seems obvious", or approval of an earlier artifact is not approval.
3. **Smallest correct change.** Fewest new concepts, files, and dependencies that meet the brief. Every addition names the brief row that needs it.
4. **Preserve before change.** Record a baseline before the first edit; pin touched behavior no test covers ([regression-baseline.md](references/regression-baseline.md)).
5. **The agent proves it.** Run every check yourself. Evidence from before the last edit does not count.
6. **No outside side effects unless asked.** Do not push, open a PR, write to a tracker, or change shared config unless the user asks.

## Size

Propose a size at Intake; the user confirms it at BRIEF ✓. Size up when evidence changes and say so. Never size down without the user's yes.

| Size | Signals | Flow |
| ---- | ------- | ---- |
| **Small** | One production file, one acceptance row, no interface, schema, dependency, or contract change | BRIEF ✓ and DESIGN ✓ in one approval; independent check only if asked |
| **Standard** | Anything else that one reviewer can follow in one sitting | Full flow |
| **Too big** | Several independently testable capabilities, or more than one reviewer sitting | Propose separate requests in build order; run each as its own `/software-eng` |

Small never skips the test, the baseline, or verification.

## Load when

| Phase | Read |
| ----- | ---- |
| Intake, Clarify | [workflow.md](workflow.md) Phases 0–1, [brief.md](references/brief.md) |
| Design | [workflow.md](workflow.md#phase-2-design) and the rule files its table links |
| Baseline | [regression-baseline.md](references/regression-baseline.md) §1–2 |
| Implement, Verify | [workflow.md](workflow.md#phase-4-implement) Phases 4–5, [regression-baseline.md](references/regression-baseline.md) §3–4 |
| Independent check, Report | [workflow.md](workflow.md#phase-6-independent-check) Phases 6–7 |

Linked rule files under `../handle-task/` are shared engineering references. Where they say *ticket*, *spec*, or *plan*, read **this run's brief and design**; skip steps about trackers, task memory, or PRs.

## Anti-patterns

| Mistake | Fix |
| ------- | --- |
| Inventing a goal, criterion, rule, or edge-case behavior | Ask; mark drafted rows `proposed` until confirmed |
| Asking what the repo already answers | Read code, tests, and config first |
| A wall of questions, or a drip of single questions | One numbered batch, highest impact first |
| Inventing a ticket key for a free-form request | Use a slug |
| Code before DESIGN ✓, or past an unapproved design change | [Deviation stop](workflow.md#phase-4-implement) |
| Editing a test to make it pass | [regression-baseline.md §3](references/regression-baseline.md#3-when-an-existing-test-fails) |
| "Tests pass" as the only proof | Traceability + regression comparison + break-it + independent check |
