# Response JSON Builder
## SKILL.md — Version 1.1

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
| Filled Module Template (§0.A, §2.2, §2.5, §3.6, §3.7, §3.8, §3.9, §4.1, §4.3, §7) | CSP questions, truth types, data deps, cardinality, volatility, temporal signals, display format, execution mode, permissions, non-scope |
| Primary/Secondary/Tertiary OS docs | OS §3/§4 for enums, §5 for events |
| Constitution v2.1 (pre-loaded in reference/) | Amount formatting (§13), permissions (§3) |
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

Step 8: For each endpoint, add metadata from v1.4/v1.5 sections
  → From §3.6 (Data cardinality): add `_meta.cardinality` per truth type
    - "single" / "list" / "paginated" — UX Agent needs this for layout
  → From §3.7 (Volatility): add `_meta.refresh_strategy` per field
    - "realtime" / "on_event" / "static" — UX Agent needs for refresh logic
  → From §3.8 (Temporal signals): include deadline/date fields explicitly
    - Every temporal signal in §3.8 must appear as a JSON field
    - Format annotation from §3.9 (e.g., "DD MMM Hindi", "relative time")
  → From §3.9 (Display format): add `_meta.display_format` per value field
    - Currency / Integer / Rate / Signed currency / Percentage / Date / Relative time
    - Truncation rule if any

Step 9: For each CTA in endpoint, add execution context
  → From §4.1 (Execution Mode): include `execution_mode` per CTA
    - DIRECT / ACTION_SHEET / DRILLDOWN_REQUIRED
    - Module Template declares mode — this is not a UX decision
  → From §4.3 (Permission matrix): include `permission` per CTA
    - owner_allowed: true/false, admin_allowed: true/false
    - Source citation (Constitution §X)
  → From §3.2 (Blocked reasons): for each CTA, include `blocked_reasons[]`
    - Each reason: condition, reason_display (Hindi), source

Step 10: For data dependencies, add loading order
  → From §2.5 (Data dependency chain): add `_meta.depends_on` per field
    - What must load before this field can display
    - UX Agent needs for skeleton states and progressive disclosure

Step 11: If design question arises
  → Route to Skill 5 (DQ Pre-Check) before surfacing

Step 12: Output Section 1 of surface-contract.md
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
R8: IF temporal signal in §3.8 has no corresponding JSON field → S1 STOP. Add field.
R9: IF CTA in §4.1 has no execution_mode → S1 STOP. Module Template must declare it.
R10: IF §4.3 permission not reflected in CTA → S1 STOP. Add permission gate.
R11: IF §3.2 blocked reason has no label key downstream → flag for Skill 2.
R12: IF §3.6 cardinality missing for a truth type → flag PENDING_CONFIRMATION.
R13: IF §3.7 volatility missing for a field → default to "static", flag for confirmation.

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
| Temporal signal in §3.8 missing from JSON | S1 | STOP — add field |
| CTA without execution_mode from §4.1 | S1 | STOP |
| CTA without permission gate from §4.3 | S1 | STOP |
| Truth type without cardinality metadata | S2 | FLAG |
| Field without volatility/refresh metadata | S2 | FLAG |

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

*Response JSON Builder — SKILL.md v1.1*
