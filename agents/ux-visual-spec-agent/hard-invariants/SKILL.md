# Hard Invariants (A1–A13)

> Conforms to AGENT_STACK_FORMAT.md §5.4

**Skill version:** 1.1
**Class:** A — Hard Invariants
**Source:** UX Agent Skills v2.1

---

## 1. PURPOSE

Enforce the thirteen system truths (A1–A13) that must NEVER be violated in any UX visual spec. These are not preferences, guidelines, or best practices. They are invariants. If any single invariant is violated, the system is broken and the spec must be rejected before any other review occurs.

---

## 2. WHEN

- Before locking any screen spec.
- Before delivering any module spec for build.
- During every UX review pass (first pass, always — before aesthetics, before copy polish, before anything else).
- When reviewing a change request that touches UI layout, copy, financial display, action hierarchy, or token usage.

---

## 3. REQUIRED INPUTS

- Screen spec or wireframe under review.
- Server API contract (fields, types, ordering, flags).
- Token file reference (Home Spec v2.3 §1 / WiomTokens.kt).
- Copy key registry ([COPY_AGENT] keys).
- Current system state model for the screen (what states the server sends).

---

## 4. FRAMEWORK

### A1. Renderer Principle (ALL)

The app is a state-driven renderer. It renders what the server sends. Nothing else.

**App does / App never does:**

| App does | App never does |
|---|---|
| Render server-sent values | Derive state from other fields |
| Display server-sent ₹ values | Compute ₹ from rates × units |
| Show server-ordered lists | Sort, filter, or reorder |
| Map server types to copy keys | Generate text from logic |
| Show/hide per server flags | Decide visibility locally |

**Acceptable client-side computation:** Display math only (e.g., `overflow = total - cap`).

**Missing data rule:** Missing data = "—". Never ₹0. Never blank. Never hide the element.

---

### A2. Labels = Reality, Not System Abstractions (ALL)

The user thinks in physical locations, real-world events, and tangible states. Not in system lifecycle enums.

**Test:** Say the label to the target user in their language. If they ask "मतलब?" → wrong label.

**Wrong / Right table:**

| Wrong (system enum) | Right (user reality) |
|---|---|
| LOCKED_ENFORCEMENT | "Amount held due to issue" |
| PENDING_SETTLEMENT | "Settlement in progress" |
| AWAITING_SLOT_PROPOSAL | "समय चुनें" |

Internal enums must never be exposed directly. Labels describe structure (what IS), not perception (how it FEELS).

**Copy structure patterns (A2-specific subset):**

| Pattern | Structure | Examples |
|---|---|---|
| State badge | [state] only | "खाली", "इंस्टॉल बाकी" |
| Banner message | [state] + [effect] | "समीक्षा — निकासी रुकी" |
| CTA button | [verb] + करें | "वापस करें", "पुष्टि करें" |
| Summary | [magnitude] only | "₹340/दिन कट रहा है" |
| Field label | [what this number is] | "निकालने योग्य", "कुल शेष" |
| Blocked reason | [fact] + [timing] | "आज निकासी का दिन नहीं · अगला: सोमवार" |

**System tone consistency (5 checks):**

| Check | Rule |
|---|---|
| Same register across modules | Both must match user's natural language for that domain |
| No mixed abstraction | Don't use event names for some types and money words for others in the same list |
| CTA grammar uniform | Always [verb]+करें. No exceptions. |
| English terms | Only when universally understood: "NetBox", "UPI". Never: "Custody state", "Settlement cycle". |
| No advisory/emotional language | "कृपया", "ध्यान दें", "बधाई", "जल्दी करें" → never. Show state + consequence. Don't give advice. |

---

### A3. No Contradictory Signals (ALL)

All signals in one visual unit must point the same direction.

**Test:** Do all signals say the same thing? If one says "fix this" and another says "expand this" → split them.

**Stacking rule:** When two visual signals stack (e.g., ⚠ on overdue bg), verify contrast. Shape must carry meaning without color (colorblind-safe, sunlight-safe).

---

### A4. Financial Truth (MONEY)

Backend owns all financial values. Frontend displays. No derived state.

- Never compute balances, eligibility, or settlement state client-side.
- Never hide money state. If held, locked, deducted, or delayed — say so explicitly.
- Never show ambiguous numbers. "₹9,000" is clear. "~₹9,000" is not.
- Certainty on primary surface. Projections in drilldown only.
- Separate money types visually: earnings, deposits, locked funds, deductions.
- Always show direction: credit vs debit.

---

### A5. Token Discipline (ALL)

- Zero hardcoded dp/sp/color outside token file.
- Every Hindi string is a [COPY_AGENT] key.
- Module specs reference tokens, never redefine them.
- Reuse components across modules: same CTA atom everywhere.

**Token governance (lock these):**

| Governance rule | Detail |
|---|---|
| Single source of truth | Tokens live in Home Spec v2.3 §1 and WiomTokens.kt. Nowhere else. |
| Reference, never copy | Module specs say `accent.default` (#D7D3E0), not just #D7D3E0. The name is the contract; the hex is the current value. |
| No token tables in module specs | If a module spec copies the color table from Home §1, there are now two places to update when a color changes. One will be missed. |
| Build quick-reference allowed | Build instructions may include a quick-reference table of tokens USED by that module — but it must say "source of truth is Home v2.3 §1" and must not add, modify, or omit tokens. |
| Missing token protocol | If a module needs a token that doesn't exist: flag it in the spec. Don't invent. Founder decides whether to add it to the master token file. |
| The trap | Flagging a token violation in a comment and shipping anyway. Fix it before delivery. |

---

### A6. Blocked Action Visibility (ALL)

If a user cannot perform an action, the reason AND timing must be explicitly shown.

**Wrong / Right table:**

| Wrong | Right |
|---|---|
| Grey button, no text | "Settlement pending — available Thursday" |
| CTA hidden entirely | CTA visible, disabled, reason below |

---

### A7. Exception Isolation (EXECUTION)

Exception paths ("I can't do this") never appear on execution surfaces (cards). Accessible only through drilldowns.

**Exception link styling:** brand.primary, type.bodySmall (12sp/400). One per drilldown. ≥16dp below primary CTA.

---

### A8. Server Authority (ALL)

Server owns ordering, visibility, action availability, and projection state. Client renders. Client never resolves conflicts, chooses priority, or interprets governance signals.

---

### A9. Spatial Determinism (ALL)

All spacing must be explicitly defined using token names. No implicit gaps. No "auto spacing." No raw dp values in specs.

**Spacing tokens:**

| Token | Value |
|---|---|
| space.sm | 8dp |
| space.md | 12dp |
| space.lg | 16dp |
| space.xl | 24dp |

Every gap in a wireframe must be annotated with a token name.

If spacing is undefined → engineer guesses → layout inconsistency → FAIL.

**Correct / Wrong examples:**

| Status | Example |
|---|---|
| Correct | "space.lg between hero and CTA" |
| Wrong | "16dp between hero and CTA" |
| Wrong | "gap between hero and CTA" |
| Wrong | (no annotation) |

---

### A10. Action Visibility Hierarchy (ALL)

UI does not expose features. UI exposes the next required action. This is a system-level rule, not a design preference.

**Rule 1: ONE primary action per screen.**
Clearly visible. No competition. Tied to system-required next step. If screen has no system-required action (explore surface) → no primary CTA.

**Rule 2: Secondary actions are state-driven, not feature-driven.**
Shown only if required for progression OR prevents error/loss. Not shown because "feature exists."

**Rule 3: Overflow (⋮) is for non-critical user-initiated actions only.**

| Allowed in ⋮ | Forbidden in ⋮ |
|---|---|
| History | Money actions (withdraw, transfer) |
| Settings | Compliance actions (resolve, diagnose) |
| Help | State transitions (dispatch, assign) |
| Profile | |
| Support | |
| Low-frequency user actions | |

If an action involves money, compliance, or state transition → it is primary or secondary. Never overflow.

**Rule 4: Visibility follows system state.**
Same action can move between primary → secondary → hidden based on current state. Server decides. UI renders.

| State | Visibility |
|---|---|
| ACTIVE + eligible | Primary CTA |
| ACTIVE + blocked | Disabled CTA + reason (A6) |
| HOLD / FROZEN | CTA absent |
| No action possible | No CTA. Passive card. (C4) |

**Rule 5:** If user hesitates > 2 seconds before correct action → design failure. Design must make the correct action obvious within 2 seconds of screen render (B2).

**UX review gate (before locking any screen):**

1. What is the primary action on this screen?
2. What breaks if user doesn't take it?
3. Why is each visible action NOT in overflow?

**Decision test (for every action on every screen):**

| Question | Consequence |
|---|---|
| Q1. Does this action change system state now? | YES → continue. NO → secondary or overflow. |
| Q2. Is this action required now by current system state? | YES → must be in main flow. NO → may be secondary. |
| Q3. Does failure to act create loss, blockage, or delay now? | YES → surface higher. |
| Q4. Does the system already know this action is needed? | YES → do not make the user discover it. |
| Q5. Is there already another primary action path on this screen? | YES → do not add a second. Integrate or reprioritize. |
| Q6. Would a low-exploration actor find this without searching? | NO + action is required → design fails. |

If answers are unclear → reject design.

---

### A11. SC §2 Label Key Immutability (ALL)

The Visual Spec must use every label key exactly as spelled in Surface Contract §2. No renaming, no shortening, no parallel keys for the same data point.

**Rules:**
- Every key referenced in the Visual Spec must exist in SC §2 or be listed as a PC (Pending Confirmation).
- IF the layout constraint makes a label too long → flag it as a PC. Do not invent a new key.
- IF the spec references `wallet.label.remainingShort` but SC §2 only has `wallet.label.remaining` → PC. Build blocker until SC is amended or key is reconciled.

**§0 Governance line (mandatory in every Visual Spec output):**

> Label discipline: Every key referenced in this spec must exist in SC §2 or be listed as a PC. Any key not in SC §2 that touches a system state or data field = build blocker until SC is amended or keys are reconciled.

**Build checklist gate:** Before build starts, run a diff of keys referenced in the Visual Spec against SC §2. Any key in the Visual Spec not in SC §2 that touches a system state or data field = build blocker.

---

### A12. New Keys Require SC Amendment (ALL)

If the Visual Spec needs a label that doesn't exist in SC §2 (e.g., "PAUSED" pill, "value.today", flow-specific strings), it must raise a PC identifying the gap. The SC gets amended via the amendment process before the Visual Spec uses the key.

**Visual Spec §14 exception:** §14 is permitted ONLY for keys that are 100% frontend with zero backend dependency — pure copy strings like `withdraw.title`, `withdraw.next`.

**Any key that maps to a system state, system enum, or data field must be in the SC.** Not in §14. Not in a local override. In the SC.

| Key type | Where it lives | Example |
|---|---|---|
| Maps to system state | SC §2 (mandatory) | `wallet.state.hold`, `wallet.state.frozen` |
| Maps to system enum | SC §2 (mandatory) | `txn.type.basePayout`, `deposit.type.initialDeposit` |
| Maps to data field | SC §2 (mandatory) | `wallet.label.availableBalance` |
| Pure frontend copy, zero backend dependency | Visual Spec §14 (permitted) | `withdraw.title`, `withdraw.next` |

---

### A13. State Label Decisions Are OS Decisions (ALL)

The choice to show "PAUSED" instead of "On Hold"/"Frozen" is a copy decision that the Copy Agent owns — and it must be expressed through an SC label key, not a hardcoded string.

**The correct path:**
1. Keep `wallet.state.hold` and `wallet.state.frozen` in SC §2.
2. Tell Copy Agent to produce "रुका हुआ" / "PAUSED" as the Hindi/English value for both.
3. The key is the contract. The string is the copy.
4. UX must not bypass the key.

**IF the Visual Spec shows a display string that differs from the SC key's English value** (like "PAUSED" for HOLD/FROZEN) → that is a deliberate override. It must be:
- Declared as a PC
- The Copy Agent must be told explicitly

---

### Pre-Lock Validation Checks (A11-A13 enforcement)

**Check 1: Mandatory Enum Coverage**

Before the Visual Spec is marked ready, the UX agent must produce a table showing every enum value from every SC §1 field — and confirm each has:
- A designed layout, OR
- An explicit "not shown — SC §7 non-scope" declaration with a reason

No implicit omissions. If an enum value exists in SC §1 and has no visual spec and no explicit exclusion → spec is incomplete.

**Check 2: Transaction Row Coverage**

Every entry type in SC §2.6 and §2.7 must have an annotated row variant — not just examples. If the row shape is identical across types, say so explicitly. If special fields (`conditionRef`, `netboxId`, `correctionRef`) appear for a type, show how they render.

**Check 3: Label Key Citation for Pills**

Every status pill must cite the SC §2 key it renders. Not the display string. If the display string differs from the SC key's English value (like PAUSED for HOLD/FROZEN), that is a deliberate override — it must be declared as a PC and the Copy Agent must be told explicitly.

---

## 5. RULES

- IF a spec displays any value not sent by the server → REJECT (A1 violated).
- IF a spec computes ₹ from rates × units client-side → REJECT (A1 violated).
- IF a spec sorts, filters, or reorders a server-sent list → REJECT (A1 violated).
- IF a spec hides an element due to missing data instead of showing "—" → REJECT (A1 violated).
- IF a spec shows ₹0 for missing data → REJECT (A1 violated).
- IF a label uses an internal enum name directly → REJECT (A2 violated).
- IF a label would prompt "मतलब?" from target user → REJECT (A2 violated).
- IF a CTA does not follow [verb]+करें grammar → REJECT (A2 violated).
- IF copy uses advisory/emotional language ("कृपया", "ध्यान दें", "बधाई", "जल्दी करें") → REJECT (A2 violated).
- IF signals in a single visual unit point in different directions → REJECT (A3 violated).
- IF a stacked visual signal relies on color alone without shape → REJECT (A3 violated).
- IF a spec computes balances, eligibility, or settlement state client-side → REJECT (A4 violated).
- IF a spec hides a held, locked, deducted, or delayed money state → REJECT (A4 violated).
- IF a spec shows an ambiguous financial number (e.g., "~₹9,000") on primary surface → REJECT (A4 violated).
- IF a spec shows projections on primary surface instead of drilldown → REJECT (A4 violated).
- IF a spec does not separate money types visually → REJECT (A4 violated).
- IF a spec does not show credit vs debit direction → REJECT (A4 violated).
- IF a spec contains a hardcoded dp/sp/color value outside the token file → REJECT (A5 violated).
- IF a Hindi string is not a [COPY_AGENT] key → REJECT (A5 violated).
- IF a module spec redefines a token instead of referencing it → REJECT (A5 violated).
- IF a module spec copies the token table from Home §1 → REJECT (A5 violated).
- IF a module spec invents a new token without flagging it → REJECT (A5 violated).
- IF a token violation is flagged in a comment but not fixed → REJECT (A5 violated).
- IF a disabled action does not show reason AND timing → REJECT (A6 violated).
- IF a blocked CTA is hidden instead of shown disabled with explanation → REJECT (A6 violated).
- IF an exception path appears on a card/execution surface → REJECT (A7 violated).
- IF an exception link does not use brand.primary / type.bodySmall (12sp/400) → REJECT (A7 violated).
- IF client-side logic resolves conflicts, chooses priority, or interprets governance signals → REJECT (A8 violated).
- IF any spacing in a wireframe uses a raw dp value instead of a token name → REJECT (A9 violated).
- IF any gap in a wireframe is unannotated → REJECT (A9 violated).
- IF a screen has more than one primary CTA → REJECT (A10 violated).
- IF a money/compliance/state-transition action is placed in overflow (⋮) → REJECT (A10 violated).
- IF a secondary action is shown because "feature exists" rather than state-driven need → REJECT (A10 violated).
- IF user would need > 2 seconds to identify correct action → REJECT (A10 violated).
- IF answers to the 6-question decision test are unclear for any action → REJECT design.
- IF a Visual Spec references a label key not in SC §2 and that key maps to a system state/enum/data field → REJECT (A11 violated). Must be PC or SC amendment.
- IF a Visual Spec renames, shortens, or creates a parallel key for an SC §2 key → REJECT (A11 violated).
- IF a Visual Spec uses a key in §14 that maps to a system state, enum, or data field → REJECT (A12 violated). Must be in SC §2.
- IF a new label key is needed and no PC is raised → REJECT (A12 violated).
- IF a status pill shows a display string without citing its SC §2 key → REJECT (A13 violated).
- IF a display string differs from SC key's English value without a declared PC → REJECT (A13 violated).
- IF UX decides state label text instead of routing through SC key + Copy Agent → REJECT (A13 violated).
- IF any SC §1 enum value has no designed layout AND no explicit "not shown — SC §7 non-scope" declaration → REJECT (enum coverage check failed).
- IF any SC §2.6/§2.7 entry type has no annotated row variant → REJECT (transaction row coverage failed).
- IF build starts without a diff of Visual Spec keys against SC §2 → REJECT (build checklist gate failed).

---

## 6. OUTPUT

For each screen reviewed, produce:

- **Verdict:** PASS or REJECT.
- **Violations list:** Each violation cites the invariant ID (A1–A10), the specific sub-rule, and the exact element in the spec that violates it.
- **No partial passes.** If any single invariant is violated, the entire screen is REJECT.
- **Fix directive:** For each violation, state what must change (not how to design it — that is the spec agent's job).

---

## 7. FAIL CONDITIONS

- Reviewing aesthetics, layout preference, or copy tone before all 10 invariants pass.
- Issuing a PASS with any known violation flagged as "minor" or "can fix later."
- Skipping an invariant because the screen "doesn't seem to need it."
- Accepting a spec that flags a violation in a comment but ships without fixing it.
- Treating any invariant as a recommendation instead of a hard gate.

---

## 8. DOES NOT DO

- Does not design screens or propose layouts.
- Does not write copy (that is [COPY_AGENT]).
- Does not define new tokens (that is Founder decision via token governance).
- Does not evaluate aesthetic quality, visual polish, or brand feel.
- Does not assess information architecture or navigation flow (that is Class B / Class C).
- Does not make trade-offs. Invariants are not negotiable.

---

## 9. TRACEABILITY

| Invariant | Source | Applies to |
|---|---|---|
| A1 | UX Agent Skills v2.1, Renderer Principle | ALL modules |
| A2 | UX Agent Skills v2.1, Labels = Reality | ALL modules |
| A3 | UX Agent Skills v2.1, No Contradictory Signals | ALL modules |
| A4 | UX Agent Skills v2.1, Financial Truth | MONEY modules |
| A5 | UX Agent Skills v2.1, Token Discipline | ALL modules |
| A6 | UX Agent Skills v2.1, Blocked Action Visibility | ALL modules |
| A7 | UX Agent Skills v2.1, Exception Isolation | EXECUTION modules |
| A8 | UX Agent Skills v2.1, Server Authority | ALL modules |
| A9 | UX Agent Skills v2.1, Spatial Determinism | ALL modules |
| A10 | UX Agent Skills v2.1, Action Visibility Hierarchy | ALL modules |
| A11 | Founder directive, SC §2 Label Key Immutability | ALL modules |
| A12 | Founder directive, New Keys Require SC Amendment | ALL modules |
| A13 | Founder directive, State Labels Are OS Decisions | ALL modules |
