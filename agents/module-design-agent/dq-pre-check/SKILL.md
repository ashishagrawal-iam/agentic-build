# DQ Pre-Check
## SKILL.md — Version 1.0

Conforms to AGENT_STACK_FORMAT.md §5.4 (9-section skill format).

---

## Purpose

Gate all design questions before they reach the founder. Only genuine unresolvable questions pass through. Prevents unnecessary interruptions by checking existing sources first.

---

## When

Triggered by Skill 3 (Template Filling) whenever a design question arises during §0-§9 filling. Cross-cutting — can fire multiple times per run. Foundation skill — loaded first, invoked as needed.

---

## Required Inputs

| Input | Why |
|---|---|
| The design question (from Skill 3) | What needs resolution |
| Module Design Template v1.3 (filled so far) | Check §7, §2.3, §2.2 for answers |
| Loaded OS documents (from Skill 2) | Check if OS resolves the question |
| Constitution v2.1 | Check if Constitution resolves the question |

---

## Framework

```
Step 1: Receive design question from Skill 3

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
  → Include context: what was checked, why it's unresolvable.

Step 7: Log resolution
  → All DQ entries accumulate in DQ log across all invocations
  → Format: "DQ-XX | [question] | [resolution source or SURFACED] | [answer or PENDING]"
```

---

## Rules

R1: IF Step 2 resolves → cite §7 reference. Do not surface to founder.
R2: IF Step 3 resolves → cite §2.3 reference. Do not surface to founder.
R3: IF Step 4 resolves → cite §2.2 reference. Do not surface to founder.
R4: IF Step 5 resolves → note "parameter value, using example." Do not surface to founder.
R5: IF Step 6 → surface to founder with context: what was checked (Steps 2-5), why unresolvable.
R6: IF founder answer to a Step 6 question contradicts OS → follow OS. Flag discrepancy. Log.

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
| Design question surfaced that Steps 2-5 resolve | S1 | BLOCK (K6) — run pre-check properly |
| Pre-check skipped entirely | S1 | BLOCK (K6) |
| Founder answer contradicts OS, not flagged | S1 | ABORT — OS authority violated |

---

## Does Not Do

- Does not answer design questions itself — only checks if existing sources answer them
- Does not override founder — flags discrepancy, follows OS
- Does not fill template sections
- Does not decide parameter values — uses examples only
- Does not resolve JUDGMENT items — only gates design questions

---

## Traceability

| Implements | Source |
|---|---|
| DQ Pre-Check (5-step gate) | MODULE_TEMPLATE_AGENT_INSTRUCTIONS v1.4 DQ section |
| OS over founder | Instructions Rule 13, C13 |
| Measure M7 | Zero resolvable questions surfaced |
| Kill K6 | DQ pre-check bypassed |
| Check C7 | Zero design questions surfaced that Steps 1-4 resolve |

---

*DQ Pre-Check — SKILL.md v1.0*
