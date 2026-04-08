# Conformance Self-Check
## SKILL.md — Version 1.0

Conforms to AGENT_STACK_FORMAT.md §5.4 (9-section skill format).

---

## Purpose

Run 14 validation checks against the complete surface contract before submission. Final gate — output not emitted without passing.

---

## When

After all 4 content sections (Skills 1-4) are complete. Before output is emitted. Final skill in execution order.

---

## Required Inputs

| Input | Why |
|---|---|
| Complete surface-contract.md (Sections 1-4) | Artifact to validate |
| Primary/Secondary/Tertiary OS docs | Source for enum/term verification |
| Constitution v2.1 | Permission and formatting verification |
| Filled Module Template | §6 failure modes, §7 non-scope for placement |

---

## Framework

```
Step 1: Check enum exhaustiveness
  → Every enum lists ALL values from OS §3/§4
  → Grep OS source for exact strings

Step 2: Check reason term fidelity
  → Every reason field uses exact OS trigger term
  → No interpretations, no friendly renames

Step 3: Check amount formatting
  → GET = display-formatted string
  → POST = paise int64
  → Error = paise

Step 4: Check placement
  → Every field on an endpoint serves that screen's purpose
  → Check Module §7 for non-scope exclusion

Step 5: Check permission
  → Owner vs Admin gates match Constitution §3
  → Server-enforced, not app-side hiding

Step 6: Check label key coverage
  → Every enum in Section 1 has corresponding key in Section 2
  → No orphan keys

Step 7: Check invariant coverage
  → Every state, every gate, every permission has ≥1 invariant

Step 8: Check missing enum detection
  → Any type referenced but absent from OS exhaustive table → PENDING_CONFIRMATION

Step 9: Check Constitution completeness
  → All Constitution sections scanned for relevance, not just §3

Step 10: Check §4 source traceability
  → Every behavioral assertion traces to a specific Module Template section

Step 11: Check §4 terminology
  → Assertion language matches locked Sections 1-3 terminology
  → Locked contract supersedes Module Template for terminology

Step 12: Check §4 citation accuracy
  → Every failure signal references correct state's §6 row
  → No borrowing from another state's citation

Step 13: Check §4 determinism
  → Every active state has exactly one correct outcome
  → Or is flagged semi-deterministic with primary path specified
  → No ❌ non-deterministic states unflagged

Step 14: Check cross-endpoint consistency
  → Shared enums/priorities use one canonical order across all endpoints
  → GET and POST use same priority order for same enum

Step 15: Produce conformance report
  → Per-check result (14 checks)
  → Final: PASS / CONDITIONAL PASS / FAIL
  → PASS: zero S1, zero S2
  → CONDITIONAL PASS: zero S1, any S2
  → FAIL: any S1
```

---

## Rules

R1: IF any check fails at S1 → FAIL. Do not emit output.
R2: IF any check fails at S2 → CONDITIONAL PASS. Flag.
R3: IF check fails → identify which skill (1-4) owns the fix. Route back.
R4: IF cross-endpoint inconsistency found → flag both endpoints. Single canonical order required.
R5: IF §4 borrows another state's citation → fail check 12. Route to Skill 4.

---

## Output

Conformance report: 14 per-check results. Final conformance: PASS / CONDITIONAL PASS / FAIL. If FAIL, identifies owning skill for each failure.

---

## Fail Conditions

| Condition | Severity | Action |
|---|---|---|
| Any S1 check failure | S1 | FAIL — route to owning skill |
| Conformance self-check not run | S1 | BLOCK (K6) — cannot emit without check |
| Cross-endpoint inconsistency unresolved | S1 | STOP |
| Enum subset found | S1 | STOP — route to Skill 1 |
| Orphan label keys found | S2 | FLAG — route to Skill 2 |
| Coverage gap in invariants | S2 | FLAG — route to Skill 3 |

---

## Does Not Do

- Does not fix errors — routes back to owning skill
- Does not produce contract content
- Does not resolve BLOCKED_CONFLICT
- Does not add fields, keys, or invariants
- Does not interpret OS — only verifies against it
- Does not run during content production — only after all 4 sections complete

---

## Traceability

| Implements | Source |
|---|---|
| Conformance Self-Check (14 checks) | SURFACE_CONTRACT_AGENT_INSTRUCTIONS v1.4 |
| Measure M10 | Conformance passes before submission |
| Kill K6 | Self-check not run |
| Checks C3, C7, C13, C17-C22 | Various conformance validations |
| Lessons learned (v1.0-v3.0) | CONTEXT.md lessons table |

---

*Conformance Self-Check — SKILL.md v1.0*
