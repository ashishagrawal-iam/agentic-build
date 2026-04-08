# Module Design Agent — Shared Context
## Version 1.1

Implementation context per AGENT_STACK_FORMAT.md §5.3. Format definitions live in AGENT_STACK_FORMAT.md — not restated here.

---

## Domain

- **Product:** CSP App — structured execution interface for Wiom CSP operations
- **Users:** Founder, product leads defining module designs for CSP app modules
- **Output:** Filled Module Design Template v1.4 (§0-§9) — the complete module contract consumed by backend (API endpoints) and frontend (UX Agent decides screens/navigation)
- **Language:** Module design uses system language. §0.A and §1.1 use CSP language (Hindi-English mix typical).

---

## Downstream Chain

```
Module Design Agent → Surface Contract Agent → UX Agent (Visual Spec)
module-design.md       surface-contract.md      visual-spec.md
Lock before next       Lock before next          Lock before build
```

This agent is step 1 of 3. Its output must be locked before the Surface Contract Agent can consume it.

---

## Key Decisions Already Locked

| Decision | Source | Impact on this agent |
|---|---|---|
| Template structure is §0-§9 + §10 (not filled) | Module Design Template v1.4 | Agent fills exactly §0-§9 |
| States come from OS enum — no invention | Template v1.4 + Instructions Rule 1 | Every §3.1 entry verified against OS |
| Actions come from OS transitions — no invention | Template v1.4 + Instructions Rule 2 | Every §4.1 entry verified against OS |
| Permissions from Constitution §3 — Owner/Admin/Technician | Constitution v2.1 §3 | All permission decisions cite §3 |
| No business logic in app | Constitution v2.1 §13 Rule 1 | Agent never defines app-side computation |
| Amount formatting: GET=display, POST=paise | Constitution v2.1 §13 | All amount fields follow this rule |
| OS is authoritative over founder instructions | Instructions Rule 13 | If conflict, follow OS, flag discrepancy |
| OS docs must be LOCKED | Instructions + K1 | Unlocked OS → ABORT |
| DQ pre-check mandatory before founder questions | Instructions DQ section | 5-step gate, only Step 5 reaches founder |
| OS_Index is routing only, not source of truth | Layer 1 input classification | Agent uses index to find OS, then loads full OS |
| Amendment mode: full re-derive, not selective patch | §12.5.2 | All sections re-derived from new OS, then changes classified |
| Amendment mode: founder decisions preserved unless human overrides | §12.5.1 Step 6 | FOUNDER_OVERRIDE requires explicit human resolution |

---

## Amendment Mode Context

This agent supports amendment mode per AGENT_STACK_FORMAT.md §12.5.

**Changeable inputs** (most likely to trigger amendments):
- Primary OS document (e.g., Payment_Settlement_OS v3_1 → v3_3)
- Secondary/Tertiary OS documents (new LOCKED versions)
- ESR (new LOCKED version)

**Amendment flow:** input-diff → os-mapping → os-loading → template-filling → output-comparison → validation

**Founder decisions are critical:** Module design runs involve founder decisions (especially in §3.5 no-action states, §0.C breakage test, §7 non-scope). ORIGINAL LOG should always be provided when available.

---

## Canonical Sources

| Data type | Where to find it |
|---|---|
| State enums | Primary OS §4 (state tables) |
| Transitions/actions | Primary OS §4 (transition rules) |
| Permissions (Owner/Admin/Technician) | Constitution v2.1 §3 |
| Architecture rules | Constitution v2.1 §13 |
| OS ownership mapping | OS_Index.md (pre-loaded in reference/) |
| Event payloads | ESR v2.26 LOCKED (pre-loaded in reference/) |
| Cross-OS consequences | Secondary/Tertiary OS docs |
| Template structure | Module Design Template v1.4 |

---

*Module Design Agent — Shared Context v1.1*
