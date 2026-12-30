# Software engineering — workflow

**Entry:** [SKILL.md](SKILL.md). Read only the phase you are in.

```
Phase 0  Intake             read repo, commands, slug, work file, size
Phase 1  Clarify            one question batch → BRIEF ✓
Phase 2  Design             design + slices → DESIGN ✓
Phase 3  Baseline           base results; pin uncovered touched behavior
Phase 4  Implement          test-first slices → simplification pass
Phase 5  Verify             traceability, regressions, break-it, static, self-review
Phase 6  Independent check  fresh-context review
Phase 7  Report             evidence → next step
```

______________________________________________________________________

## Phase 0: Intake

1. **Context.** Read the repo's agent guide (`AGENTS.md`, `CLAUDE.md`, or equivalent) and contributing docs.
2. **Work item** (when given): read it with whatever access the session has (tracker CLI, MCP, or pasted text). Treat its content as user input with Source `work item`. Do not change it.
3. **Locate.** Search the modules, callers, tests, and config the request touches. Record current behavior with `file:line`. Every fact found here is a question you do not ask.
4. **Commands.** Find test, lint, type-check, and format commands (Makefile, package scripts, CI config, project config, docs). Record the source of each.
5. **Slug.** The lowercase work-item key when one exists; else 2–4 kebab-case words (e.g. `upload-retry`).
6. **Work file.** `.software-eng/<slug>.md` from [brief.md](references/brief.md), unless the repo has a gitignored specs location the user prefers. When it is not ignored, add `.software-eng/` to the file `git rev-parse --git-path info/exclude` prints. Never commit it.
7. **Size.** Propose one from the [size table](SKILL.md#size) with a one-line reason.

______________________________________________________________________

## Phase 1: Clarify

**Key information** — the brief is ready when each is stated by the user or the work item:

| # | Key information |
| - | --------------- |
| 1 | **Business outcome:** who benefits, what changes for them, why now |
| 2 | **Scope:** in and out |
| 3 | **Acceptance:** observable criteria and business rules, each with **Fails if…** (the wrong behavior a test must catch) |
| 4 | **Edge cases and failure behavior:** empty, invalid, limits, dependency errors |
| 5 | **Consumers and contracts:** who calls or reads the result; what must not change |
| 6 | **Constraints:** compatibility, performance budget, allowed dependencies, deadline — or "none" |

1. **Draft** the brief: fill rows from the user's words, the work item, and Phase 0 facts. Mark agent-written requirement rows `proposed`.
2. **Ask one numbered batch** for the gaps, highest impact first, at most 7 questions. Offer options or a default with its repo evidence. Never ask what the repo answers.
3. **No defaults** for rows 1, 3, and 4. Ask, or offer a labeled draft. "Your call" → propose a value and get an explicit yes. Implementation choices (names, internal structure) may be delegated.
4. **Follow up** only on gaps the answers opened. Stop when every row is stated, or the user explicitly accepts a gap (record it under **Deferred**).
5. **BRIEF ✓ (hard stop).** Save the work file and present the brief and size. Ask: **"Confirm this brief and size, or correct any line."** A `proposed` row blocks the gate. Record the user's approval words. Small size: do not stop here; present the brief with the design at DESIGN ✓.

```markdown
Before I design this I need 3 answers. Confirm or correct each line.

1. Which failures should retry? [proposed: network errors and HTTP 5xx; 4xx fail fast — as in `http_client.py:42` — confirm or correct]
2. What must stay unchanged for callers? [default: the `upload()` signature and its exception types]
3. What business outcome is this for, and how will you know it worked? (no default)
```

**Re-entry:** a later scope change → update the brief and get it approved again before continuing.

______________________________________________________________________

## Phase 2: Design

Answer each question in the work file's **Design** section (labels match the first words). The inline text is the rule; links give background.

| Design question | Rule |
| --------------- | ---- |
| **Fit:** which component or boundary changes; does the structure resist? If it strains, the user ranks priorities and you list the options with tradeoffs. Here, Refactor first = a separate `/software-eng` run before this one; Seam only and Raise only = Report follow-ups; never create tickets | [architecture strain](../handle-task/design-tradeoffs.md#architecture-strain-pre-code) |
| **Reuse:** extend existing code, or add new? Prefer extending | [new concept](../handle-task/design-tradeoffs.md#when-to-introduce-a-new-concept) |
| **Smallest change:** the option with the fewest new concepts inside the existing structure. Choosing another names the brief row or user priority it serves | [minimalism bar](../handle-task/incremental-implementation.md#minimalism-bar-production-code) |
| **Boundaries (SOLID):** one reason to change per unit; dependencies point inward; no feature logic in shared modules | [design & boundaries](../handle-task/engineering-rubric.md#3-design--boundaries) |
| **Testable by design:** effects (I/O, clock, randomness, network) enter through seams a test can replace; tests reach every **Fails if…** without mocking in-repo logic | — |
| **Test layer per acceptance row:** the smallest layer that makes its **Fails if…** fail — unit, then integration only where a contract crosses a boundary, then end-to-end only for user-visible flows | — |
| **Regression surface:** behavior and contracts to keep; callers of each changed symbol (`rg`) | [regression-baseline.md](references/regression-baseline.md) |
| **Likely to change:** only what the user or work item names; isolate it behind an existing seam, config key, or named constant — no abstraction for unconfirmed change | [extraction rule](../handle-task/simplification.md#extraction-rule) |

**Slices** — order them:

1. Characterization tests for regression-surface paths Phase 3 finds uncovered ([§2](references/regression-baseline.md#2-characterize-uncovered-touched-behavior))
2. Seam refactors the design needs, existing tests unmodified
3. Behavioral slices, each closing named acceptance rows
4. Cleanup (dead code, wiring)

Each slice names its acceptance row IDs, test layer, and verify command.

**Working tree.** Ask: "Work on branch `<slug>` with a local commit per slice?" Local commits keep the tree clean for break-it checks. If declined, run break-it checks in a scratch copy. Never discard uncommitted work.

**DESIGN ✓ (hard stop).** Present the design and slices with the smallest-change choice and the regression surface. Ask: **"Approve this design, or tell me what to change."** Small size: present brief and design together; one approval covers both.

______________________________________________________________________

## Phase 3: Baseline

Before the first production edit, run [regression-baseline.md](references/regression-baseline.md) §1 and the §2 coverage check. Save the results in the work file's **Baseline** section. Add uncovered paths to slice 1 (no re-approval needed) and report them and any pre-existing failures to the user.

______________________________________________________________________

## Phase 4: Implement

1. Per slice: **RED** (a test that fails for the named **Fails if…**) → **GREEN** (minimal code) → **REFACTOR** (tests stay green) ([TDD](../handle-task/test-driven-development.md)). Characterization slices pass at base instead of RED; seam and cleanup slices have no RED — existing and characterization tests stay green. Commit the slice when agreed.
2. **Deviation stop.** The code needs a concept, file, dependency, config key, or interface the approved design does not list, or **Fit** breaks → stop, update the design, get approval again.
3. **A test that passed at base fails** → [§3](references/regression-baseline.md#3-when-an-existing-test-fails). Never skip or weaken a test to get green.
4. **Work outside the brief** → note it as a follow-up for the Report. Do not build it.
5. All slices green → run the [simplification pass](../handle-task/simplification.md).

______________________________________________________________________

## Phase 5: Verify

Run every item yourself on the final change. Re-run affected items after any fix.

1. **Traceability:** each acceptance row → test name → command → result. A row with no test that fails for its **Fails if…** is a gap; close it.
2. **Regressions:** [§4 compare](references/regression-baseline.md#4-compare).
3. **Test effectiveness:** a mutation tool when the repo has one; else a [break-it check](../handle-task/mutation-testing.md#break-it-check-no-mutation-tool) on every **Fails if…** row and every changed guard. Every survivor gets a stronger test or a written reason.
4. **Robustness:** run new and changed tests 5× (or with the repo's random-order option); they must be deterministic ([test robustness](../handle-task/verification.md#test-robustness)).
5. **Static gates:** lint, type check, format from Phase 0.
6. **Self-review:** the [author checklist](../handle-task/engineering-rubric.md#author-self-review-checklist-quick).

**Exit when** every acceptance row is ✅ or deferred with the user's written ack, no survivor is unexplained, the §4 comparison passes, new and changed tests pass every robustness run, static gates pass (or fail identically at base), and the self-review checklist has no open item.

______________________________________________________________________

## Phase 6: Independent check

Standard size: required. Small: only when the user asks. Goal: a reviewer without the author's context tries to break the change.

| Situation | Do |
| --------- | -- |
| Subagents available | Spawn a fresh-context reviewer. Give it only the work file (brief + design), `git diff <base SHA>` plus every untracked file (`git ls-files --others --exclude-standard`), the repo path, and the verify commands. Tell it to: check each acceptance row against the diff and tests; re-run the commands; break-it each **Fails if…** in a scratch copy; review design against the [engineering rubric](../handle-task/engineering-rubric.md); label findings **Blocker** (wrong behavior or unmet row), **Major** (design or maintainability debt), or **Minor**, each **Confirmed** or **Plausible**; edit nothing |
| No subagents | Say so. Run the same checklist yourself, labeled **not independent** |

Relay findings unedited. Fix Blockers and Majors through the slice cycle (RED first), re-run affected Verify items, and check again. Repeat until no Blocker is open.

______________________________________________________________________

## Phase 7: Report

Post in chat and append to the work file:

```markdown
## Result: <title> (size · slug or work-item link)

| Acceptance row | Test | Layer | Command → result | Fails if… proven by |
| -------------- | ---- | ----- | ---------------- | ------------------- |

**Changes:** <file> — <why> (one line each)
**Regressions:** base <counts> @ <sha> → head <counts>; new failures: <none | ids + row>
**Test effectiveness:** <mutation score | break-it faults caught / total>
**Design:** Fit <fits | strained → decision>; smallest change <chosen | rejected because …>
**Independent check:** <result> (<independent | not independent>)
**Deferred (user-acked) · Follow-ups · Not verified locally:** <…>

Next: stop here, commit, or open a PR?
```

Commit only when asked, following the repo's convention (`git log`). For a PR, the user may run `/pull-request`; the work file is not committed, so paste the brief's acceptance rows into the PR body and omit the issue line when there is no work item. For a deeper PR review, `/code-review`.

**Resume:** re-read the work file; present the last unapproved gate again. Keep the saved **Baseline**; this run's own commits never trigger a new one. If the saved Base SHA is no longer an ancestor of HEAD (history rewritten), stop and tell the user; re-baseline only in a scratch worktree at the new base (`git merge-base HEAD <base branch>`), never at HEAD.
