# DQ Pre-Check
## SKILL.md — Version 1.0

Conforms to AGENT_STACK_FORMAT.md §5.4 (9-section skill format).

---

## Purpose

Gate all design questions before they reach the founder. Only genuine unresolvable questions pass through. Prevents unnecessary interruptions by checking existing sources first.

---

## When

Foundation skill. Invoked by Skills 1-4 whenever a design question arises. Cross-cutting — can fire multiple times per run.

---

## Required Inputs

| Input | Why |
|---|---|
| The design question (from calling skill) | What needs resolution |
| Filled Module Template (§7, §2.3, §2.2) | Check for answers |
| OS documents | Check if OS resolves the question |
| Constitution v2.1 | Check if Constitution resolves the question |

---

## Framework

```
Step 1: Receive design question from calling skill

Step 2: Check Module Template §7 (Non-Scope)
  → IF answer is there → resolved. Template already excluded it.
  → Log: "DQ-XX | [question] | Resolved from §7 | [answer]"

Step 3: Check Module Template §2.3 (What OS does NOT do)
  → IF answer is there → resolved. Explicitly out of scope.
  → Log: "DQ-XX | [question] | Resolved from §2.3 | [answer]"

Step 4: Check Module Template §2.2 (Truth types)
  → IF answer is there → resolved. Field definition answers it.
  → Log: "DQ-XX | [question] | Resolved from §2.2 | [answer]"

Step 5: Check if question is about parameter VALUE (not shape)
  → IF yes → resolved. Use example values. Contract defines shapes, not values.
  → Log: "DQ-XX | [question] | Parameter value — using example | [example]"

Step 6: None of Steps 2-5 apply
  → This is a REAL design question. Surface to founder.
  → Include context: what was checked, why unresolvable.

Step 7: Log resolution
  → All DQ entries accumulate in DQ log across all invocations
  → Format: "DQ-XX | [question] | [resolution source or SURFACED] | [answer or PENDING]"
```

---

## Rules

R1: IF Step 2 resolves → cite §7. Do not surface to founder.
R2: IF Step 3 resolves → cite §2.3. Do not surface to founder.
R3: IF Step 4 resolves → cite §2.2. Do not surface to founder.
R4: IF Step 5 resolves → note "parameter value, using example." Do not surface.
R5: IF Step 6 → surface to founder with context: what was checked, why unresolvable.
R6: IF founder answer contradicts OS → flag as BLOCKED_CONFLICT. Do not silently override OS. Do not silently ignore founder. Both surfaced. Founder resolves.

---

## Output

Either:
- A resolved DQ entry with source citation (question never reaches founder), OR
- A surfaced question to founder with context (what was checked, why unresolvable)

DQ log accumulates across all invocations within the run.

---

## Fail Conditions

| Condition | Severity | Action |
|---|---|---|
| Design question surfaced that Steps 2-5 resolve | S1 | BLOCK (K5) |
| Pre-check skipped entirely | S1 | BLOCK (K5) |
| Founder contradiction not flagged as BLOCKED_CONFLICT | S1 | ABORT |

---

## Does Not Do

- Does not answer design questions itself — only checks if existing sources answer them
- Does not override founder — flags BLOCKED_CONFLICT, founder resolves
- Does not fill contract sections
- Does not decide parameter values — uses examples only
- Does not resolve BLOCKED_CONFLICT

---

## Traceability

| Implements | Source |
|---|---|
| DQ Pre-Check (5-step gate) | SURFACE_CONTRACT_AGENT_INSTRUCTIONS v1.4 DQ section |
| OS authoritative, BLOCKED_CONFLICT | Instructions Hard Rule 6, C14 |
| Measure M8 | Zero resolvable questions surfaced |
| Kill K5 | DQ pre-check bypassed |
| Check C8 | Zero design questions surfaced that Steps 1-4 resolve |

---

*DQ Pre-Check — SKILL.md v1.0*
