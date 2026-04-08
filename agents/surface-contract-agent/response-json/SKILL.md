# Response JSON Builder
## SKILL.md — Version 1.0

Conforms to AGENT_STACK_FORMAT.md §5.4 (9-section skill format).

---

## Purpose

Define app-facing endpoints with annotated example JSON responses, grouped by CSP questions and screen purpose. Handle GET/POST amount formatting per Constitution §13.

---

## When

First domain skill to execute. After inputs validated.

---

## Required Inputs

| Input | Why |
|---|---|
| Filled Module Template (§0.A, §2.2, §7) | CSP questions for grouping, truth types for fields, non-scope for exclusion |
| Primary/Secondary/Tertiary OS docs | OS §3/§4 for enums, §5 for events |
| Constitution v2.1 (§13) | Amount formatting rules |
| DQ Pre-Check skill (foundation, Skill 5) | Gate for design questions |

---

## Framework

```
Step 1: Read Module Template §0.A — CSP questions
  → These drive endpoint grouping

Step 2: Read Module Template §2.2 — truth types from OS
  → Available fields for endpoints

Step 3: Group related truths into endpoints by screen purpose
  → Each endpoint serves ONE decision or ONE information need
  → Not grouped by OS — grouped by what CSP needs to decide/know

Step 4: For each endpoint, run placement check
  → "Does this field exist in the OS?" — necessary
  → "Does it belong on THIS endpoint?" — also required
  → Check Module Template §7 (non-scope) to exclude

Step 5: For each GET endpoint
  → Define path: /wallet, /wallet/earnings, etc.
  → Write one realistic JSON response
  → Every field annotated with OS source (e.g., [PS §4.4])
  → Every enum lists ALL values from OS §3/§4 — no subset
  → Mark nullable fields explicitly
  → Display-formatted amounts (e.g., "₹12,500")

Step 6: For each enum field
  → Grep OS source for exact enum strings
  → List ALL values — no subset, no invention
  → Use exact OS term — never rename

Step 7: For each POST endpoint
  → Define request JSON (amounts in paise int64)
  → Define success response (display-formatted amounts)
  → Define failure response (paise amounts)
  → Define validation rules table: Gate | Rule | Source | Failure code

Step 8: If design question arises
  → Route to Skill 5 (DQ Pre-Check) before surfacing

Step 9: Output Section 1 of surface-contract.md
```

---

## Rules

R1: IF field not in OS → do not include. Flag if referenced elsewhere.
R2: IF field fails placement check (exists in OS but doesn't serve this endpoint's purpose) → exclude.
R3: IF enum in OS has N values → list all N. No subset.
R4: IF amount field in GET → display-formatted string. IF in POST → paise int64. IF in error → paise.
R5: IF truth type in §2.2 doesn't map cleanly to JSON field → flag as design question, route to DQ Pre-Check.
R6: IF entry type absent from OS exhaustive table → flag PENDING_CONFIRMATION.
R7: IF reason field needed → use exact OS trigger term. Never interpret.

---

## Output

Section 1 (Response JSON) of surface-contract.md: endpoint definitions with annotated example JSON responses and POST validation rules.

---

## Fail Conditions

| Condition | Severity | Action |
|---|---|---|
| Field invented without OS source | S1 | ABORT (K3) |
| Enum subset (not all OS values listed) | S1 | STOP |
| Amount formatting wrong (GET=paise or POST=display) | S1 | STOP |
| Field fails placement check but included | S2 | FLAG |
| Entry type absent from OS, not flagged | S1 | ABORT |

---

## Does Not Do

- Does not define label keys (Skill 2)
- Does not write invariants (Skill 3)
- Does not write behavioral assertions (Skill 4)
- Does not group by OS — groups by screen purpose
- Does not resolve design questions — routes to DQ Pre-Check
- Does not define response envelope/infrastructure fields

---

## Traceability

| Implements | Source |
|---|---|
| Section 1: Response JSON | SURFACE_CONTRACT_AGENT_INSTRUCTIONS v1.4 |
| Amount formatting | Constitution §13 Rule 1, C7 |
| Field naming / OS term fidelity | Instructions Field Naming Rules, C13 |
| Placement check | Instructions Process step 2, Conformance check 4 |
| Enum exhaustiveness | M3, C3, Conformance check 1 |
| PENDING_CONFIRMATION | M9, C9, Instructions Hard Rule 8 |

---

*Response JSON Builder — SKILL.md v1.0*
