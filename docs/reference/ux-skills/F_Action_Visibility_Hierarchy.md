# STANDARD: Action Visibility Hierarchy

**Class:** System standard — not visual, not UX guideline
**Level:** Decision hierarchy (execution contract). Same level as "No manual overrides" in OS, "System-led demand" in primitives.
**Status:** LOCKED
**Enforcement:** Mandatory gate before any visual spec is submitted
**Governing principle:**

> **"UI does not expose features. UI exposes the next required action."**

---

## Why This Is a Standard, Not a Guideline

Variability here breaks the system. If designers decide case-by-case:
- One screen hides important action → missed execution
- Another shows too much → cognitive overload

Result: slower CSP actions, inconsistent behavior, increased support calls, system drift.

This directly violates: **"Self-serve, zero-touch system."**

This is not cosmetic. It sits at the **information flow + rules layer** (high leverage). Changing this affects: behavior speed, compliance, error rate, partner experience.

---

## Rules

### Rule 1: One Primary Action Per Screen

Every screen must have **ONE primary action.**
- Clearly visible
- No competition
- Tied to system-required next step

If the screen has no system-required action → it is an explore surface with zero CTAs. Not every screen needs an action. But no screen gets two competing primary actions.

### Rule 2: Secondary Actions Are State-Driven, Not Feature-Driven

A secondary action is shown on screen **only if:**
- Required for progression (blocks the primary action without it), OR
- Prevents error or loss

**Not shown because:**
- The feature exists
- It might be useful
- It's available in the API
- It was in the previous version

Test: "If I remove this secondary action, does the CSP lose the ability to progress or avoid loss?" If NO → remove.

### Rule 3: Overflow (⋮) Is for Non-Critical Actions Only

**Allowed in overflow:**
- History / records (explore, not execute)
- Settings / preferences
- Help / support
- Navigation to explore surfaces

**Forbidden in overflow:**
- Money actions (withdraw, transfer, payment)
- Compliance actions (verification, KYC, identity)
- State transitions (activate, deactivate, freeze, unfreeze)
- Any action where delay = system consequence

Test: "If the CSP never discovers this overflow item, does the system break or money get stuck?" If YES → it cannot live in overflow. It must be primary or state-driven secondary.

### Rule 4: Visibility Follows System State

The same feature can move between visibility tiers based on system state:

```
PRIMARY   ↔   SECONDARY   ↔   OVERFLOW   ↔   HIDDEN
```

Examples:
- "Add Bank Account" is HIDDEN when account exists, SECONDARY when missing (blocks withdrawal), PRIMARY during onboarding
- "Withdraw" is PRIMARY when ACTIVE, DISABLED when HOLD/FROZEN, HIDDEN for Admin
- "Transfer to Deposit" is PRIMARY on deposit screen, absent from wallet home (not decision-relevant there)

Server drives these transitions (A8). App renders what server sends. No client-side visibility decisions.

### Rule 5: Hesitation > 2 Seconds = Design Failure

If the CSP hesitates for more than 2 seconds on an execution surface, the design has failed.

This cannot be measured directly in spec review. But it is the intent behind every other rule. When evaluating a design, simulate: does the CSP see → recognize → act, or does the CSP see → scan → read → interpret → decide → act?

If the second → the screen has too many competing elements. Apply Rules 1-4 until hesitation is eliminated.

---

## Enforcement Gate

Run on every screen before spec submission. **If answers are unclear → reject design.**

| # | Question | Clear answer required |
|---|----------|---------------------|
| G1 | What is the primary action on this screen? | Exactly one. Named. Tied to system state. |
| G2 | What breaks if user doesn't take it? | Specific consequence. Not "it would be nice." |
| G3 | Why is each secondary action NOT in overflow? | Must cite: "required for progression" or "prevents error/loss." |
| G4 | Why is each overflow item NOT on the primary surface? | Must cite: "non-critical" — no money, compliance, or state transition consequence. |
| G5 | For each element: if system state changes, does its visibility tier change? | If answer is "always visible regardless of state" → suspicious. Review against Rule 4. |

---

## What This Prevents

| # | Failure mode | How this standard prevents it |
|---|-------------|------------------------------|
| 1 | **Feature creep** | Teams keep adding actions → clutter. Rule 2: state-driven, not feature-driven. |
| 2 | **Cognitive overload** | CSP scans instead of acting. Rule 1: one primary, no competition. |
| 3 | **Mis-prioritization** | Low-impact actions steal attention. Rule 3: non-critical → overflow only. |
| 4 | **System drift** | UI stops reflecting system state. Rule 4: visibility follows state. |
| 5 | **Slow execution** | CSP hesitates. Rule 5: 2-second failure test. |

---

## Interaction with UX Skills

This standard sits ABOVE the UX skills in the resolution order:

```
0. Action Visibility Hierarchy    ← THIS STANDARD (system-level)
1. A — Hard Invariants
2. B1-B10 — Surface Doctrine
3. §4 Behavioral Assertions
4. C — Interaction Patterns
5. B11-B20 — Completeness + spacing
6. D — Process Rules
```

When this standard conflicts with any UX skill → this standard wins. No exceptions.

Example: B6 says "two channels." This standard says "money actions forbidden in overflow." If a money action exists and there's no room on the primary surface → the screen needs redesign, not a B6 exception.

---

## Lock Statement

> UI does not expose features.
> UI exposes the next required action.
> Secondary actions exist only when state demands them.
> Overflow holds only what the system tolerates being missed.
> If the CSP hesitates, the design failed.

---

*Action Visibility Hierarchy v1.0 | April 6, 2026*
*Origin: Consultant review of NetBox v2.2 + Wallet v1.0 — cross-module standard, not per-module rule.*
*Enforcement: Mandatory gate (G1-G5) on every visual spec.*
