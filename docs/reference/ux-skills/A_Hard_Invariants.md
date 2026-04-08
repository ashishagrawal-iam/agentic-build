## Class A — Hard Invariants

**If you violate any of these, the system is broken. Not "bad design" — broken.**

### A1. Renderer principle `ALL`

The app is a state-driven renderer. It renders what the server sends. Nothing else.

| App does | App never does |
|---|---|
| Render server-sent values | Derive state from other fields |
| Display server-sent ₹ values | Compute ₹ from rates × units |
| Show server-ordered lists | Sort, filter, or reorder |
| Map server types to copy keys | Generate text from logic |
| Show/hide per server flags | Decide visibility locally |

Acceptable client-side computation: display math only (`overflow = total - cap`).

Missing data = "—". Never ₹0. Never blank. Never hide the element.

### A2. Labels = reality, not system abstractions `ALL`

The user thinks in physical locations, real-world events, and tangible states. Not in system lifecycle enums.

**Test:** Say the label to the target user in their language. If they ask "मतलब?" → wrong label.

| Wrong | Right |
|---|---|
| `LOCKED_ENFORCEMENT` | "Amount held due to issue" |
| `PENDING_SETTLEMENT` | "Settlement in progress" |
| `AWAITING_SLOT_PROPOSAL` | "समय चुनें" |

Internal enums must never be exposed directly. Labels describe structure (what IS), not perception (how it FEELS).

**Copy structure patterns (UX agent must know these for layout sizing):**

| Context | Pattern | Example |
|---|---|---|
| State badge | [state] only | "खाली", "इंस्टॉल बाकी" |
| Banner message | [state] + [effect] | "समीक्षा — निकासी रुकी" |
| CTA button | [verb] + करें | "वापस करें", "पुष्टि करें" |
| Summary | [magnitude] only | "₹340/दिन कट रहा है" |
| Field label | [what this number is] | "निकालने योग्य", "कुल शेष" |
| Blocked reason | [fact] + [timing] | "आज निकासी का दिन नहीं · अगला: सोमवार" |

**System tone consistency (across all modules):**

| Check | Rule |
|---|---|
| Same register across modules | Both must match user's natural language for that domain |
| No mixed abstraction | Don't use event names for some types and money words for others in the same list |
| CTA grammar uniform | Always [verb]+करें. No exceptions. |
| English terms | Only when universally understood: "NetBox", "UPI". Never: "Custody state", "Settlement cycle". |
| No advisory/emotional language | "कृपया", "ध्यान दें", "बधाई", "जल्दी करें" → never. Show state + consequence. Don't give advice. |

### A3. No contradictory signals `ALL`

All signals in one visual unit must point the same direction.

**Test:** Do all signals say the same thing? If one says "fix this" and another says "expand this" → split them.

**Stacking rule:** When two visual signals stack (e.g., ⚠ on overdue bg), verify contrast. Shape must carry meaning without color (colorblind-safe, sunlight-safe).

### A4. Financial truth `MONEY`

Backend owns all financial values. Frontend displays. No derived state.

- Never compute balances, eligibility, or settlement state client-side
- Never hide money state. If held, locked, deducted, or delayed — say so explicitly
- Never show ambiguous numbers. "₹9,000" is clear. "~₹9,000" is not
- Certainty on primary surface. Projections in drilldown only.
- Separate money types visually: earnings, deposits, locked funds, deductions
- Always show direction: credit vs debit

### A5. Token discipline `ALL`

- Zero hardcoded dp/sp/color outside token file
- Every Hindi string is a `[COPY_AGENT]` key
- Module specs reference tokens, never redefine them
- Reuse components across modules: same CTA atom everywhere

**Token governance (lock these):**
- **Single source of truth:** Tokens live in Home Spec v2.3 §1 and WiomTokens.kt. Nowhere else.
- **Reference, never copy.** Module specs say `accent.default` (#D7D3E0), not just #D7D3E0. The name is the contract; the hex is the current value.
- **No token tables in module specs.** If a module spec copies the color table from Home §1, there are now two places to update when a color changes. One will be missed.
- **Build instructions may include a quick-reference table** of tokens USED by that module — but it must say "source of truth is Home v2.3 §1" and must not add, modify, or omit tokens.
- **If a module needs a token that doesn't exist:** flag it in the spec. Don't invent. Founder decides whether to add it to the master token file.
- **The trap:** Flagging a token violation in a comment and shipping anyway. Fix it before delivery.

### A6. Blocked action visibility `ALL`

If a user cannot perform an action, the reason AND timing must be explicitly shown.

| Wrong | Right |
|---|---|
| Grey button, no text | "Settlement pending — available Thursday" |
| CTA hidden entirely | CTA visible, disabled, reason below |

### A7. Exception isolation `EXECUTION`

Exception paths ("I can't do this") never appear on execution surfaces (cards). Accessible only through drilldowns.

**Exception link styling:** `brand.primary`, `type.bodySmall` (12sp/400). One per drilldown. ≥16dp below primary CTA.

### A8. Server authority `ALL`

Server owns ordering, visibility, action availability, and projection state. Client renders. Client never resolves conflicts, chooses priority, or interprets governance signals.

### A9. Spatial determinism `ALL`

All spacing must be explicitly defined using token names. No implicit gaps. No "auto spacing." No raw dp values in specs.

**Rules:**
- Use spacing tokens only: `space.sm` (8dp), `space.md` (12dp), `space.lg` (16dp), `space.xl` (24dp)
- Every gap in a wireframe must be annotated with a token name
- If spacing is undefined → engineer guesses → layout inconsistency → FAIL

```
Correct: "space.lg between hero and CTA"
Wrong:   "16dp between hero and CTA"
Wrong:   "gap between hero and CTA"
Wrong:   (no annotation)
```

### A10. Action visibility hierarchy `ALL`

**UI does not expose features. UI exposes the next required action.**

This is a system-level rule, not a design preference. Variability here breaks execution speed, increases confusion, and degrades the system.

**Rule 1: ONE primary action per screen.**
- Clearly visible. No competition. Tied to system-required next step.
- If screen has no system-required action (explore surface) → no primary CTA.

**Rule 2: Secondary actions are state-driven, not feature-driven.**
- Shown only if required for progression OR prevents error/loss.
- Not shown because "feature exists."

**Rule 3: Overflow (⋮) is for non-critical user-initiated actions only.**

| Allowed in ⋮ | Forbidden in ⋮ |
|---|---|
| History, settings, help | Money actions (withdraw, transfer) |
| Profile, support | Compliance actions (resolve, diagnose) |
| Low-frequency user actions | State transitions (dispatch, assign) |

If an action involves money, compliance, or state transition → it is primary or secondary. Never overflow.

**Rule 4: Visibility follows system state.**
Same action can move between primary → secondary → hidden based on current state. Server decides. UI renders.

| State | Action visibility |
|---|---|
| ACTIVE + eligible | Primary CTA |
| ACTIVE + blocked | Disabled CTA + reason (A6) |
| HOLD / FROZEN | CTA absent |
| No action possible | No CTA. Passive card. (C4) |

**Rule 5: If user hesitates > 2 seconds before correct action → design failure.**
Cannot measure directly pre-deployment. But this is the intent. Design must make the correct action obvious within 2 seconds of screen render (B2).

**UX review gate (before locking any screen):**
1. What is the primary action on this screen?
2. What breaks if user doesn't take it?
3. Why is each visible action NOT in overflow?

**Decision test (for every action on every screen):**

```
Q1. Does this action change system state now?
    YES → continue. NO → secondary or overflow.

Q2. Is this action required now by current system state?
    YES → must be in main flow. NO → may be secondary.

Q3. Does failure to act create loss, blockage, or delay now?
    YES → surface higher.

Q4. Does the system already know this action is needed?
    YES → do not make the user discover it.

Q5. Is there already another primary action path on this screen?
    YES → do not add a second. Integrate or reprioritize.

Q6. Would a low-exploration actor find this without searching?
    NO + action is required → design fails.
```

If answers are unclear → reject design.

---
