# Label Key Registry Builder
## SKILL.md — Version 1.1

Conforms to AGENT_STACK_FORMAT.md §5.4 (9-section skill format).

---

## Purpose

Derive exhaustive label key list from OS enums, events, and parameters. Every key bilingual (Hindi + English). Cross-referenced against Section 1 for completeness.

---

## When

After Response JSON Builder completes Section 1. Uses Section 1 enums as cross-reference.

---

## Required Inputs

| Input | Why |
|---|---|
| Section 1 output (from Skill 1) | Enums and fields to derive keys from |
| Primary/Secondary/Tertiary OS docs (§3/§4, §5) | OS states, events, parameters for key derivation |
| Module Template §2.2 | Truth types for completeness check |
| Module Template §3.2 (blocked reasons) | Hindi blocked reason labels per CTA condition |
| Module Template §3.9 (display format) | Format annotations per value type |

---

## Framework

```
Step 1: Read Section 1
  → Identify all enums, states, reasons, CTAs, badges used in endpoints

Step 2: For each OS state (§3/§4)
  → Create key: [surface].state.[specific]
  → E.g., wallet.state.active

Step 3: For each state reason (OS trigger terms)
  → Create key: [surface].reason.[specific]
  → E.g., wallet.reason.financialHold

Step 4: For each CTA reason (OS withdrawal/transfer/action rules)
  → Create key: [surface].blocked.[specific]
  → E.g., wallet.blocked.notWithdrawalDay

Step 5: For each transaction/entry type (OS §5 / Appendix B)
  → Create key: txn.type.[specific]
  → E.g., txn.type.basePayout

Step 6: For each deposit type (OS cross-ledger events)
  → Create key: deposit.type.[specific]
  → E.g., deposit.type.initialDeposit

Step 7: For each blocked reason from §3.2
  → Create key: [surface].blocked.[specific]
  → Hindi value from §3.2 "If blocked, reason (CSP language)" column
  → English value derived from condition column
  → Every condition that blocks a CTA must have a label key
  → E.g., wallet.blocked.notWithdrawalDay → "आज निकासी का दिन नहीं है" / "Not a withdrawal day"

Step 8: For each display format from §3.9
  → Add format annotation to key metadata (not a separate key)
  → Currency: ₹ + comma-separated, Lakh system for large
  → Rate: ₹X/दिन format
  → Date: DD MMM (Hindi month names)
  → Relative time: "X मिनट/घंटे/दिन पहले"

Step 9: For each UI element (badges, CTAs, navigation)
  → Create key: [surface].badge.[specific], [surface].cta.[specific]
  → E.g., wallet.badge.provisional, wallet.cta.withdraw

Step 8: For each key
  → Provide Hindi value + English value

Step 10: Cross-reference against Section 1
  → Every enum in Section 1 must have corresponding key(s)
  → No orphan keys (key with no Section 1 reference)

Step 11: Output Section 2 of surface-contract.md
```

---

## Rules

R1: IF enum in Section 1 has no corresponding label key → S1 STOP. Add key.
R2: IF label key has no corresponding enum/field in Section 1 → orphan. Remove.
R3: IF field removed from an endpoint → remove its label keys too.
R4: IF OS trigger term used → key specific value matches exact OS term. Never interpret.
R5: IF entry type absent from OS exhaustive table → flag PENDING_CONFIRMATION for the key.
R6: IF new key needed that doesn't trace to OS state/event/parameter → flag as design question, route to DQ Pre-Check.
R7: IF §3.2 blocked reason exists but no label key → S1 STOP. UX Agent cannot show disabled CTA reason without key.
R8: IF §3.9 display format defined but no format annotation on key → S2 FLAG.

---

## Output

Section 2 (Label Key Registry) of surface-contract.md: exhaustive key list with naming convention `[surface].[category].[specific]`, Hindi + English values, cross-referenced against Section 1.

---

## Fail Conditions

| Condition | Severity | Action |
|---|---|---|
| Enum in Section 1 with no label key | S1 | STOP — coverage gap |
| Orphan key (no Section 1 reference) | S2 | FLAG — remove |
| Key uses interpreted term instead of OS term | S1 | STOP |
| Entry type absent from OS, not flagged | S1 | ABORT |
| §3.2 blocked reason without label key | S1 | STOP — UX cannot show reason |
| §3.9 display format without annotation | S2 | FLAG |

---

## Does Not Do

- Does not define JSON endpoints (Skill 1)
- Does not write invariants (Skill 3)
- Does not write behavioral assertions (Skill 4)
- Does not decide key naming beyond the convention `[surface].[category].[specific]`
- Does not invent keys without OS source
- Does not translate OS terms into friendly names for keys

---

## Traceability

| Implements | Source |
|---|---|
| Section 2: Label Key Registry | SURFACE_CONTRACT_AGENT_INSTRUCTIONS v1.4 |
| Naming convention | Instructions §2 Convention |
| Key-to-enum coverage | M4, C4, C19, Conformance check 6 |
| OS term fidelity in keys | C13, Instructions §2 Rules |
| PENDING_CONFIRMATION | M9, C9, Instructions Hard Rule 8 |

---

*Label Key Registry Builder — SKILL.md v1.1*
