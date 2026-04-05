# Skill 009: Surface Contract v1.0→v1.1 — Four Fixes and Their Root Causes

**Date:** 2026-04-05
**Task:** Fix walletStateReason (exact OS terms), display-formatted amounts, remove compensationPosture, remove depositPool from /wallet

## What Was Done

1. Replaced invented walletStateReason values with exact OS trigger terms
2. Changed GET response amounts to display-formatted strings, kept POST request amounts as paise
3. Removed compensationPosture field + §2.9 labels + INV-SC-39/40
4. Removed depositPool from GET /wallet (stays in GET /wallet/deposit)
5. Updated all affected invariants (INV-SC-02, 04-07, 14, 48, 54)

## Root Cause Analysis

| Fix | What I did wrong | Why | Process gap |
|-----|-----------------|-----|-------------|
| walletStateReason | Used interpretive names (FPV_INVESTIGATION) instead of exact OS terms (FINANCIAL_HOLD) | Treated reason field as UX explanation instead of OS mirror | **No rule** said "reason fields must use exact OS trigger terms, not interpretations" |
| Display-formatted amounts | Used paise everywhere | Defaulted to backend convention without checking Constitution §13 | **Didn't read all relevant Constitution sections.** Input said "§3 permissions" — I stopped there. |
| compensationPosture on /wallet | Added "helpful context" that doesn't belong on this screen | Module §5.2 says it's "read-only context" but I didn't ask "context for WHICH screen?" | **Placement check missing.** Verified the field exists in OS — didn't verify it belongs on THIS endpoint. |
| depositPool on /wallet | Put everything on home screen | Didn't check Visual Spec. Module §7 says wallet home is "decision surface: withdraw or not" — deposit doesn't serve that decision. | **Screen purpose not enforced.** Each endpoint should serve one decision. Extra data = clutter. |

## Skills Used

| Skill | How It Was Applied |
|-------|-------------------|
| **OS term fidelity** | walletStateReason now uses FINANCIAL_HOLD (Comp OS §3) and EXIT_TRIGGERED (Exit OS S5). When two states map to one Comp posture (SETTLED), use the distinguishing OS — Exit OS lifecycle terms. |
| **Amount formatting split** | GET = display-formatted ("₹12,500"), POST = paise (int64), Error = paise. Three contexts, three formats. Constitution §13 Rule 1 is the authority. |
| **Screen-purpose enforcement** | Wallet Home answers: "can I withdraw? how much? when?" Nothing else belongs there. Deposit info → /wallet/deposit. Comp posture → Earnings. |
| **Multi-section edit discipline** | One fix touches JSON + labels + invariants + comments. All four must change together or the contract becomes internally inconsistent. |

## New Rules (added to agent instructions)

1. **Reason fields mirror OS trigger terms, not interpretations.** If the OS says FINANCIAL_HOLD, the API says FINANCIAL_HOLD. Never translate to FPV_INVESTIGATION.
2. **Read entire Constitution, not just cited sections.** Input may say "Constitution §3" but §13 also applies. Scan all sections for relevance.
3. **Every field must pass a placement check.** "Does this field exist in the OS?" is necessary. "Does it belong on THIS endpoint?" is also required. Check Module §7 (non-scope) and screen purpose.
4. **GET = display-formatted, POST = paise, Error = paise.** Server owns currency formatting.

## Lessons Learned

1. "Helpful context" is scope creep in disguise. If a field doesn't serve the screen's decision, it doesn't belong.
2. When two OS states map to the same upstream posture (SETTLING/CLOSED both → COMP_STATE_SETTLED), find the distinguishing OS and use its terms.
3. Conformance review should check placement and representation, not just traceability.
