# Validation
## SKILL.md — Version 1.0

Conforms to AGENT_STACK_FORMAT.md §5.4 (9-section skill format).

---

## Purpose

Verify the filled module design traces every claim back to OS authority. Flag gaps. Ensure zero inventions. Produce conformance report.

---

## When

After Template Filling completes §0-§9.

---

## Required Inputs

| Input | Why |
|---|---|
| Filled module-design.md (from Skill 3) | The artifact to validate |
| Validated OS document set (from Skill 2) | Source of truth for tracing |
| Constitution v2.1 | Verify permission citations |
| SERVES list (from Skill 1) | Verify no out-of-scope OS reads |

---

## Framework

```
Step 1: Verify §2.2 truth traceability
  → For every truth listed → identify source OS and section
  → IF no source → S1 FAIL

Step 2: Verify §3.1 state enum fidelity
  → For every state listed → match against OS §4 enum table
  → IF state not in OS → S1 FAIL (K3)

Step 3: Verify §4.1 action traceability
  → For every action → match against OS transition rule
  → IF action not in OS → S1 FAIL (K4)

Step 4: Verify permission citations
  → For every permission claim → verify Constitution §3 citation
  → IF no citation → S2 FLAG

Step 5: Verify §5.1 cross-OS consequences
  → For every downstream effect → verify source OS event exists
  → IF event not found → S2 FLAG

Step 6: Verify §3.4 deadline sources
  → For every deadline → verify OS defines that deadline
  → IF no OS source → S2 FLAG

Step 7: Verify §10 is empty
  → IF §10 has content → S1 FAIL

Step 8: Verify PENDING_CONFIRMATION summary
  → All PENDING_CONFIRMATION items listed in summary block
  → IF items exist but not listed → S2 FLAG

Step 9: Count filled sections
  → Must be 10 (§0-§9). Zero empty.
  → IF any section empty → S1 FAIL

Step 10: Produce validation report
  → Per-check result table
  → Final conformance: PASS / CONDITIONAL PASS / FAIL
  → PASS: zero S1, zero S2
  → CONDITIONAL PASS: zero S1, any S2
  → FAIL: any S1
```

---

## Rules

R1: IF truth in §2.2 has no OS source → S1 FAIL. Remove or cite.
R2: IF state in §3.1 not in OS enum → S1 FAIL (K3).
R3: IF action in §4.1 not in OS transition → S1 FAIL (K4).
R4: IF permission claim has no Constitution §3 citation → S2 FLAG.
R5: IF PENDING_CONFIRMATION items exist → S2 FLAG (output is CONDITIONAL PASS at best).
R6: IF §10 is filled → S1 FAIL. Remove content.
R7: IF any section §0-§9 is empty → S1 FAIL.

---

## Output

Validation report with:
- Per-check result (C1-C18 from AGENT_SPEC)
- Traceability matrix (each claim → source)
- PENDING_CONFIRMATION summary
- Final conformance: PASS / CONDITIONAL PASS / FAIL

---

## Fail Conditions

| Condition | Severity | Action |
|---|---|---|
| Any invented state or action found | S1 | FAIL — return to Skill 3 for correction |
| Untraceable truth in §2.2 | S1 | FAIL — return to Skill 3 |
| Empty section in §0-§9 | S1 | FAIL — return to Skill 3 |
| §10 filled | S1 | FAIL — remove content |
| PENDING_CONFIRMATION items remain | S2 | CONDITIONAL PASS |
| Missing Constitution citation on permission | S2 | FLAG |
| Missing OS source on deadline | S2 | FLAG |

---

## Does Not Do

- Does not fix errors — sends back to Skill 3 for correction
- Does not fill gaps — only identifies them
- Does not interpret OS — only checks traceability
- Does not validate downstream artifacts (surface contract, visual spec)
- Does not decide severity — applies pre-defined severity from AGENT_SPEC checks

---

## Traceability

| Implements | Source |
|---|---|
| Phase 4: Validation | MODULE_TEMPLATE_AGENT_INSTRUCTIONS v1.4 |
| Measures M1-M8 | AGENT_SPEC measures of success |
| Checks C1-C18 | AGENT_SPEC derived checks |
| Conformance thresholds | AGENT_STACK_FORMAT.md §6 |

---

*Validation — SKILL.md v1.0*
