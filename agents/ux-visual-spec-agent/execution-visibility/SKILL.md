# Execution Visibility
## SKILL.md — Version 1.0

Conforms to AGENT_STACK_FORMAT.md §5.4 (9-section skill format).

**Source:** Consultant review of NetBox Visual Spec v2.2
**Status:** Reference. Operationalizes A10 + B6. Not a separate rule set.

---

## Purpose

Provide action placement reference for execution surfaces. Defines visibility tiers, dynamic visibility rules, and canonical laws for deciding where actions appear. Operationalizes Hard Invariant A10 (Action Visibility Hierarchy) and Surface Doctrine B6 (Action Channel Architecture).

---

## When

Foundation skill — always loaded as reference. Consulted when deciding action placement on any execution surface.

---

## Required Inputs

| Input | Why |
|---|---|
| Surface Contract §4 (behavioral assertions) | Defines which actions are required per state |
| Surface Contract §1 (response JSON) | Defines available actions and fields |
| Hard Invariants skill (A10) | Rule source — this skill operationalizes A10 |
| Surface Doctrine skill (B6) | Rule source — this skill operationalizes B6 |

---

## Framework

### Core Principle

**UI does not expose features. UI exposes the next required action.**

Required actions are surfaced, not discovered.
If the system knows the action is needed, the user must not search for it.

---

### Step 1: Classify Action into Visibility Tier

**Tier 1 — Main Flow**

State-changing now. Money-affecting now. Custody-affecting now. Blocking progression now. Time-sensitive now. Required by current system state.

Examples: withdraw money, return device, accept return, resolve compliance step, dispatch technician.

**Tier 2 — Secondary Visible**

Useful but not currently required. Subordinate inline elements, drilldown rows, lower-priority cards.

Examples: deposit breakdown, carry fee details, device history, batch prep.

**Tier 3 — Overflow (⋮)**

Non-critical. Non-blocking. Exploratory. Administrative. Infrequent. Safe to defer.

Examples: inventory, history, settings, help, request new (when no system requirement).

---

### Step 2: Apply Dynamic Visibility

Same action moves between tiers based on state:

| Action | When non-critical | When required |
|---|---|---|
| Add to deposit | Overflow | Main flow (issuance blocked) |
| Accept return | Hidden | Main flow card (pending return exists) |
| Inventory | Overflow | Never primary (unless system requires review) |

**Visibility follows state, not feature.**

---

### Step 3: Check Hard Prohibitions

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

### Step 4: Run Decision Test

For every action on every screen:

1. Does this action change system state now? → YES: continue. NO: can be secondary or overflow.
2. Is this action required now by current system state? → YES: must be in main flow. NO: may be secondary.
3. Does failure to act create loss, blockage, or delay now? → YES: surface higher.
4. Does the system already know this action is needed? → YES: do not make the user discover it.
5. Is there already another primary action path on this screen? → YES: do not add a second. Integrate or reprioritize.
6. Would a low-exploration actor find this without searching? → NO + action is required: design fails.

---

### Step 5: Verify Context Binding

Actions must appear where the decision is made. Do not detach action from context.

| Wrong | Right |
|---|---|
| Device return state in feed, acceptance in global menu | Pending return card in feed with accept CTA |
| Compliance block visible on Home, resolve action on separate screen | Resolve CTA on the card that shows the block |

Overflow is allowed only when context is not critical to the action.

---

### Step 6: Verify One Dominant Action

Every execution surface answers: "What is the ONE next action?"

- One dominant action path per screen
- At most 1-2 subordinate actions visible without navigation
- All defer-safe actions subordinated

---

### Application Examples

**Wallet:**
- Withdraw → Tier 1
- Deposit details (no need) → Tier 2/3
- Add deposit (issuance blocked) → Tier 1

**NetBox:**
- Return device (carry fee) → Tier 1
- Accept return (pending) → Tier 1
- Inventory → Tier 3
- Request new (no need) → Tier 3

**Install / Task Feed:**
- Confirm blocked step → Tier 1
- Help → Tier 3
- History → Tier 3

---

### Canonical Laws

1. UI exposes the next required action.
2. Required actions are surfaced, not discovered.
3. If state-changing + required now → cannot be in overflow.
4. Visibility follows state, not feature.
5. One screen, one dominant action path.
6. If the system knows, the user should not search.

---

## Rules

R1: IF action changes system state now AND is required by current state → MUST be in main flow (Tier 1). Never overflow.
R2: IF action involves money, compliance, or state transition → primary or secondary. Never overflow.
R3: IF action is non-critical, non-blocking, exploratory → Tier 3 (overflow).
R4: IF same action is non-critical in state A but required in state B → dynamic visibility. Tier changes with state.
R5: IF action's problem is visible on screen A but CTA is on screen B → context binding violation. Fix.
R6: IF screen already has a primary action path AND new action is also primary → do not add second. Integrate or reprioritize.
R7: IF low-exploration actor cannot find a required action without searching → design fails.
R8: IF overflow contains the only path to a required state change → violation. Move to main flow.

---

## Output

Per-action visibility tier assignment (Tier 1/2/3) for every action on every screen, with dynamic visibility mapping per state. Decision test results logged.

---

## Fail Conditions

| Condition | Severity | Action |
|---|---|---|
| Required action in overflow (Tier 3) | S1 | STOP — move to Tier 1 |
| Money/compliance/state-transition action in overflow | S1 | STOP — move to main flow |
| Two competing primary actions on one screen | S1 | STOP — integrate or reprioritize |
| Action detached from context (problem on screen A, CTA on screen B) | S2 | FLAG — bind action to context |
| Low-exploration actor cannot find required action | S1 | STOP — redesign |

---

## Does Not Do

- Does not define visual styling (Rendering Patterns skill does that)
- Does not define interaction modes (C1 in Interaction Patterns does that)
- Does not override Hard Invariant A10 — operationalizes it
- Does not override Surface Doctrine B6 — operationalizes it
- Does not decide which actions exist — Surface Contract defines them
- Does not define new visibility tiers

---

## Traceability

| This Skill Operationalizes | Authority |
|---|---|
| Action visibility hierarchy | A10 (Hard Invariants) |
| Action channel architecture | B6 (Surface Doctrine) |
| One primary CTA per screen | A10 Rule 1 |
| Overflow boundary | A10 Rule 3 |
| Dynamic visibility | B6 Dynamic Visibility |
| Context binding | B6 Context Binding |
| Consultant review findings | NetBox Visual Spec v2.2 review |

---

*Execution Visibility — SKILL.md v1.0 | Foundation skill | Operationalizes A10 + B6*
