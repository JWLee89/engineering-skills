# Regression baseline

Catch regressions in three steps: record the base state, pin touched behavior that no test covers, and compare base to head at the end. This file covers **existing** behavior; new behavior is covered by the test-first slices in [workflow.md](../workflow.md#phase-4-implement).

## 1. Baseline

Before the first production edit:

1. Record `git rev-parse HEAD` and `git status --porcelain`. If tracked files on the touched paths already have changes that are not part of this work, ask the user to stash or commit them first.
2. Run the test commands that cover the touched area and its callers, plus the static-gate commands (lint, type check, format); run the full suite when it fits the session. Save each command, exit code, pass / fail / skip counts, and failing test ids in the work file's **Baseline** section. This baseline stays fixed for the whole run.
3. Report **pre-existing failures** by test id. They are not evidence. Fix one only when it is in scope.
4. If the environment cannot run the tests, say what is missing and ask the user; do not report the baseline as passed.

## 2. Characterize uncovered touched behavior

**When:** the design changes code with existing observable behavior on a regression-surface row. In Phase 3, at base, inject one fault per existing guard, comparison, or return on that path, run the §1 test commands, and restore the file with `git restore`. If no test fails, the path is uncovered; record it under **Uncovered paths**. Slice 1 writes the tests.

**How:**

- Assert observable outputs through the unit's public interface, with realistic and edge inputs on the touched path.
- Record the **current** output as the expected value. If it looks wrong, ask the user whether to preserve it, fix it (it becomes an acceptance row), or leave it out of scope. Do not decide alone.
- The test must **pass at the base SHA** before any production edit. Record the test id and that run under **Uncovered paths**.
- Make it deterministic. Assert behavior, not internals.

## 3. When an existing test fails

| A test that passed at base fails after an edit | Action |
| ---------------------------------------------- | ------ |
| An acceptance row names this behavior change | Update the expectation in the same slice; cite the row ID in the test name or commit |
| No acceptance row names it | Regression: fix the code. Do not edit the test |
| The test pinned an internal detail, not behavior | Rewrite it to assert behavior, and prove it passes at base again |

## 4. Compare

In Verify, re-run every §1 command at head:

| Command | Base pass / fail / skip | Head pass / fail / skip | New failures (ids) | Newly skipped or removed | Explained by (row ID or ack) |
| ------- | ----------------------- | ----------------------- | ------------------ | ------------------------ | ---------------------------- |

**Pass when:**

- every test id that passed at base passes at head, or its change maps to an acceptance row;
- no test was newly skipped, deselected, or deleted without an acceptance row or the user's ack;
- pre-existing failures are unchanged, or fixed when in scope.
