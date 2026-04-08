# Output Comparison
## SKILL.md — Version 1.0

Conforms to AGENT_STACK_FORMAT.md §5.4 (9-section skill format). Amendment mode skill per §12.5.5.

---

## Purpose

Diff BASELINE surface-contract.md against newly re-derived surface-contract.md. Classify every difference as TRACED, FOUNDER_OVERRIDE, or UNTRACED. Surface non-TRACED items to human. This is the regression gate.

---

## When

Amendment mode only. After all 4 content skills have re-derived the complete contract. Before conformance-self-check runs.

---

## Required Inputs

| Input | Why |
|---|---|
| BASELINE surface-contract.md (locked) | What existed before amendment |
| Newly re-derived surface-contract.md (from skills 1-4) | What agent produced from new inputs |
| CHANGE SUMMARY (from input-diff) | What changed in inputs |
| IMPACT TABLE (from input-diff) | Which sections were expected to change |
| FOUNDER DECISIONS (from input-diff, optional) | Decisions from original run |

---

## Framework

```
Step 1: Section-by-section diff
  → For each of the 4 sections:
    Section 1 (Response JSON):
      - Endpoints added/removed
      - Fields added/removed per endpoint
      - Enum values changed
      - Metadata changed (cardinality, volatility, execution_mode, permissions)
    Section 2 (Label Key Registry):
      - Keys added/removed
      - Hindi/English values changed
      - Blocked reason keys changed
    Section 3 (Invariants):
      - Invariants added/removed
      - Citations changed
      - Rollback/dependency invariants changed
    Section 4 (Behavioral Assertions):
      - Assertion blocks added/removed/modified
      - §0E constraint assertions changed
      - Event surfacing assertions changed
      - Determinism results changed
  → Status per item: UNCHANGED or CHANGED

Step 2: Classify each CHANGED item
  → Test 1 — TRACED?
    Does change map to IMPACT TABLE entry?
    Can specific modification be explained by specific input change?
    → YES to both: TRACED

  → Test 2 — FOUNDER_OVERRIDE?
    Does change overwrite a STRUCTURAL decision from FOUNDER DECISIONS?
    Example: founder decided "HOLD allows view-only" but new module-design says otherwise
    → YES: FOUNDER_OVERRIDE

  → Test 3 — UNTRACED
    Neither traced nor founder override → regression signal

Step 3: Build classification table
  → Per-item: Section, Item, Status, Classification, Input Change (if traced), Detail
  → Summary counts

Step 4: Present to human and resolve
  → TRACED: batch confirm
  → FOUNDER_OVERRIDE: surface each individually, human picks keep/accept/modify
  → UNTRACED: surface each individually, human picks accept/revert/investigate

Step 5: Apply resolutions

Step 6: Produce AMENDMENT_LOG.md per §12.5.3
```

---

## Rules

R1: IF section UNCHANGED → no action.
R2: IF TRACED change doesn't map to specific input change → reclassify as UNTRACED.
R3: IF all changes TRACED and human confirms → proceed to conformance-self-check.
R4: IF FOUNDER DECISIONS not available → all non-TRACED become UNTRACED.
R5: IF UNTRACED count > 50% → PAUSE. "Consider fresh build."
R6: IF §0E constraint assertion changed and is UNTRACED → S1. Behavioral assertions are safety-critical.
R7: IF enum completeness changed in Section 1 and is UNTRACED → S1. Enum drift is high risk.

---

## Output

1. **Resolved surface-contract.md** — ready for conformance-self-check
2. **CHANGE CLASSIFICATION TABLE**
3. **AMENDMENT_LOG.md** per §12.5.3

---

## Fail Conditions

| Condition | Severity | Action |
|---|---|---|
| BASELINE not provided | S1 | ABORT |
| Re-derived output not provided | S1 | ABORT |
| UNTRACED item not resolved by human | S1 | STOP |
| FOUNDER_OVERRIDE item not resolved by human | S1 | STOP |
| UNTRACED count > 50% (after review) | S2 | FLAG — recommend fresh build |
| §0E assertion UNTRACED | S1 | STOP — behavioral safety critical |
| Enum completeness UNTRACED | S1 | STOP — enum drift risk |

---

## Does Not Do

- Does not re-derive sections — skills 1-4 already did that
- Does not run conformance checks — conformance-self-check does that next
- Does not decide whether to keep or override founder decisions — human decides
- Does not accept UNTRACED changes silently

---

## Traceability

| This Skill Enforces | Authority |
|---|---|
| Change classification (TRACED/FOUNDER_OVERRIDE/UNTRACED) | §12.5.1 Step 6 |
| Regression protection | §12.5.2 |
| Founder decision preservation | §12.5.1, §12.5.2 |
| AMENDMENT_LOG.md | §12.5.3 |
| Amendment constraints — update not expand | §12.5.4 |

---

*Output Comparison — SKILL.md v1.0*
