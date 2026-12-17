# Code review draft template

Copy for Phase 4 of [workflow.md](../workflow.md). Default path: `code-review-PR-<num>.md` (repo root or `/tmp/`).

````markdown
# Code review: PR #<num> — <title>

**PR:** <url>
**Branch:** `<head>` → `<base>`
**Head SHA reviewed:** `<headRefOid>` (re-review: reviewed range `<prev-sha>..<headRefOid>`)
**Work items:** <keys + links>
**Reviewer persona:** Senior engineer — rigorous, kind, respectful (/code-review)
**Verdict (draft):** Request changes | Approve with nits | Approve

## PR intent (checkpoint)
<One sentence — what this PR is meant to accomplish>

## Summary
<2–4 sentences: strengths, overall quality, merge recommendation>

## Positive feedback
<Required when merge-worthy: specific patterns, tests, or design choices>

## Context used
- PR description (+ gaps)
- Work items: …
- Docs: …
- CI: n/a / pending (run URL) / pass/fail + check names — on the head SHA
- Independence: fresh context / **not independent** (reason)

## Prior findings (re-review only)
| Finding | Status | Proof |
|---------|--------|-------|
| `<B1 title>` | Closed / Open | `<commit link + evidence>` |

## Files reviewed
| Path | Status |
|------|--------|
| `<path from gh pr diff --name-only>` | reviewed / excluded — generated · lockfile · vendored |

## Impact (changed contracts → consumers)
| Changed symbol / contract | Call site or consumer | Assumption | Still holds? |
|---------------------------|-----------------------|------------|--------------|

## Findings

### Blockers
#### B1. <title> (Axis: …)
**Context:** [PR diff](…) · [<KEY> DoD: "…"]
**Issue:** …
**Confidence:** Confirmed (reproduced) | Plausible (traced — what would confirm it)
**Evidence:**
```<lang>
<snippet>
```
**Suggestion:** …

### Major
…

### Minor
…

### Questions
…

## Rubric checklist
| # | Axis | Status | Notes |
|---|------|--------|-------|
| 1 | … | OK/… | … |

## Test traceability
| Requirement | Fails if… (ticket) | Test | Assertion that catches it | Proved to fail? (mutation / break-it) | Gap? |
|-------------|--------------------|------|---------------------------|----------------------------------------|------|

## Verification notes
<SHA, commands, exit codes, counts; skipped/xfail tests on changed code; or "not run — reason" (docs-only or user-approved only)>

## Pre-existing issues noticed (not blocking unless PR regresses)
…
````

After draft: **stop** for user approval before forge publish ([workflow.md Phase 5](../workflow.md#phase-5-publish-only-after-user-approval)).
