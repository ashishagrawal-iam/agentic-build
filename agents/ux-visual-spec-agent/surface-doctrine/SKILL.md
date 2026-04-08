# Surface Doctrine (B1–B20)

> Conforms to AGENT_STACK_FORMAT.md §5.4

**Skill version:** 1.0
**Class:** B — Surface Doctrine
**Source:** UX Agent Skills v2.1

---

## 1. PURPOSE

Enforce the twenty surface-doctrine rules (B1–B20) that govern how screens are classified, structured, laid out, completed, and spaced based on their surface type. These rules depend on whether a surface is Execution, Explore, or Hybrid. Wrong surface architecture = redesign required. No screen spec may be locked until all applicable B-class rules pass.

---

## 2. WHEN

- Before designing any screen (classify surface type first — B1).
- During layout and structure decisions for every screen.
- Before locking any screen spec (completeness checks B11–B16, spacing checks B17–B20).
- When reviewing a change request that alters screen structure, CTA placement, navigation, or surface intent.
- When a new CTA is added to any surface (triggers B6 channel check and B15 expansion loop).

---

## 3. REQUIRED INPUTS

- Screen spec or wireframe under review.
- Surface intent statement (one-line intent per B1).
- Server API contract (fields, types, ordering, flags, eligibility).
- Token file reference (Home Spec v2.3 §1 / WiomTokens.kt).
- All CTA definitions for the screen.
- All data sections and their possible states.
- Navigation map (entry points, exit paths, back behavior).

---

## 4. FRAMEWORK

### B1. Classify First, Design Second (ALL)

Every surface has exactly one job. Classify before any layout work begins.

**Job / Type / Allowed / Forbidden:**

| Job | Type | Allowed | Forbidden |
|---|---|---|---|
| Act on next item | Execution | Flat list, server order, CTAs, cap, identifier search | Grouping, filtering, comparison, analytics |
| Understand what I have | Explore | Distribution, filters, search, grouping | Primary CTAs competing |
| See problem + act | Hybrid | Focused breakdown + contextual CTAs | Analytics, strategy selection |

**Intent lock:** Every screen must state its ONE intent before any layout work. Not "decision surface" — the specific intent. Example: "Intent: Withdraw funds, Allowed actions: [Withdraw only]". Surface type is a category. Intent is the contract. If you can't write a one-line intent → the screen is doing too many things.

**Search on execution surfaces:** Allowed ONLY for direct identifier lookup (e.g., NB# search when user already knows which item). This is still execution. Category filtering and browse-style search = explore only.

**Hybrid surface boundary — negative test.** If the user must do ANY of these, it's explore, not hybrid:

- Compare items against each other
- Choose between multiple strategies
- Interpret ratios or distributions
- Read an explanation before deciding
- Navigate a multi-step selection before reaching an action

**Cap ownership rule:**

| What | Owner | Detail |
|---|---|---|
| Which items are actionable | Server | Sends ordered actionable_items |
| What order they appear in | Server | Priority by urgency, cost, SLA |
| Which one gets focus | Server | Marks is_primary_focus = true |
| How many to render | Client | Caps at N |
| Overflow count | Client | total - cap = display math, not business logic |

**DO/KNOW test:** DO something → execution. KNOW something → explore. Both → separate or tightly-scoped hybrid.

---

### B2. 2-Second Test (EXECUTION)

Within 2 seconds of opening an execution surface, the user must know:

1. **Total impact** — magnitude of the problem.
2. **First action** — what to do next.
3. **Urgency** — urgent or calm.

If any requires scrolling, reading, or interpreting → surface fails.

**Inline failure signals:** Visual spec must carry §4 failure signals inline with the screen they apply to — not in a compliance table at the bottom. The designer must see "CSP hesitates > 3 sec before CTA" while designing the CTA placement, not in an appendix they'll skip.

---

### B3. Layout Hierarchy (EXECUTION)

Top → What is wrong (summary, magnitude).
Middle → What to fix (action cards).
Bottom → What else (links, navigation).

**Hard rule:** Nothing between summary and first actionable item. Links always bottom.

---

### B4. Decision Compression (EXECUTION)

Show the answer, not the data. Max 1–2 numbers on primary surface. Every visible number must lead to action in one step. If user must synthesize multiple numbers to reach a decision → system failed.

**Entry-point parity:** Same action may appear in multiple contexts IF all three conditions hold:

1. **Same component** — identical CTA atom, same visual treatment.
2. **Same server call** — identical API endpoint and payload.
3. **No logic duplication** — one action handler, multiple triggers.

If any differ → it's a parallel path, not entry-point parity. Reject it. This protects contextual acceleration.

---

### B5. Header System (ALL)

One question per header.

| Screen type | Question | Answer |
|---|---|---|
| Home | "Who am I?" | CSP name + badge |
| Module | "Where am I?" | Section name + ⋮ |
| Flow | "What am I doing?" | ‹ back + title |

**Rules:**

- No CSP name outside Home.
- ⋮ on modules only.
- Max: 1 text + 1 action.

---

### B6. Action Channel Architecture (EXECUTION)

Actions are separated by impact, not by initiator. The split is NOT "system vs user." The split is "state-changing vs non-critical."

**Main Flow (Primary Channel)** — Contains ALL actions that:

- Change system state
- Affect money
- Require immediate decision
- Block progression

**Main flow examples:**

| Action | Why main flow |
|---|---|
| Device return (system-driven) | Changes custody state |
| Device return (customer-driven) | Changes custody state |
| Restore resolution | Changes lifecycle state |
| Dispatch | Changes task state |
| Withdrawal | Money action |

**Invariant:** If an action changes system state now, it must be visible in the main flow. Never overflow.

**Secondary Channel (⋮ Bottom Sheet)** — Contains ONLY actions that:

- Do NOT change system state immediately
- Are optional or exploratory
- Do not block execution

**Secondary channel examples:**

| Action | Why secondary |
|---|---|
| Inventory browsing | Explore, no state change |
| Request/order | Initiates process, doesn't change state NOW |
| Batch operations | Convenience grouping |
| History/logs | Read-only |

**Header ⋮ placement:**

- Right-aligned in header bar.
- Icon + short label (≤4 chars) for low-exploration personas.
- Neutral color (text.onBrand or muted) — NOT brand.primary.
- Visual weight ≤ 24dp height — must not compete with summary or cards.
- No badge, no dot, no count overlay — it's access, not notification.

**Bottom sheet rules:**

- Max 4 items.
- If future needs push beyond 4 → move lowest-frequency to secondary screen. Never expand past 4.
- Each item: icon + label + subtitle. Must look tappable.
- Each item conditionally visible per server-sent eligibility flags.
- No additions without founder approval.
- No elevated primary item — all sheet items are equal.

**Prohibition:** No state-changing action in bottom sheet. No parallel primary paths. No ambiguity in where an action lives.

**The test:** "If this action changes system state NOW, is it in the main flow?" If no → violation.

**One-line lock:** "The split is not who initiates. The split is what the action does."

**Dynamic Visibility:**

| Action | Default state → placement | Triggered state → placement |
|---|---|---|
| Add to deposit | No issuance blocked → overflow | Issuance blocked for insufficient deposit → main flow |
| Accept return | No pending return → hidden | Pending return exists → main flow card |
| Inventory | Routine → overflow | Never becomes primary unless system requires inventory review |

Visibility is state-driven, not feature-driven. Server sends the state. UI reflects it.

**Context Binding:** Actions must appear where the decision is made. Wrong: Device return state in feed, acceptance in global menu. Right: Pending return card in feed with accept CTA. Overflow is allowed only when context is not critical to the action.

---

### B7. Visual Weight = Information Encoding (EXECUTION)

Visual weight encodes information. It is not decoration.

**Signal / Encoding:**

| Signal | Encoding |
|---|---|
| Item height | Tall = needs attention. Short = fine. |
| Accent color | Warm = cost. Alert = act now. Neutral = no urgency. |
| Background tint | One item highlighted = "this one first". |
| Content line presence | Cost line visible = "this is costing you." Absent = "this is fine." |

**Rules:**

- Equal importance = equal visual weight (2×2 chip grid, not mixed sizes).
- Accent maps to decision-relevance (can you act?), not state severity (how bad?).
- Never normalize heights or visual weight — the inconsistency IS the information.

---

### B8. Separate Changing from Stable (EXECUTION)

Execution surfaces show what's changing. Stable information → secondary/explore surfaces.

**Example:** 870 DEPLOYED devices haven't changed. The 17 bleeding carry fee have. Show the 17, not the 870.

---

### B9. Endpoint ≠ Screen (ALL)

APIs define data shapes, not screen boundaries. Screen boundaries defined by:

- Intent (B1)
- User question

**Rules:**

- One screen may consume multiple endpoints.
- One endpoint may serve multiple screens.
- If screen structure follows API structure instead of intent → redesign required.

---

### B10. Vertical-First on Constrained Screens (EXECUTION)

Default to vertical stacking when:

- Text length is variable (Hindi, dynamic labels).
- Width < 320dp.
- Element requires comprehension before action.

Horizontal layout allowed ONLY when:

- Elements are short and fixed (icons, numbers, chips).
- No truncation risk.
- No decision-critical content.

If horizontal layout causes truncation or scanning delay → invalid.

---

### B11. Flow Completeness (ALL)

Every actionable CTA must define its full lifecycle:

1. **Entry** — What opens: sheet / full screen / drilldown.
2. **Input** — What user provides, if any.
3. **Confirmation** — What user reviews before committing, if irreversible/financial.
4. **Success** — What user sees on success.
5. **Failure** — What user sees on failure + reason + retry path.
6. **Exit** — How user returns to parent screen.

If any step is missing → flow is incomplete. Do not lock.

**Test:** Can an engineer build this flow without asking a single question?

---

### B12. Screen State Completeness (ALL)

Every screen must define these states:

| State | Description | When required |
|---|---|---|
| LOADED | Normal rendering | Always mandatory |
| LOADING | Data fetching — shimmer/skeleton | Always mandatory |
| ERROR | API failed, no cached data | Always mandatory |
| EMPTY | Valid response, zero items | Always mandatory |
| OFFLINE | No network, cached data available | Only when applicable |
| ERROR + CACHE | API failed, cached data shown | Only when applicable |
| PERMISSION variants | Owner vs Admin | Only when roles differ |

**Rule:** Only include states that can actually occur. Do not force states that cannot happen.

**Inline rendering patterns (part of B12):**

**LOADING:**
Shimmer skeleton matching screen layout shape.

- Hero block: rounded rect, bg.disabled, 120dp × 28dp.
- Card block: rounded rect, full width, 80dp height.
- Row block: rounded rect, full width, 48dp height.
- Neutral grey shimmer. No brand color. No text.
- Number of blocks = number of sections in LOADED state.

**ERROR (no cache):**
Centered vertically:

- "अपडेट नहीं हो सका" ← type.body, text.secondary
- space.md
- [ पुनः प्रयास ] ← Secondary CTA atom
- No blank screen. Ever. Screen must always show something.

**ERROR + CACHE:**

- Warning banner top: "अपडेट नहीं हो सका · पुरानी जानकारी"
- Cached content renders normally below.
- CTAs disabled — stale data, don't allow action.

**EMPTY:**
Centered:

- "[primary message]" ← type.body, text.secondary
- space.sm
- "[subtitle]" ← type.bodySmall, text.hint
- Neutral tone. No illustration. No emoji. No "nothing here yet!" energy.

**OFFLINE:**

- Info banner top: "ऑफ़लाइन — पिछला डेटा"
- Cached content renders normally below.
- Action CTAs disabled with reason: "ऑफ़लाइन — कनेक्शन चाहिए"

---

### B13. Navigation Completeness (ALL)

Every screen must define:

- **Entry points** — how user arrives.
- **Exit paths** — back behavior.
- **CTA destinations** — every tap target has defined destination.

Every tap → defined destination. Every destination → defined return path. No orphan screens.

---

### B14. Edge Handling (ALL)

Every dynamic element must define:

| Condition | Requirement |
|---|---|
| Zero items | Empty state (never blank) |
| Typical (5–10) | Normal rendering |
| Extreme (100+) | Pagination or cap |
| Max text length | Truncation behavior |

Layout must never break under extreme conditions.

---

### B15. Surface Expansion Rule (ALL)

The completeness enforcement. Agent cannot stop at first surface.

For every screen:

1. Identify ALL CTAs.
2. For each CTA → define its full flow (B11).
3. Identify ALL data sections.
4. For each section → define its states (B12).

Spec is incomplete if:

- Any CTA has no flow defined.
- Any screen has no state definitions.
- Any flow has no success/failure defined.

**The expansion loop:** Screen → CTAs → Flows → Sub-screens → their CTAs → their Flows. Continue until no CTA is unexpanded.

---

### B16. Relevance Over Completeness (ALL)

When completeness rules (B11–B15) conflict with intent (B1): Intent wins.

Spec only what affects user action or understanding of state. Do not spec states that do not change behavior or perception on that screen.

**Example:** Wallet state HOLD affects Wallet Home (CTA absent, banner). HOLD does NOT affect Withdrawal History (read-only, no action changes). Don't spec HOLD variant for Withdrawal History.

**The test:** If this state changed, would the user do anything differently on THIS screen? If no → don't spec it here.

---

### B17. Section Spacing (EXECUTION)

- Between major sections (hero → card → CTA → nav): space.lg.
- Related sub-elements within a section: space.md.
- List items: space.sm or 1dp divider.

If two sections visually merge → spacing insufficient → invalid.

---

### B18. CTA Isolation (EXECUTION)

CTA must have space.lg above and below. No element within the CTA buffer zone. CTA is a decision point. It must visually stand alone.

---

### B19. Edge Padding (ALL)

- Top (below header bar): space.lg.
- Bottom (above nav bar / screen end): space.lg.
- Left and right margins: space.lg.
- Content width = screen width - (2 × space.lg).

---

### B20. Density Control (EXECUTION)

On a small screen (~280dp width, 5-inch):

- Max 3 major sections visible above the fold.
- CTA must be visible without scroll on decision surfaces.
- If scroll is required before primary action → too dense above → redesign.

**Not applied to:** Explore surfaces (scrollable by nature — lists, history, ledgers).

---

## 5. RULES

- IF a screen has no one-line intent statement → REJECT (B1 violated — classify first).
- IF a screen mixes execution and explore affordances without qualifying as hybrid → REJECT (B1 violated).
- IF a hybrid surface requires comparison, strategy selection, ratio interpretation, multi-step selection, or explanation reading → REJECT (B1 violated — it's explore, not hybrid).
- IF search on an execution surface does category filtering or browse-style search → REJECT (B1 violated — identifier lookup only).
- IF client decides which items are actionable, their order, or which gets focus → REJECT (B1 violated — cap ownership).
- IF a user cannot identify total impact, first action, and urgency within 2 seconds on an execution surface → REJECT (B2 violated).
- IF §4 failure signals are in a compliance table at the bottom instead of inline with the screen → REJECT (B2 violated).
- IF anything appears between summary and first actionable item on an execution surface → REJECT (B3 violated).
- IF links appear above action cards on an execution surface → REJECT (B3 violated).
- IF more than 2 numbers appear on a primary execution surface → REJECT (B4 violated).
- IF a visible number does not lead to action in one step → REJECT (B4 violated).
- IF same action appears in multiple contexts but differs in component, server call, or logic → REJECT (B4 violated — parallel path, not entry-point parity).
- IF a header answers more than one question → REJECT (B5 violated).
- IF CSP name appears outside Home → REJECT (B5 violated).
- IF ⋮ appears outside module screens → REJECT (B5 violated).
- IF a header has more than 1 text + 1 action → REJECT (B5 violated).
- IF a state-changing action is in the bottom sheet / secondary channel → REJECT (B6 violated).
- IF the bottom sheet has more than 4 items → REJECT (B6 violated).
- IF a bottom sheet item has elevated/primary visual treatment → REJECT (B6 violated).
- IF action placement follows "system vs user" split instead of "state-changing vs non-critical" → REJECT (B6 violated).
- IF header ⋮ uses brand.primary color → REJECT (B6 violated).
- IF header ⋮ visual weight exceeds 24dp height → REJECT (B6 violated).
- IF header ⋮ has badge, dot, or count overlay → REJECT (B6 violated).
- IF an action that changes system state NOW is not in main flow → REJECT (B6 violated).
- IF visibility of an action is feature-driven instead of state-driven → REJECT (B6 violated).
- IF an action appears outside the context where the decision is made (without valid overflow justification) → REJECT (B6 violated — context binding).
- IF items of equal importance have unequal visual weight → REJECT (B7 violated).
- IF accent maps to state severity instead of decision-relevance → REJECT (B7 violated).
- IF heights or visual weights are normalized when items differ in urgency → REJECT (B7 violated).
- IF an execution surface shows stable/unchanged information as primary content → REJECT (B8 violated).
- IF screen boundaries follow API structure instead of intent → REJECT (B9 violated).
- IF horizontal layout is used for variable-length text, width < 320dp, or decision-critical content → REJECT (B10 violated).
- IF horizontal layout causes truncation or scanning delay → REJECT (B10 violated).
- IF any CTA is missing any of the 6 lifecycle steps (entry, input, confirmation, success, failure, exit) → REJECT (B11 violated).
- IF an engineer would need to ask a question to build a flow → REJECT (B11 violated).
- IF a screen is missing any mandatory state (LOADED, LOADING, ERROR, EMPTY) → REJECT (B12 violated).
- IF a screen shows a blank screen for any state → REJECT (B12 violated).
- IF LOADING shimmer uses brand color or text → REJECT (B12 violated).
- IF ERROR state shows a blank screen instead of message + retry → REJECT (B12 violated).
- IF ERROR + CACHE state leaves CTAs enabled → REJECT (B12 violated).
- IF EMPTY state uses illustration, emoji, or enthusiastic tone → REJECT (B12 violated).
- IF OFFLINE state leaves action CTAs enabled without reason → REJECT (B12 violated).
- IF a screen has undefined entry points, exit paths, or CTA destinations → REJECT (B13 violated).
- IF any tap target has no defined destination → REJECT (B13 violated).
- IF any destination has no defined return path → REJECT (B13 violated).
- IF an orphan screen exists (no entry point or no exit path) → REJECT (B13 violated).
- IF any dynamic element lacks zero-item, typical, extreme, or max-text-length handling → REJECT (B14 violated).
- IF layout breaks under extreme conditions → REJECT (B14 violated).
- IF any CTA has no flow defined → REJECT (B15 violated — spec incomplete).
- IF any screen has no state definitions → REJECT (B15 violated — spec incomplete).
- IF any flow has no success/failure defined → REJECT (B15 violated — spec incomplete).
- IF the expansion loop has unexpanded CTAs → REJECT (B15 violated — spec incomplete).
- IF a state is spec'd that does not change user behavior or perception on that screen → FLAG (B16 — relevance over completeness, remove it).
- IF completeness rules are applied to a state that doesn't affect the screen → FLAG (B16 — intent wins over completeness).
- IF two major sections on an execution surface visually merge → REJECT (B17 violated — spacing insufficient).
- IF major section spacing is not space.lg → REJECT (B17 violated).
- IF sub-element spacing within a section is not space.md → REJECT (B17 violated).
- IF CTA does not have space.lg above and below → REJECT (B18 violated).
- IF any element is within the CTA buffer zone → REJECT (B18 violated).
- IF top, bottom, left, or right edge padding is not space.lg → REJECT (B19 violated).
- IF more than 3 major sections are above the fold on a small execution screen → REJECT (B20 violated).
- IF primary CTA requires scroll on a decision surface → REJECT (B20 violated).

---

## 6. OUTPUT

For each screen reviewed, produce:

- **Surface classification:** Execution / Explore / Hybrid + one-line intent statement.
- **Verdict:** PASS or REJECT.
- **Violations list:** Each violation cites the rule ID (B1–B20), the specific sub-rule, and the exact element in the spec that violates it.
- **No partial passes.** All applicable B-class rules must pass before proceeding to Class C.
- **Fix directive:** For each violation, state what must change (not how to design it — that is the spec agent's job).

---

## 7. FAIL CONDITIONS

- Designing any screen without first classifying its surface type and writing a one-line intent (B1).
- Accepting an execution surface where 2-second test fails (B2).
- Placing a state-changing action in the bottom sheet and justifying it as "user-initiated" (B6).
- Locking a spec with any CTA unexpanded or any screen state undefined (B15).
- Spec'ing states that do not affect user behavior on the screen (B16 — over-completeness).
- Locking a spec with unannotated spacing or missing edge padding (B17–B19).
- Approving a dense execution screen where CTA is below fold (B20).
- Skipping any B-class rule because the screen "doesn't seem to need it."
- Issuing a PASS with any known violation flagged as "minor" or "can fix later."
- Stopping the expansion loop before all CTAs are fully expanded (B15).

---

## 8. DOES NOT DO

- Does not design screens or propose layouts (that is the spec agent's job).
- Does not write copy (that is [COPY_AGENT]).
- Does not define new tokens (that is Founder decision via token governance).
- Does not evaluate aesthetic quality, visual polish, or brand feel.
- Does not enforce Hard Invariants (that is Class A).
- Does not enforce Interaction Patterns (that is Class C).
- Does not enforce Process Rules (that is Class D).
- Does not make trade-offs on surface classification. Execution is execution. Explore is explore.

---

## 9. TRACEABILITY

| Rule | Source | Applies to |
|---|---|---|
| B1 | UX Agent Skills v2.1, Classify First Design Second | ALL surfaces |
| B2 | UX Agent Skills v2.1, 2-Second Test | EXECUTION surfaces |
| B3 | UX Agent Skills v2.1, Layout Hierarchy | EXECUTION surfaces |
| B4 | UX Agent Skills v2.1, Decision Compression | EXECUTION surfaces |
| B5 | UX Agent Skills v2.1, Header System | ALL surfaces |
| B6 | UX Agent Skills v2.1, Action Channel Architecture | EXECUTION surfaces |
| B7 | UX Agent Skills v2.1, Visual Weight = Information Encoding | EXECUTION surfaces |
| B8 | UX Agent Skills v2.1, Separate Changing from Stable | EXECUTION surfaces |
| B9 | UX Agent Skills v2.1, Endpoint ≠ Screen | ALL surfaces |
| B10 | UX Agent Skills v2.1, Vertical-First on Constrained Screens | EXECUTION surfaces |
| B11 | UX Agent Skills v2.1, Flow Completeness | ALL surfaces |
| B12 | UX Agent Skills v2.1, Screen State Completeness | ALL surfaces |
| B13 | UX Agent Skills v2.1, Navigation Completeness | ALL surfaces |
| B14 | UX Agent Skills v2.1, Edge Handling | ALL surfaces |
| B15 | UX Agent Skills v2.1, Surface Expansion Rule | ALL surfaces |
| B16 | UX Agent Skills v2.1, Relevance Over Completeness | ALL surfaces |
| B17 | UX Agent Skills v2.1, Section Spacing | EXECUTION surfaces |
| B18 | UX Agent Skills v2.1, CTA Isolation | EXECUTION surfaces |
| B19 | UX Agent Skills v2.1, Edge Padding | ALL surfaces |
| B20 | UX Agent Skills v2.1, Density Control | EXECUTION surfaces |
