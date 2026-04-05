# CSP APP — CONSTITUTION v2.1

**Version:** v2.1
**Date:** March 22, 2026
**Supersedes:** Constitution v1 (pre-Queue Ordering v2, pre-OS lock)
**Status:** LOCKED — nothing in future versions may violate this document.

---

## §1 — Core Objective (Locked, unchanged from v1)

**Structural Objective**

The CSP App encodes Wiom's structural logic into notification-driven, state-based workflows such that aligned execution is easier than informal coordination and customer experience consistency does not depend on CSP discipline.

**Experience Constraint**

The CSP App must make aligned execution feel simple, predictable, and calm — without increasing cognitive load or requiring interpretation.

**Adoption Gate**

If following the system is not easier than bypassing it, the CSP App has failed.

---

## §2 — Hierarchical Architecture

The app is not UI-first. It is architecture-first. It is not screen-first. It is contract-first.

Three structural layers, one rendering principle:

> The app is a state-driven renderer. Most changes happen through backend/schema, not app releases.

---

### Layer 1 — Task Engine (Action Layer)

This is the spine of the app. Only executable work lives here.

**Three work entity types (from Queue Ordering v2):**

| Entity type | What it is | When used | Render shape |
|---|---|---|---|
| **Individual Task** | One customer, one action path | Restore (high/standard), install (active/offered) | Single card with 5 fields (proof in drilldown) |
| **Batch Block** | Many similar actions, individually executable, collapsed to one card | Renewal/recharge, NetBox returns/pickups | Collapsed card → expand to row-level list |
| **Incident Block** | One shared cause affecting many customers | Outage, backbone issue, fiber cut | Single card → expand to affected connections |

**Queue levels (7, deterministic, server-ordered):**

| Level | Entity type | What |
|---|---|---|
| 0 | Individual | High-priority restore (direct customer harm) |
| 1 | Incident block | Outage affecting multiple customers |
| 2 | Individual | Standard restore |
| 3 | Batch block | Renewal / recharge required |
| 4 | Individual | Active install (claimed/accepted/scheduled) |
| 5 | Batch block | NetBox return / pickup |
| 6 | Individual | Install offers (lowest — suppressed during customer harm) |

**All tasks must be:**

- Atomic
- Single-owner
- Single next action (one primary CTA per card)
- Deterministic state transition
- System-recorded proof
- No free text negotiation

**Batch block anti-abstraction rule:** Batch collapse is visual only; every row remains individually executable, stateful, and auditable. Collapsing 12 renewal rows into one card does not merge their state, skip their individual proof requirements, or make them bulk-completable. Each row retains full individual lifecycle.

**Queue ordering is NEVER local.** App renders in exact order received from server (TAS). No sort(). No filter(). No reorder(). Build rule 5.

---

### Layer 2 — Delegation Layer (Execution Infrastructure)

Technician assignment is NOT a task. It is a structural wrapper around tasks.

Every action task supports:

- Assign technician
- Reassign
- Technician state transitions
- CSP real-time visibility

Delegation must not require chat.

Technicians are independent system actors (execution authority only), but CSP retains economic and governance authority.

**v1 scope note:** Delegation is execution-layer logic. No OS governs technician state. No events flow through ESR for delegation. Technician uses a separate app with separate auth — not a filtered view of the CSP App. CSP App shows delegation controls (assign, reassign, technician status). Technician App shows assigned tasks and execution actions only. If delegation needs OS governance in future, it requires a new OS or OS amendment.

**Anti-drift rule:** Delegation may alter who executes a task, never what the task means, its priority, proof requirements, or consequence path. Delegation is an execution wrapper — it cannot modify system authority.

**Admin vs Technician distinction:** Admin has full operational visibility and delegation authority within CSP App. Technician can only execute assigned tasks on a separate app. Admin is an operational role within CSP App. Technician is a separate app entirely.

---

### Layer 3 — State Layer (Assurance Strip)

These are NOT tasks. They must NOT generate noise. They are always-visible truth.

**4 state chips (v1, fixed position, no rotation, no hiding):**

| # | Chip | What it shows | Drilldown |
|---|---|---|---|
| 1 | **Connections** | Active connection count — CSP's operational base | Connection summary |
| 2 | **Earning This Cycle** | Current cycle earnings | Wallet / earnings breakdown |
| 3 | **SLA Standing** | Compliant / At Risk / Non-Compliant | Quality domain scores |
| 4 | **Exposure** | New connections CSP is eligible to receive | Exposure detail / zone eligibility |

**No fifth chip in v1.** Events (quality change, enforcement action) are delivered via notification + highlight inside the relevant chip — not as additional chips.

**State chips are:**

- Always visible (assurance strip, top of Home)
- Drill-down capable (tap → detail view)
- Non-conversational
- Deterministic (values from server, never computed locally)
- Never push-notified UNLESS a state transition occurred that requires awareness
- Each chip must map to exactly one authoritative backend read model / API contract. No chip may combine values from multiple local heuristics.

---

## §3 — Actor Model (Updated for v2)

**Two apps. Three actors. Permission-layered.**

### Apps

| App | Who uses it | Auth |
|---|---|---|
| **CSP App** | CSP Owner + Admin | CSP login (owner) or Admin login (under same CSP) |
| **Technician App** | Technicians | Separate auth. Separate app. NOT embedded in CSP App. |

### CSP App — Two Permission Levels

| Level | Actor | What they can do | What they CAN'T do |
|---|---|---|---|
| **Owner** | CSP Owner | Everything. Full financial + operational + governance authority. | Nothing restricted. |
| **Admin** | Operations admin | Full operational authority. View all financial data. Add money (NetBox deposits). Order NetBox. Manage team. Full task management. | Cannot withdraw money. Cannot change bank account. Cannot change phone number. |

**The separation principle:** Admin can put money IN but cannot take money OUT or change the plumbing (bank details, phone number). Phone number is identity — Owner only. This protects the CSP's money without restricting operations.

**Typical usage:** Owner (Annu Bhaiya) handles withdrawals and bank setup himself — takes 2 minutes on his phone. Admin (hired operations manager) runs day-to-day: tasks, delegation, ordering, monitoring. Owner doesn't need to be involved in daily operations. Admin doesn't need access to cash outflows.

### CSP (Firm Node)

Holds: Economic authority, Delegation authority, Oversight authority, Governance accountability.

CSP is the accountable structural node. Owner and Admin are permission levels within the same firm node.

### Technician (Fluid Node)

Holds: Execution authority only.

Technician: Receives tasks, Executes, Updates state, Has behavioral ledger, Has no economic or routing authority.

Technician is independent in execution, not in economics.

**Technician App is a separate application with separate authentication.** Technicians do not log into the CSP App. The Technician App shows only assigned tasks with tech-specific actions (accept, start, complete). No wallet. No SLA. No earnings. No delegation authority.

### Scaling Model

| Scale | How it works |
|---|---|
| CSP = sole operator (very small) | Owner uses CSP App. Does everything. No Admin. No Technician App. |
| CSP + Admin (small-medium) | Owner handles withdrawals + bank. Admin runs daily operations. |
| CSP + Admin + Technicians (medium-large) | Owner handles money. Admin runs ops + delegation. Technicians execute on separate app. |

Role complexity scales with organization complexity. No forced hierarchy.

---

## §4 — Urgency Logic (Customer-Derived, updated for v2)

Urgency comes from **customer impact**, not complaint count.

Queue Ordering v2 enforces this structurally:

- Level 0 (highest): Direct customer harm — high-priority restore
- Level 1: Shared-cause customer harm — outage incident
- Level 2: Individual customer service issue — standard restore
- Level 3: Continuity maintenance — renewal/recharge
- Level 4: Customer commitment — active install
- Level 5: Asset recovery — NetBox
- Level 6 (lowest): Growth opportunity — install offers

**Complaint handling:**

A complaint is a signal that enters SRS. If SRS determines CSP action is required, SRS creates a structured resolution task (COMPLAINT_TASK_CREATED) that enters the CSP's queue via TAS.

- A complaint creates a structured resolution task — never a conversation.
- The task has deterministic state transitions, structured reason codes, and SLA-bound deadlines.
- No free text negotiation. No chat-based resolution.
- Complaint tasks appear in the queue alongside other work entities, ordered by customer impact.

**Complaint-messaging separation rule:** Any chat or support messaging surface, if added in future versions, is informational only and cannot progress OS-governed complaint state. SRS complaint lifecycle is exclusively governed by structured state transitions — never by a message thread.

**Hard suppression rules (from Queue Ordering v2):**

- Install offers (Level 6) suppressed when high restore (Level 0) or outage incident (Level 1) is active
- Renewal (Level 3) never suppressed by install — continuity outranks growth
- NetBox (Level 5) never outranks service continuity

---

## §5 — Notification & State Awareness Philosophy (Updated for v2)

### Principle

> **If it changes CSP's economic, quality, or operational state → CSP must be informed.** Not as congratulation. As state transition. What changed. Why (category-level). Since when. One notification per state change. No stacking. No motivational framing. Mechanical truth only.

### What gets notified (actionable work)

| Category | Examples | Why |
|---|---|---|
| Task assignment | New install offer, new restore, new complaint task | CSP must act |
| Task state change | Claim expiring, install overdue, blocked stale | Deadline pressure or intervention needed |
| Batch block update | Renewals due today, NetBox pickups pending | Work volume awareness |
| Incident | Outage detected, outage resolved | Shared-cause awareness |
| SR escalation | Nudge timing, retry sequence (BSN-12) | SLA-bound action required |

### What gets notified (state awareness — not action, but CSP must know)

| Category | Examples | Source | Why |
|---|---|---|---|
| Quality drift | Mid-cycle quality warning — "your SLA is trending toward At Risk" | BSN-14 | CSP can self-correct before enforcement consequence |
| Posture change | Enforcement posture changed — "service quality review active" | COMP_POSTURE_CHANGED | CSP must know why wallet/exposure is affected |
| Earnings state | Provisional → committed badge change. Settlement locked. | EX-12 | CSP must know earnings are final vs in-progress |
| Wallet state | Withdrawal processed (success/partial/failure). Balance reserved for settlement. | PRD | Transactional — CSP's money |
| Coverage change | Coverage shrunk — reasons shown. Zone classification changed. | EX-16 | No silent shrink. CSP must know why exposure changed. |
| System change | Parameter change, rule change, withdrawal day change | EX-04 | CSP must acknowledge. 30-day inbox. |
| Measurement state | "Measurement incomplete" — insufficient data window | EX-17 | CSP understands why scores may look different |

### What NEVER gets notified

| Category | Why not |
|---|---|
| Congratulatory messages | "Great job earning ₹500!" — violates mechanical truth principle |
| Motivational nudges | "Keep it up!" — not actionable, not state change |
| Routing announcements | "You were considered for 5 connections" — not actionable |
| Dashboard summaries | "Your weekly report is ready" — pull, not push |
| Community/social content | Not a community platform |
| Gamification prompts | "You're in the top 10!" — violates governance alignment |

### Notification delivery rules

- One notification per state change. No stacking.
- If multiple state changes occur simultaneously → highest-impact notification only.
- Notifications deep-link to the relevant surface (task card, wallet, quality drilldown).
- Push notification only. No SMS for routine state changes (SMS reserved for critical: system deactivation, exit trigger, financial hold).
- Notification cadence caps per PCA (Partner Communication Architecture): max 2 proactive push per week excluding task assignments.

---

## §6 — State Transparency Rules (NEW — from Handoff Registry)

Every state the CSP is in must be legible. No invisible consequences.

### Explainable Outcome Cards (BSN-15)

Every state change visible to CSP must show:

- **What changed** — the specific state transition
- **Why** — category-level reason (not formula, not internal track)
- **Since when** — timestamp of change
- **No formula exposure** — CSP sees "bonus adjusted based on quality score" not "bonus = recharge_count × base × tier_rate × quality_multiplier" (DEC-VIS-06, outcome-only)

### Specific Transparency Requirements (from Handoff Registry)

| # | Requirement | Source | What CSP sees |
|---|---|---|---|
| EX-01 | Structured failure reporting | BDN-CL-02 | Code selection UI for install failure sub-reasons. No free text in OS path. |
| EX-03 | Router fault reporting with evidence | BDN-SR-03 | Diagnostics upload, geotagged photos tied to device/connection. |
| EX-04 | Change notice UI | BDN-VIS-01 | In-app banner + inbox for SYSTEM_CHANGE_NOTICE. Acknowledgment. Last 30 days visible. |
| EX-12 | Provisional badge on credits | BDN-CO-03 | "Earnings updating..." badge until SETTLEMENT_LOCKED. Removed after lock. |
| EX-13 | Three-balance display | BDN-PA-01 | wallet_balance, reserved_for_settlement, available_balance. Provisional/Committed badges. |
| EX-14 | Continuity mode flag | BDN-DA-02 | "Single provider zone," "continuity mode active," capacity risk indicator. |
| EX-15 | Over-cap zone rendering | BDN-CA-02 | Temporary above cap shown with reason (continuity reassignment). Not displayed as healthy. |
| EX-16 | Declared vs effective coverage | BDN-CA-04 | Show shrink reasons. No silent shrink. |
| EX-17 | Measurement incomplete | BDN-QU-01/05 | "Measurement incomplete" for INSUFFICIENT_DATA and NOT_EVALUABLE_ZERO_BASE windows. |
| EX-18 | Settlement line-item breakdown | BDN-PA-02 | Expandable per-connection, per-component, with source event references. |
| BSN-14 | Intra-cycle quality drift | DEC-QS-03 | Read-only warning/guidance. Must NOT feed Enforcement or Compensation. Visibility only. |
| BSN-15 | Explainable outcome cards | DEC-VIS-06 | Every state change: what, why (category), since when. No formula. |
| EX-05 | Customer rating UX | BDN-QU-04 | Post-resolution or periodic rating. Feeds CUSTOMER_RATING_SUBMITTED for Quality COMPLAINT_EXPERIENCE domain. **Product-pending — blocking QS Domain 4.** |
| BSN-02 | Device swap reporting | Team audit | CSP reports device malfunction via structured form. System authorizes swap → custody update. No free text. |
| BSN-03 | Inspection evidence capture | Team audit | Photo/timestamp at device inspection, tied to device/connection ID. Geotagged. No disputes. |

---

## §7 — Task Card Specification (Locked from IA)

Every task card (individual, batch row, incident) renders these fields only:

| Field | Rule |
|---|---|
| **A) Identity** | Task type label + Object (Connection ID / NetBox ID) + Locality hint |
| **B) Reason Label** | Exactly ONE. From reason label set. No multiple badges. No stacking. |
| **C) Timer** | Countdown to next_deadline. If overdue → "Overdue by X". Hidden if no deadline. |
| **D) Primary CTA** | Exactly ONE. State-dependent. From schema. |
| **E) Secondary Action** | Maximum ONE. "Details" or "Reassign". Never both. No third button. |
| **F) Proof Indicator** | Rendered in action sheet / drilldown before transition execution. Not on card surface. Schema field `proof_required` remains — renderer consumes it in drilldown context, not card context. |

**Card surface renders 5 field slots (A-E). Field F exists in schema but renders in drilldown/action sheet only.** This is a conscious amendment: proof indicator has high value in week 1-2 (learning) and decaying value after. Card real estate is permanent cost for a temporary benefit. The drilldown catches the edge case (new proof requirement via Tier 2 amendment) before the CSP submits — they waste one tap, not a trip.

**Field optionality rule:** Card renderer supports 5 field slots (A-E); Field F (proof) renders in drilldown/action sheet only. Some card slots may be intentionally empty/hidden per schema — not every card has a timer or secondary action. The renderer renders what schema provides — if a slot is absent from schema, the slot is hidden. Empty slots collapse — no blank space.

**Reason label set (v2, from Queue Ordering v2):**

```
CUSTOMER_OUTAGE_HIGH
OUTAGE_INCIDENT_ACTIVE
RESTORE_RETRY_CHAIN
INSTALL_CLAIM_EXPIRING
INSTALL_DUE_SOON
INSTALL_OVERDUE
RENEWAL_DUE
RENEWAL_OVERDUE
NETBOX_PICKUP_OVERDUE
NETBOX_RETURN_OVERDUE
TASK_BLOCKED_STALE
OUTAGE_NEEDS_VERIFICATION
TASK_PENDING
```

**Non-additive rule:** A task may have multiple internal conditions. UI shows only the highest-priority reason. One label. No stacking.

---

## §8 — Drilldown Specification (Locked from IA)

Tap "Details" on any task always shows:

| Section | What |
|---|---|
| **Task timeline** | Append-only event log. Every state transition recorded. |
| **Current state** | Clear state label with reason. |
| **Required proof checklist** | What proofs are needed for the next transition. Checked/unchecked per item. |
| **Delegation state** | Assigned technician status. Reassign option if authority exists. |
| **Structured reason codes** | Machine-generated. No free text. |

This is where "screenshot culture" dies — because proof is already recorded in the system.

---

## §9 — Governance Alignment (Locked, unchanged from v1)

The app must:

- Prevent invisible starvation (E3)
- Prevent stacking (non-additive rule)
- Prevent manual override (no local sorting, no manual pin)
- Prevent discretionary enforcement (all consequences from state transitions)
- Prevent chat-based negotiation (structured reasons only)

System state > explanation.

All consequences emerge from state transitions.

---

## §10 — Behavioral Ledger Principle (Updated for v1 scope)

Technician behavior must be tracked at individual level.

Ledger must:

- Roll up to CSP accountability
- Be visible to CSP operationally
- Remain system-owned
- Enable future eligibility decisions (but no design implications now)

No economic independence for technician.

**v1 scope:** Behavioral ledger is app-internal. No OS governs it. No ESR events. Tracked locally within delegation layer. If future versions need system-level technician governance, that requires a new OS.

---

## §11 — What the CSP App Is NOT (Locked, unchanged from v1)

It is not:

- CRM
- Analytics dashboard
- Messaging platform
- Performance gamification tool
- Partner empowerment layer
- Community channel
- Negotiation surface

It is a **structured execution interface** backed by a **state-driven renderer**.

---

## §12 — UX Guardrails (Non-Negotiable, updated)

- Task feed is Home. Home is primary surface.
- Assurance strip (4 chips) always visible at top of Home.
- Everything else in hamburger menu: Wallet, My Team, Support, NetBox/Devices, SLA Details, Profile, Policies.
- ≤ 3 taps to complete any action.
- Minimal typing. Structured inputs only.
- Structured reasons only. No free text in OS-governed paths.
- No scrolling dashboards.
- No nested menu labyrinth.
- No chat threads.
- No local sorting or filtering on the Home task queue; non-authoritative historical/detail views may support local filtering if they do not alter system priority or action order.
- No hardcoded business labels in normal rendering paths; platform-level fallback/error text may exist as non-business infrastructure copy (crash-safe empty states, offline error messages, OS-mandated emergency text).
- Every screen renders from local cache (SQLite). Network failure = full read capability.
- Any chat or support messaging surface, if added later, is informational only and cannot progress OS-governed complaint state.

Rigid core. Simple surface.

---

## §13 — Architecture Rules (NEW — from Architecture Deck)

### 5 Non-Negotiable Build Rules

| # | Rule | Violation test | Exception |
|---|---|---|---|
| 1 | **No business logic in the app** | If app decides "what comes after SCHEDULED" → violation | None |
| 2 | **No hardcoded business labels, thresholds, or display rules** | If Hindi business string is in source code → violation | Platform-level fallback/error text may exist as non-business infrastructure copy (crash-safe empty states, offline indicators, OS-mandated emergency text) |
| 3 | **Generic renderer, not per-type screens** | If InstallScreen.jsx or RestoreScreen.jsx exists → violation | Login and Onboarding are hardcoded screens (can't render from schema before auth) |
| 4 | **Assurance strip is data-driven** | If chip count is hardcoded beyond v1 fixed-4 → violation | v1 fixed at 4 chips. Each chip maps to exactly one backend API contract. |
| 5 | **Queue ordering is never local** | If sort() exists on Home task queue data → violation | Non-authoritative historical/detail views may support local filtering if they do not alter system priority or action order |

### Three-Tier Amendment Model

| Tier | Speed | App release? | Example |
|---|---|---|---|
| 1 — Parameter calibration | Hours | No | SLA thresholds, timer durations, bonus rates |
| 2 — Structural amendment | Days | No | New task states, new wallet line items, new enforcement consequences |
| 3 — New surface | Weeks | Yes (rare, 2-3/year) | Entirely new screen pattern the renderer can't handle from schema |

**Every Tier 3 release must prevent future Tier 3s.** Build new surfaces as generic renderers — so future amendments to that surface are Tier 2.

### Schema vs Data Separation

| Cache | Changes | Size | Refresh |
|---|---|---|---|
| Schema (state definitions, labels, actions, colors) | Monthly (OS amendments) | 50-100 KB | On version bump |
| Data (current tasks, balances, chip values, queue order) | Every second | 2-50 KB per sync | Push + periodic pull + app-open refresh |

Both cached in SQLite. Render = local read. Zero network call for any screen.

---

## §14 — System-Level Principles (Locked, unchanged from v1)

1. Customer primacy drives urgency and structure.
2. CSP viability is constraint, not objective.
3. Execution must not depend on CSP discipline.
4. Authority must be preserved without creating bottlenecks.
5. Alignment must be inevitable, not persuasive.
6. Transparency preserves dignity better than flexibility.

---

## §15 — Final Constitutional Statement

The CSP App is Wiom's governed execution layer — where every task is structured, every state is legible, every earning is deterministic, every transition is explained, and every action is easier than bypassing the system — preserving customer consistency while respecting CSP authority.

Nothing in future versions (v1 UX, v2 incentives, technician pipeline, training modules, etc.) may violate this document.

---

## Version History

| Version | Date | Changes |
|---|---|---|
| v1 | Feb 2026 | Original constitution. 3 task types, 3 state objects, basic notification philosophy. |
| v2 | March 22, 2026 | Full rewrite aligned with locked OS architecture. Queue Ordering v2 (3 work entity types, 7 queue levels, suppression rules). 4 assurance chips (Connections, Earning This Cycle, SLA Standing, Exposure). Notification philosophy: state transparency over silence. §6 State Transparency Rules (15 items from Handoff Registry). §7 Task Card: 5 card fields (A-E), Field F (proof) in drilldown only, non-additive rule. §8 Drilldown Spec locked. §13 Architecture Rules (5 build rules with exceptions, 3-tier amendment model, schema/data separation). 7 consultant guardrails (hardcoded label exception, local filtering exception, delegation anti-drift, chip-to-backend contract, field optionality, batch anti-abstraction, complaint-messaging separation). Actor model: Owner + Admin (2 levels) + Technician (separate app). Menu drawer: 7 destinations in 3 groups. Complaint reframed: creates structured task, never conversation. |

---

*CSP App Constitution v2 | March 22, 2026 | Wiom Internal*
