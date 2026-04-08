This t# MODULE DESIGN TEMPLATE v1.5

**Status:** LOCKED
**Supersedes:** v1.4
**Amendment principle:** v1.3 §0-§10 are immutable. v1.4 added 8 sections for UX agent completeness. v1.5 adds §0E (Behavioral Constraints) to convert emotional/social friction into structured, enforceable UX obligations. No prior content changed, reworded, or removed.
**Rule:** Every module must pass this template before any design, spec, or build work begins.
**Principle:** Start from user reality to validate relevance. Arrive at system truth to design correctly.

---

## §0. Start Here (Non-Negotiable)

Before writing anything, answer in this order:

**A. User reality (start here):**

> **"What does the CSP need to know or do that they cannot today?"**

Write this in the CSP's language, not system language.
- Bad: "Custody state is not projected to the app layer"
- Good: "CSP doesn't know which devices are costing them money"

**B. System truth (connect here):**

> **"What system truth is invisible today that must become visible + actionable?"**

This must map directly to the user reality above. If the system truth you're exposing doesn't answer the CSP's question → wrong module.

**C. Breakage test:**

> **"What breaks if this module does not exist?"**

Answer from THREE perspectives:
- For CSP: what goes wrong in their daily work?
- For system: what lifecycle fails to complete?
- For behavior: what wrong behavior emerges? (CSP ignores something, mistrusts system, works around it)

If you cannot answer all three → do not proceed.

**D. Scale test:**

> **"How many concurrent instances of this module can one CSP have?"**

Answer with a realistic range (e.g., "1-3 typical, up to 15 at peak"). This determines:
- Whether Home card feed can handle the volume
- Whether card-level design must account for many simultaneous instances
- Whether batch/collapse behavior is needed

If unknown → estimate from field operations, then validate.

---

## §0E. Behavioral Constraints (Structured) [NEW in v1.5]

Functional JTBD defines what the system must do. Behavioral constraints define whether the CSP will actually do it.

**Fill this AFTER §0A-§0D, BEFORE §1.** Every constraint must map to a UX obligation that can be validated by an executable skill. If you can't name the skill → it's prose, not a constraint. Remove it.

### Constraint table

| Constraint Type | Condition (what CSP feels/believes) | UX Obligation (what UI must do) | Primary Skill | Supporting Checks |
|---|---|---|---|---|
| Hesitation | CSP may delay action because ______ | Must surface ______ before CTA | SK40 (Consequence Visibility) | SK15 (2-Second Scan), A2 (Label Reality) |
| Confusion | CSP may misinterpret ______ as ______ | Must clarify ______ inline | SK41 (Contradiction Resolution) | SK5 (Signal Coherence), C8 (Timing) |
| Distrust | CSP may not trust ______ | Must confirm ______ after action | SK42 (Outcome Confirmation) | SK30 (Post-Action Refresh) |
| Wrong mental model | CSP believes ______ instead of ______ | Must reframe via explanation + structure | SK41 (Contradiction Resolution) | SK2 (Label Reality), SK16 (Number Density / B4 structure) |

**Rules:**
- 3-5 constraints per module. Not exhaustive — only the ones that block execution.
- Every row must have all 5 columns filled. Empty UX Obligation = delete the row.
- Constraint Type is fixed: Hesitation, Confusion, Distrust, Wrong mental model. No other types.
- **Wrong mental model ≠ just a label problem.** It requires structural reframing (how information is organized) + explanation (why what CSP believes is incorrect). SK2 alone is not enough — SK41 + B4 structure must also be checked.
- **This section does NOT add UI elements.** It shapes how existing elements are framed, toned, and sequenced.

### How it flows downstream

```
§0E constraint → SC Agent converts to → §4 behavioral assertion → UX Agent applies via → SK40/41/42
```

SC Agent instruction: "For each §0E row, create a §4 behavioral assertion: 'On [surface], [UX obligation] must be satisfied before/after [action]. Primary check: [primary skill]. Also verify: [supporting checks].'"

### Example (NetBox Return)

| Constraint Type | Condition | UX Obligation | Primary Skill | Supporting |
|---|---|---|---|---|
| Hesitation | "अगर वापस किया तो पैसा कटेगा?" — fears penalty | Show "₹20/दिन बंद हो जाएगा" adjacent to return CTA | SK40 | SK15, A2 |
| Confusion | "खाली है फिर भी क्यों कट रहा है?" — empty + charging | Add explanation: "इंस्टॉल नहीं हुआ इसलिए शुल्क जारी" | SK41 | SK5 |
| Distrust | "सच में बंद हो गया?" — doubts system | Success screen: "वापसी पूर्ण — ₹20/दिन बंद हो गया" | SK42 | SK30 |

### Example (Wallet Withdrawal)

| Constraint Type | Condition | UX Obligation | Primary Skill | Supporting |
|---|---|---|---|---|
| Hesitation | "कितना निकाल सकता हूँ?" — unsure of available | AVAILABLE_BALANCE as hero number, above CTA | SK40 | SK15, SK16 |
| Wrong mental model | "सब पैसा मेरा है" — doesn't understand reserved | Show reserved vs available with structural separation + explanation | SK41 | SK2, SK16 (B4) |
| Distrust | "पैसा गया कहाँ?" — withdrawal submitted but no confirmation | Success: "₹5,000 → HDFC ****4521 · प्रक्रिया में · ~24 घंटे" | SK42 | SK30 |

### Gate

**§0E is mandatory for modules with financial or custody actions.** Optional for read-only modules (e.g., Assurance Strip — no CSP action, no friction to address).

If module has state-changing CTAs and §0E is empty → flag as incomplete. Proceed to §1 only after filling.

---

## §1. Objective (LOCK FIRST)

### 1.1 User need (in CSP's words)

> "________________________"

Write what the CSP would say if asked "what do you wish you could see/do?"
- Bad: "I need custody state visibility with lifecycle progression"
- Good: "मुझे पता नहीं कौन सा device खाली पड़ा है और कितना कट रहा है"

### 1.2 One-line system objective

```
[Actor] can see [system truth] and take [system-recognized action] 
to achieve [system outcome], eliminating [specific failure].
```

**Rules:**
- No screens
- No flows
- No UI language
- No feature words
- Only state + action + outcome + failure eliminated

**Connection test:** Does 1.2 directly answer 1.1? If the system objective doesn't solve the user need → wrong objective.

### 1.3 Expanded objective (optional)

Break into:
- What truth becomes visible
- What actions become possible
- What failure is prevented
- What breaks if this module does not exist

---

## §2. System Truth (Source of Module)

### 2.1 Which OS owns this module?

| Role | OS |
|---|---|
| Primary | ______ |
| Secondary (if any) | ______ |

### 2.2 What truth does this OS produce?

List only facts emitted by OS, not interpretations:

| Truth type | What |
|---|---|
| States | |
| Counters | |
| Classifications | |
| Signals | |
| Derived consequences (if visible) | |

### 2.3 What this OS explicitly does NOT do

(Prevents scope creep)

- Does not: ______
- Does not: ______
- Does not: ______

### 2.4 Events (only what matters for this module)

| Event | Why it matters to this module |
|---|---|
| | |

**Rules:**
- Only list events this module depends on or triggers indirectly
- Do NOT list full ESR
- Do NOT define payloads
- Do NOT duplicate build spec

### 2.5 Data dependency chain [NEW in v1.4]

What must be loaded before what? If displaying X requires Y to be loaded first.

| To Display | Requires | From | Why |
|---|---|---|---|
| | | | |

**Source:** OS data model + event dependencies.
**Why this matters:** UX agent cannot design loading sequence, skeleton states, or progressive disclosure without knowing what depends on what.

---

## §3. State Model (Core of Module)

### 3.1 State list (exact)

| State | Meaning (system truth) |
|---|---|
| | |

### 3.2 State → Action mapping (includes sub-conditions) [EXPANDED in v1.4]

| State | Condition | Allowed action | Available? | If blocked, reason (CSP language) | Source |
|---|---|---|---|---|---|
| | [all conditions met] | | YES | — | [OS §X] |
| | [specific condition fails] | | NO | [reason in Hindi] | [OS §X, param] |

**v1.4 addition:** Every condition that blocks an action must have a CSP-facing reason in Hindi. If OS defines a blocking condition but no reason text exists → mark as GAP. The UX agent needs the blocked reason to design disabled states, tooltips, or explanatory messages.

**Rules (v1.3 retained):**
- Only valid transitions
- No advisory actions
- No "nice-to-have" actions

### 3.3 State → Consequence mapping

| State | What happens if no action |
|---|---|
| | |

**This is critical. This is what drives behavior.**

### 3.4 Deadline visibility (per state)

For each state where CSP is the bottleneck (CSP must act), answer: is the governing deadline visible on the Home card or only in drilldown?

| State | CSP is bottleneck? | Deadline on card? | Rationale |
|---|---|---|---|
| | | | |

**Rule:** If CSP must act and a deadline governs that action → deadline should be in the server-sent `reason_display_template` on the Home card. If CSP is waiting (system or customer's turn) → deadline is drilldown-only or hidden. Frontend never computes deadlines locally.

### 3.5 No-action states

Does this module produce any state where CSP has no action? If yes, list each and define how it is communicated.

| No-action state | Why no action | Card behavior |
|---|---|---|
| | | |

**Rules:**
- If no CSP action exists → no primary CTA on card. Not a disabled CTA — absent.
- Card still appears (CSP should know the state exists) but with informational reason line only.
- Prevents UX from adding "placeholder" or "disabled" buttons where no action is valid.

### 3.6 Data cardinality per truth type [NEW in v1.4]

| Truth Type | Cardinality | Bounded? | UX Implication |
|---|---|---|---|
| | 1 | Yes | Card, not list |
| | N | No — grows over time | Paginated list or infinite scroll |
| | Small (2-5) | Yes — per device count | Short list, no pagination |

**Source:** OS data model (§4) + SPR constraints + §0.D scale test.
**Why this matters:** UX agent cannot decide card vs list vs paginated list without knowing how many items to expect. "1 balance" = card. "500 transactions" = paginated list. This is the difference between a completely different screen layout.

### 3.7 Volatility per truth type [NEW in v1.4]

| Truth Type | Changes How Often | Trigger | UX Implication |
|---|---|---|---|
| | On every credit/debit event | [event name] | Real-time or near-real-time refresh |
| | Rare (state change) | [event name] | Refresh on event, not polling |
| | Very rare (CSP action) | CSP-initiated | Static display, refresh on edit |

**Source:** OS event model (§7) + event frequency from ESR.
**Why this matters:** UX agent needs to know what requires real-time refresh (live counters, balances) vs static display (bank account, profile). Designing real-time updates for static data wastes resources. Missing real-time updates for volatile data shows stale information.

### 3.8 Temporal signals [NEW in v1.4]

| Signal | What CSP Needs to See | Source | Display Format |
|---|---|---|---|
| | | [OS param / event timestamp] | [Day name / Date / Relative time / Duration] |

**Source:** OS parameters (SPR), OS event timestamps, OS cycle definitions.
**Why this matters:** UX agent cannot show "next withdrawal day" or "cycle close date" unless the Module Template explicitly surfaces these as temporal signals the screen must display. Without this section, time-related information stays buried in OS parameters.

### 3.9 Display format per value [NEW in v1.4]

| Value | Type | Format | Truncation Rule | Example |
|---|---|---|---|---|
| | Currency | ₹ + comma-separated, no paise | ₹1,00,000+ → "₹1.0L" | ₹12,600 |
| | Integer | Plain number | None | 45 |
| | Rate | ₹X/day | None | ₹2/दिन |
| | Signed currency | +₹X (credit) / -₹X (debit) | Same as currency | +₹300 |
| | Percentage | X% | 1 decimal if < 10% | 87% |
| | Date | DD MMM (Hindi month) | None | 15 अप्रैल |
| | Relative time | "X मिनट/घंटे/दिन पहले" | None | 2 घंटे पहले |

**Source:** OS field definitions + CSP readability (Hindi numerals, Lakh system for large amounts).
**Why this matters:** UX agent cannot design number formatting, currency display, or time presentation without explicit rules. "₹12600" vs "₹12,600" vs "₹12.6K" is a design decision that must be consistent across modules. Defining it here makes it deterministic.

---

## §4. Action Model (Strict)

### 4.1 Allowed actions

| Action | Maps to OS transition | Conditions (all must be true) | CTA Label (semantic key) | Execution Mode |
|---|---|---|---|---|
| | [OS §X] | | [cta.xxx] | DIRECT / ACTION_SHEET / DRILLDOWN_REQUIRED |

**v1.4 addition:** Conditions column captures every prerequisite for the action. Execution Mode declares which UX Rules §4 mode this CTA uses. Module Template declares mode — UX agent enforces, does not choose.

### 4.2 Disallowed actions

Explicitly state:
- No: ______
- No: ______
- No: ______

### 4.3 Action × Permission matrix [NEW in v1.4]

| Action | Owner | Admin | Source |
|---|---|---|---|
| | ✅ / ❌ | ✅ / ❌ | Constitution §X |

**Source:** Constitution §3 (Owner vs Admin permission model).
**Default rule:** If Constitution doesn't explicitly grant permission → Owner-only. Admin gets view, not act.
**Why this matters:** UX agent must design different screens (or different button states) for Owner vs Admin. Without this table, the agent designs one screen and misses permission splits.

---

## §5. Outcome Model (Cross-OS Effects)

### 5.1 Downstream consequences

| Event | Affects which OS | What changes |
|---|---|---|
| | | |

### 5.2 What module SHOWS vs what it OWNS

| Data type | Owner | This module's role |
|---|---|---|
| | | owns / shows (read-only) |

### 5.3 Events that should surface to CSP [NEW in v1.4]

| Event | What CSP Should Know | Urgency | Surface How |
|---|---|---|---|
| | | Low / Medium / High | Ledger entry / Badge change / Banner / Notification |

**Source:** OS event model (§7) — which events are CSP-visible vs system-internal.
**Why this matters:** Not every OS event should reach the CSP's screen. "COMP_CONNECTION_CREDIT_ISSUED" → CSP sees ledger entry (low urgency). "COMPENSATION_POSTURE_CHANGED → FROZEN" → CSP sees state change + banner (high urgency). Without this classification, the UX agent either shows everything (noisy) or guesses which events matter (dangerous).

---

## §6. Failure Modes (Why Module Exists)

List real failures this module prevents:

| Type | Failure |
|---|---|
| Invisible | ______ |
| Delayed | ______ |
| Incorrect | ______ |
| Stuck | ______ |
| Misrouted responsibility | ______ |

### 6.2 Optimistic UI rollback (for DIRECT actions)

For each action with `execution_mode = DIRECT`, answer: what happens if the server rejects after the UI has already updated optimistically?

| DIRECT action | Optimistic UI behavior | On server rejection |
|---|---|---|
| | | |

**Rules:**
- Optimistic UI must reconcile with server truth. UI is never authoritative.
- On rejection: revert to previous card state + show error toast with structured reason.
- If underlying state has changed (e.g., deadline expired during the attempt): revert briefly, then card updates to reflect actual system state (e.g., card disappears if task no longer exists).
- Never leave CSP in a state where UI shows success but system shows failure.

---

## §7. Non-Scope (Hard Boundary)

Write this aggressively:

- Not a ______ module
- Does not handle ______
- Does not compute ______
- Does not decide ______

---

## §8. Success Criteria

### System criteria (module is correct if):

- [ ] Truth is always visible
- [ ] No action ambiguity exists
- [ ] No invisible consequence exists
- [ ] Lifecycle always progresses
- [ ] Same input → same outcome

### User criteria (module is useful if):

- [ ] CSP can answer their daily question within 2 seconds of opening this surface
- [ ] CSP never gets surprised by a consequence they couldn't see
- [ ] CSP always knows what to do next (or that nothing is needed)
- [ ] CSP trusts what they see (no stale data without indication)

---

## §9. Design Principle (1 line)

> "________________________"

---

## §10. Derived Layers (DO AFTER ABOVE)

Only after locking §0-§9 (including v1.4 additions):
- Screens (Visual Spec)
- API contract
- Copy keys
- UX flows
- Deep-links
- Build spec
- Test suite

---

## CRITICAL RULE

> **Modules are NOT features. Modules are interfaces to state machines.**
> If a module does not expose a state or enable a transition → it should not exist.

---

## v1.4 Amendment Summary

| Section | Type | What It Adds |
|---|---|---|
| §2.5 — Data dependency chain | NEW | What must load before what. UX agent needs for loading sequence. |
| §3.2 — Sub-conditions + blocked reasons | EXPANDED | Every blocking condition gets a CSP-facing reason in Hindi. |
| §3.6 — Data cardinality | NEW | 1 vs N vs unbounded. Determines card vs list vs pagination. |
| §3.7 — Volatility | NEW | How often each truth type changes. Determines refresh strategy. |
| §3.8 — Temporal signals | NEW | Dates, deadlines, timestamps the CSP needs to see. |
| §3.9 — Display format | NEW | Currency, count, percentage, time — formatting rules per value. |
| §4.1 — Conditions + Execution Mode | EXPANDED | Prerequisites + DIRECT/ACTION_SHEET/DRILLDOWN_REQUIRED per action. |
| §4.3 — Permission matrix | NEW | Owner vs Admin per action. Source: Constitution §3. |
| §5.3 — CSP-visible events | NEW | Which events surface to CSP and how. |

**All 9 additions are facts the OS already contains.** The template now extracts them explicitly so the UX agent has complete information before designing.

## v1.5 Amendment Summary

| Section | Type | What It Adds |
|---|---|---|
| §0E — Behavioral Constraints | NEW | Converts CSP hesitation, confusion, distrust, and wrong mental models into structured UX obligations that flow through the pipeline (§0E → SC §4 assertion → SK40/41/42). |

**Why:** Functional JTBD ensures correctness. §0E ensures the CSP actually acts. Without it, modules are correct but CSPs hesitate, misunderstand consequences, or don't trust outcomes. UAT gap analysis (31 findings) showed 22% of failures traced to "CSP doesn't understand what happens" — a gap no prior section addressed.

**Gate:** Mandatory for modules with financial or custody actions. Optional for read-only modules.

---

*Module Design Template v1.5 | April 8, 2026 | LOCKED*
*v1.3 content: unchanged. v1.4 additions: 6 new sections, 3 expanded sections. v1.5 addition: §0E Behavioral Constraints.*
