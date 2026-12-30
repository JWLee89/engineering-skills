```markdown
# Spec: <title> ({TICKET-KEY})

**Issue:** [{TICKET-KEY}](<url from url_template>)
**Parent / epic:** <link or —>
**Branch:** `{TICKET-KEY}` (base: `<git.default_base>`)
**Capability map:** `{local_specs}/<ticket_key_lower>/CAPABILITY-MAP.md` (if applicable)

---

## Assumptions I'm Making

1. ...
2. ...

→ Correct me now or implementation proceeds with these.

---

## Objective

<What and why. User stories or acceptance criteria from the tracker, refined.>

### Success criteria

- [ ] <testable condition>
- [ ] <testable condition>

**Requirement coverage:** <full | partial — closes <criteria>; rest → <follow-up KEY or `to create on approval`>, listed in Out of scope> (partial requires user approval and a ticket update — [spec-adherence.md](../../spec-adherence.md#non-negotiables))

---

## Current state

<Relevant files, data flow, existing behavior — from codebase reading.>

**Fit:** <component / boundary changed; adjacent parts left alone> · <fits | strained — where the structure resists: missing seam, wrong owner, hard-coded assumption, or a success criterion needs heavy setup to test>

<When strained only:>

**Priorities (user-ranked):** 1. <…> 2. <…> 3. <…> (source: user | ticket)

**Strain tradeoffs:** <table per [architecture strain](../../design-tradeoffs.md#architecture-strain-pre-code)>

**Decision:** <option>; <ticket key, `to create on approval`, or — for Fix in scope>

---

## Tech stack / scope boundary

| In scope | Out of scope |
|----------|--------------|
| ... | ... |

---

## Commands

```bash
# From repo root — use real commands from verify.commands in config
npm test
npm run lint
# or: make test-unit, pytest, etc.
````

______________________________________________________________________

## Project structure (expected changes)

| File            | Action          |
| --------------- | --------------- |
| `src/...`       | Create / modify |

______________________________________________________________________

## Testing strategy

- Ticket **Verification plan** — every traceability row, consumer contract, and edge case maps to a test below; deferring one requires user approval and a ticket update ([spec-adherence.md](../../spec-adherence.md#non-negotiables))
- Unit / isolation: `tests/unit/...` — **feature gate** per slice ([feature-gating.md](../../feature-gating.md))
- Integration: note CI-only deps if any
- Manual / smoke: ...
- Phase 8: agent runs verify commands; evidence in task memory + PR ([verification.md](../../verification.md))

______________________________________________________________________

## Boundaries

- **Always:** Run scoped tests before PR; match existing patterns in adjacent modules
- **Ask first:** New deps, CI changes, schema/API contract edits
- **Never:** Commit local specs; commit secrets; remove failing tests without approval

______________________________________________________________________

## Open questions

| Question | Owner | Status |
| -------- | ----- | ------ |
| ...      | ...   | open   |

______________________________________________________________________

## Risks

| Risk | Mitigation |
| ---- | ---------- |
| ...  | ...        |

```
