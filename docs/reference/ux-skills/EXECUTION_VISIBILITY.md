# Execution Visibility — Reference Document

**Source:** Consultant review of NetBox Visual Spec v2.2
**Status:** Reference. Operationalizes A10 + B6. Not a separate rule set.
**Read when:** Deciding action placement on any execution surface.

---

## Core Principle

**UI does not expose features. UI exposes the next required action.**

Required actions are surfaced, not discovered.
If the system knows the action is needed, the user must not search for it.

---

## Visibility Tiers

### Tier 1 — Main Flow

State-changing now. Money-affecting now. Custody-affecting now. Blocking progression now. Time-sensitive now. Required by current system state.

Examples: withdraw money, return device, accept return, resolve compliance step, dispatch technician.

### Tier 2 — Secondary Visible

Useful but not currently required. Subordinate inline elements, drilldown rows, lower-priority cards.

Examples: deposit breakdown, carry fee details, device history, batch prep.

### Tier 3 — Overflow (⋮)

Non-critical. Non-blocking. Exploratory. Administrative. Infrequent. Safe to defer.

Examples: inventory, history, settings, help, request new (when no system requirement).

---

## Dynamic Visibility

Same action moves between tiers based on state:

| Action | When non-critical | When required |
|---|---|---|
| Add to deposit | Overflow | Main flow (issuance blocked) |
| Accept return | Hidden | Main flow card (pending return exists) |
| Inventory | Overflow | Never primary (unless system requires review) |

**Visibility follows state, not feature.**

---

## Hard Prohibitions

Never in overflow when required now:
- Money state transitions
- Custody state transitions
- Eligibility state transitions
- Routing confirmations
- Actions required for next step

Overflow must never contain:
- The only path to a required state change
- A second primary path competing with main flow
- Actions the user must search to find

---

## Decision Test

For every action:

1. Changes system state now? → YES: continue. NO: can be secondary.
2. Required now by current state? → YES: main flow. NO: secondary.
3. Failure to act = loss/blockage/delay now? → YES: surface higher.
4. System knows it's needed? → YES: don't make user discover it.
5. Already a primary action path on this screen? → YES: don't add second.
6. Low-exploration actor finds it without searching? → NO + required: design fails.

---

## Context Binding

Actions appear where the decision is made.

Wrong: state in feed, action in global menu.
Right: state + action on same card.

---

## One Dominant Action

Every execution surface answers: "What is the ONE next action?"

- One dominant action path per screen
- At most 1-2 subordinate actions visible without navigation
- All defer-safe actions subordinated

---

## Application Examples

### Wallet
- Withdraw → Tier 1
- Deposit details (no need) → Tier 2/3
- Add deposit (issuance blocked) → Tier 1

### NetBox
- Return device (carry fee) → Tier 1
- Accept return (pending) → Tier 1
- Inventory → Tier 3
- Request new (no need) → Tier 3

### Install / Task Feed
- Confirm blocked step → Tier 1
- Help → Tier 3
- History → Tier 3

---

## Canonical Laws

- UI exposes the next required action.
- Required actions are surfaced, not discovered.
- If state-changing + required now → cannot be in overflow.
- Visibility follows state, not feature.
- One screen, one dominant action path.
- If the system knows, the user should not search.

---

*Execution Visibility Reference v1.0 | Operationalizes A10 + B6*
