# Simplification pass

**Single source of truth** for the cleanup at the end of Implement in `/handle-task`, and for the **extraction
rule** and **named-constant rule**. Language-agnostic: rules
apply to any stack; examples are illustrative, not prescriptive. Axes live in
[engineering-rubric.md](engineering-rubric.md) — this file is *how and when* to apply them to your diff.

**When:** all slices green, before Verify ([verification.md](verification.md)). **Scope:** files this task touched
(plus tests for them). Drive-by cleanup elsewhere → separate ticket.

```
UNDERSTAND → REFACTOR PRODUCTION (dedupe, constants, clarity) → PROVE → REFACTOR TESTS → BREAK-IT → COMMIT (refactor only)
```

## 0. Understand before touching

Before moving, merging, or deleting anything, list **callers** and what each **depends on** — including error
behavior (raises vs returns empty, status codes, ordering, side effects). If a caller relies on the current behavior,
change the call site, not the shared code. Check history or blame when something looks pointless.

## 1. Checks

| Check | Look for | Action |
| ----- | -------- | ------ |
| **Deduplicate** | The same rule in 2+ places — branches, error handling, setup, assertions — in production **and** tests | One named function whose name states the rule; tests share fakes, builders, and assertion helpers (see [extraction rule](#extraction-rule)) |
| **No magic numbers or strings** | Status codes, limits, timeouts, field/key names, mode strings, error text repeated or unexplained | Standard-library enum or constant first, else one shared constant/enum; import it everywhere (production, fixtures, asserts) |
| **Clarity & reuse** | Anything the diff added | Apply the [clarity and reuse axes](engineering-rubric.md#2-clarity--maintainability) to the diff |

### Named constants

Exempt: `0`, `1`, empty string/collection, and literals whose meaning is obvious at the single
place they appear. Not exempt: anything repeated, anything a reader must decode, anything that appears in both code
and tests.

| Language | Prefer |
| -------- | ------ |
| Python | `http.HTTPStatus.NOT_FOUND`, `enum.Enum`, module-level `UPPER_CASE` |
| TypeScript / JavaScript | `as const` objects, `enum`, shared `constants.ts` |
| Go | `net/http` `StatusNotFound`, typed `const` blocks |
| Java / Kotlin | JDK `HttpURLConnection.HTTP_NOT_FOUND` (or the framework's status type already in use), `enum` / `enum class`, `static final` / `const val` |

### Extraction rule

Extract a named function when the **same rule with identical semantics** (same inputs, errors,
and reason to change) appears in **2+ places** and a name can state it. Do **not** extract: a single call site, a thin
wrapper over one built-in, or look-alikes that change for different reasons. A **generic or configurable** abstraction (options, strategies,
plug-in points) waits for the third real variant; until then, two named functions are simpler.

## 2. Traps

- Inlining a helper that gave a concept a name; merging unrelated logic into one function.
- "Simpler" code that is harder to follow — revert it.
- Removing error handling, or widening what a guard swallows, to make code cleaner.
- Optimizing for line count instead of comprehension.
- Changing a shared contract to fix one caller.
- Relocating complexity: if a reader still holds the same concepts after the change, it is not simpler.

## 3. Prove behavior unchanged

| Step | Requirement |
| ---- | ----------- |
| 1. Production first | Refactor production code one change at a time against the **unmodified** tests. Needing to change a test's assertions or inputs means behavior changed — stop and reassess |
| 2. Then tests | Refactor tests (shared fakes, helpers, named constants) only after step 1 is green. Shared fakes can silently weaken tests — re-run the [break-it check](mutation-testing.md#break-it-check-no-mutation-tool) on the guarded branches; each fault must still fail a test |
| 3. New helpers | Add focused tests for helpers extracted in step 1 ([verification.md](verification.md)) |
| 4. Clean | Lint, format, and dead-code sweep pass; no orphaned symbols ([incremental-implementation.md](incremental-implementation.md#dead-code-sweep-refactor)) |

Commit the pass **separately** from feature or fix commits (`refactor` tag), so reviewers and reverts stay cheap.

```
SIMPLIFICATION PASS: duplicated [what → helper] · constants [literal → name] · prod refactors: existing tests unmodified · test refactors: [files] + break-it [n/n caught] · new helper tests: [names]
```

Nothing to change is a valid result — record `SIMPLIFICATION PASS: clean` and move on.
