# Code review rubric

**Single source of truth** for **`/code-review`**. Do not duplicate criteria elsewhere — link here.

**Shared implementation bar** (correctness, design, tests, security, perf): defined in
[../engineering-rubric.md](../handle-task/engineering-rubric.md). This file adds **reviewer-only** checks
(PRD/intent drift, introduced vs pre-existing, repo-wide duplicate search, severity/verdict).

Persona: **very senior engineer** — block merge when quality is not production-grade.

**Tone:** Kind and respectful; critique code, not the person.

Author self-review: [../code-review.md](../handle-task/code-review.md) → [../engineering-rubric.md](../handle-task/engineering-rubric.md).

______________________________________________________________________

## 1. Question (right thing, done right)

| Check | What to verify |
| ----- | -------------- |
| Engineering best practices | [../engineering-rubric.md](../handle-task/engineering-rubric.md) + project conventions |
| Right thing to build | Aligns with PR purpose, linked work items, product constraints |
| Definition of done | PR / tracker DoD / referenced spec — satisfied or explicitly deferred |

**Output:** Gaps between **intent** and **implementation**.

______________________________________________________________________

## 2. Bugs

| Check | What to verify |
| ----- | -------------- |
| Defects | Logic, types, off-by-one, null/empty/max/malformed inputs |
| Failure modes | For each changed unit that does I/O, parses external input, mutates persistent state, or gates a decision: what happens when the dependency errors, times out, returns empty/out-of-range, or the write is partial? **Unsafe** = result looks valid, state is left half-written, or a later check is skipped without surfacing an error |
| Hazard classes | Concurrency (shared state, check-then-act) · numeric (units, rounding, overflow, divide-by-zero, NaN) · time (timezone/DST, clock source, timeouts) · retries and duplicates (idempotency) · resources (closed on every path; bounded memory, queues, loops) |
| Smells → bugs | Fragile conditionals, swallowed errors, mutable shared state |
| Origin | **Introduced by this PR** vs **pre-existing** |
| Spec soundness | Approach coherent given constraints |

**Output:** Repro steps or minimal failing snippet when possible. The rubric checklist names each
hazard class the diff touches with a finding or a one-line `n/a — <reason>`; a bare "OK" is not allowed.
Blocker/Major findings are disproved-or-confirmed before drafting ([workflow Phase 3](../code-review/workflow.md#phase-3-apply-the-rubric)).

______________________________________________________________________

## 3. Software design

Apply **Design & boundaries** from [../engineering-rubric.md](../handle-task/engineering-rubric.md).

**Reviewer focus:** Does this PR's structure block the next change? Suggest concrete redesign if yes.

Raise these as **Major** with the remedy named ([structural remedies](../handle-task/engineering-rubric.md#2-clarity--maintainability)),
unless they also cause wrong behavior (then **Blocker**); tag each with the axis it belongs to: complexity relocated
instead of reduced; a near-duplicate of an existing helper per the
[extraction rule](../handle-task/simplification.md#extraction-rule); feature logic in a shared module; a silent fallback
hiding an unclear invariant; an oversized file grown without decomposing; a new dependency without a stated reason,
or unrelated upgrades bundled in one change.

______________________________________________________________________

## 4. Tests

Apply **Correctness & testing** from [../engineering-rubric.md](../handle-task/engineering-rubric.md).

**Reviewer focus:** Table requirement → test file/name; **gaps**; integration when boundaries crossed.
Cross-check [../spec-adherence.md](../handle-task/spec-adherence.md) when PR references a spec.

For each ticket Verification-plan row and spec criterion, **read the test body**: it must assert the
wrong behavior named in **Fails if…**, through the interface consumers use, with the implementing
code unmocked. Confirm the test would fail: no survivors on those lines in the PR's mutation
results, or run the [break-it check](../handle-task/mutation-testing.md#break-it-check-no-mutation-tool)
at the reviewed SHA in a scratch worktree. A test that would not catch the named failure is a **Blocker** gap.

______________________________________________________________________

## 5. Code duplicates

| Check | What to verify |
| ----- | -------------- |
| New vs existing | Search repo; prefer reuse per [../incremental-implementation.md](../handle-task/incremental-implementation.md) |
| Within PR | Copy-paste that should share a helper |

**Output:** Canonical path + line ranges on both sides.

______________________________________________________________________

## 6. Code smells

Apply **Clarity & maintainability** from [../engineering-rubric.md](../handle-task/engineering-rubric.md).

**Reviewer focus:** Missing **why** comments on non-obvious rules; error-prone patterns (bare except, unchecked casts).

External schemas & abstractions: [../handle-task/documentation-and-adrs.md](../handle-task/documentation-and-adrs.md) · [../handle-task/design-tradeoffs.md](../handle-task/design-tradeoffs.md).

______________________________________________________________________

## 7. Optimizations

Apply **Performance** from [../engineering-rubric.md](../handle-task/engineering-rubric.md) — flag only plausible impact.

______________________________________________________________________

## 8. Documentation

| Check | What to verify |
| ----- | -------------- |
| PR / code docs | Background, verification, ADR links, public docstrings |
| Onboarder test | PR + diff explain **what** and **why** without oral history |

______________________________________________________________________

## Severity labels

| Label | Meaning |
| ----- | ------- |
| **Blocker** | Must fix — any concrete wrong-behavior scenario (wrong output, crash, data loss/corruption, silent error) **regardless of likelihood or diff size**; security; spec violation; missing critical tests |
| **Major** | Should fix now or track — design/maintainability debt with **no** wrong-behavior scenario |
| **Minor** | Readability nits, low risk |
| **Question** | Clarification — not necessarily a defect |

**Lead with what matters.** Order findings by impact: correctness and security, then structure and missed
simplifications, then the rest. One structural problem outranks ten nits — group Minor items under one heading,
each keeping its own context link.

**Honest, not soft.** Quantify impact where possible (extra calls, ms, bytes, lines). Kindness belongs in the
wording, never in the severity.

## Verdict

| Verdict | When |
| ------- | ---- |
| **Request changes** | Any Blocker, any Major not fixed or validly deferred, or verification neither run at the head SHA nor waived |
| **Approve with nits** | No Blocker; each Major fixed or validly deferred; verification run at the head SHA or waived |
| **Approve** | Only Minor/Question remain; verification run at the head SHA or waived |

**Verification waived** = docs-only PR (no executable code, config, or test change), or explicit user
approval recorded in the draft ([workflow Phase 3](workflow.md#phase-3-apply-the-rubric)).
**Valid deferral** = the user approved it this session **and** the draft links a follow-up work-item
key. Acknowledgement alone does not count. Blockers are fixed, not deferred, except by that same
approval. The user may re-grade a finding in the Phase 4 draft with a recorded reason.

Human merge remains the user's call.
