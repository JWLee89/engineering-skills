# Simplification pass

**Single source of truth** for the end-of-implementation cleanup in `/handle-task` Phase 5. Language-agnostic: rules
apply to any stack; examples are illustrative, not prescriptive. Axes live in
[engineering-rubric.md](engineering-rubric.md) — this file is *how and when* to apply them to your diff.

**When:** all slices green, before Verify ([verification.md](verification.md)). **Scope:** files this task touched
(plus tests for them). Drive-by cleanup elsewhere → separate ticket.

```
UNDERSTAND → SIMPLIFY → DEDUPLICATE → NAME CONSTANTS → REUSE → PROVE UNCHANGED → COMMIT (refactor only)
```

## 0. Understand before touching

Before moving, merging, or deleting anything, list **callers** and what each **depends on** — including error
behavior (raises vs returns empty, status codes, ordering, side effects). If a caller relies on the current behavior,
change the call site, not the shared code. Check history or blame when something looks pointless.

## 1. Checks

| Check | Look for | Action |
| ----- | -------- | ------ |
| **Simplify** | Deep nesting, long functions, clever one-liners, generic names (`data`, `tmp`), comments that restate code | Guard clauses, split by responsibility, rename to the content, keep only *why* comments |
| **Deduplicate** | The same rule in 2+ places — branches, error handling, setup, assertions — in production **and** tests | One named function whose name states the rule; tests share fakes, builders, and assertion helpers |
| **No magic numbers or strings** | Status codes, limits, timeouts, field/key names, mode strings, error text repeated or unexplained | Standard-library enum or constant first, else one shared constant/enum; import it everywhere (production, fixtures, asserts) |
| **Reuse** | New helper beside an existing one; logic that exists in a library or sibling module | Search first; call or extend the existing code; put the helper at the layer that owns the rule |

**Named constants.** Exempt: `0`, `1`, empty string/collection, and literals whose meaning is obvious at the single
place they appear. Not exempt: anything repeated, anything a reader must decode, anything that appears in both code
and tests.

| Language | Prefer |
| -------- | ------ |
| Python | `http.HTTPStatus.NOT_FOUND`, `enum.Enum`, module-level `UPPER_CASE` |
| TypeScript / JavaScript | `as const` objects, `enum`, shared `constants.ts` |
| Go | `net/http` `StatusNotFound`, typed `const` blocks |
| Java / Kotlin | `HttpStatus`, `enum class`, `companion object` constants |

**Extract on the second use**, not the first — and only when the name adds meaning. Do **not** extract: a single call
site, a thin wrapper over one built-in, or two things that merely look alike but change for different reasons
([design-tradeoffs.md](design-tradeoffs.md)). A **generic or configurable** abstraction (options, strategies,
plug-in points) waits for the third real variant; until then, two named functions are simpler.

## 2. Traps

- Inlining a helper that gave a concept a name; merging unrelated logic into one function.
- "Simpler" code that is longer or harder to follow — revert it.
- Removing error handling, or widening what a guard swallows, to make code cleaner.
- Optimizing for line count instead of comprehension.
- Changing a shared contract to fix one caller.
- Relocating complexity: if a reader still holds the same concepts after the change, it is not simpler.

## 3. Prove behavior unchanged

| Step | Requirement |
| ---- | ----------- |
| One change at a time | Run the scoped tests after each; revert a change that breaks them |
| Tests unmodified | Production refactor must pass the **existing** tests. Needing to edit a test means behavior changed — stop and reassess |
| Test refactors | Shared fakes or helpers can silently weaken tests. Re-run the [break-it check](mutation-testing.md#break-it-check-no-mutation-tool) on the guarded branches; each fault must still fail a test |
| Lint, format, dead-code sweep | Clean; no orphaned symbols ([incremental-implementation.md](incremental-implementation.md#dead-code-sweep-refactor)) |

Commit the pass **separately** from feature or fix commits (`refactor` tag), so reviewers and reverts stay cheap.

```
SIMPLIFICATION PASS: duplicated [what → helper] · constants [literal → name] · reused [existing symbol] · tests unchanged · break-it re-run [n faults, all caught]
```

Nothing to change is a valid result — record `SIMPLIFICATION PASS: clean` and move on.
