# Invariant Compiler
## SKILL.md — Version 1.0

Conforms to AGENT_STACK_FORMAT.md §5.4 (9-section skill format).

---

## Purpose

Derive testable, binary assertions from OS states, transitions, rules, and permissions. Each invariant is one line with OS citation.

---

## When

After Label Key Registry Builder completes. Uses Sections 1-2 as cross-reference.

---

## Required Inputs

| Input | Why |
|---|---|
| Section 1 output (from Skill 1) | Endpoints and fields to derive invariants for |
| Section 2 output (from Skill 2) | Keys for coverage cross-check |
| Primary/Secondary/Tertiary OS docs | States, transitions, rules for invariant derivation |
| Constitution v2.1 (§3) | Permission gates |
| Module Template §6 | Failure modes — each prevented failure = one invariant |

---

## Framework

```
Step 1: From OS §3/§4 (states)
  → Derive invariants for each state's CTA behavior
  → State enum is exhaustive — invariant for completeness

Step 2: From OS §4.5 (if applicable — e.g., withdrawal schedule)
  → Derive invariants for field consistency rules
  → Day/cap/count relationships

Step 3: From OS §4.6 (if applicable — e.g., cross-ledger transfer)
  → Derive invariants for supported methods, atomicity

Step 4: From Constitution §3 (permissions)
  → Derive invariants for Owner vs Admin gates
  → Server-side enforcement, not app-side hiding

Step 5: From Module Template §6 (failure modes)
  → Each prevented failure becomes one invariant

Step 6: From data integrity
  → Derive invariants for ID uniqueness, nullable field rules, display formatting

Step 7: Cross-reference coverage
  → Every state in Section 1 must have ≥1 invariant
  → Every permission gate must have ≥1 invariant
  → Every failure mode in §6 must have ≥1 invariant

Step 8: Output Section 3 of surface-contract.md
```

---

## Rules

R1: IF invariant is not one line → rewrite to one line.
R2: IF invariant is not testable (cannot write automated check) → rewrite or remove.
R3: IF invariant is not binary (has "maybe" or "sometimes") → rewrite to binary.
R4: IF invariant has no OS citation → add citation or remove invariant.
R5: IF a state has no invariant → S2 FLAG — coverage gap.
R6: IF a permission gate has no invariant → S2 FLAG — coverage gap.
R7: IF a failure mode in §6 has no invariant → S2 FLAG.

---

## Output

Section 3 (Invariants) of surface-contract.md: one-line testable binary assertions, each with OS/Constitution citation, covering states, transitions, permissions, failure modes, and data integrity.

---

## Fail Conditions

| Condition | Severity | Action |
|---|---|---|
| Invariant without OS citation | S1 | STOP — must cite source |
| Invariant not testable or not binary | S1 | STOP — rewrite |
| State with zero invariants | S2 | FLAG — coverage gap |
| Permission gate with zero invariants | S2 | FLAG |
| Failure mode (§6) with zero invariants | S2 | FLAG |

---

## Does Not Do

- Does not define JSON endpoints (Skill 1)
- Does not define label keys (Skill 2)
- Does not write behavioral assertions (Skill 4)
- Does not invent invariants without OS/Constitution/Module Template source
- Does not write multi-line invariants
- Does not resolve ambiguous invariants — flags for founder

---

## Traceability

| Implements | Source |
|---|---|
| Section 3: Invariants | SURFACE_CONTRACT_AGENT_INSTRUCTIONS v1.4 |
| Invariant sources | Instructions §3 Sources list |
| Invariant format | M5, C5 |
| Coverage check | C20, Conformance check 7 |
| Permission invariants | Constitution §3, C4 |

---

*Invariant Compiler — SKILL.md v1.0*
