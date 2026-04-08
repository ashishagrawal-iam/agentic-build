## Class B — Surface Doctrine

**Rules that depend on surface type. Wrong surface architecture = redesign.**

### B1. Classify first, design second `ALL`

Every surface has exactly one job.

| Job | Type | Allowed | Forbidden |
|---|---|---|---|
| Act on next item | Execution | Flat list, server order, CTAs, cap, identifier search | Grouping, filtering, comparison, analytics |
| Understand what I have | Explore | Distribution, filters, search, grouping | Primary CTAs competing |
| See problem + act | Hybrid | Focused breakdown + contextual CTAs | Analytics, strategy selection |

**Intent lock:** Every screen must state its ONE intent before any layout work. Not "decision surface" — the specific intent.

```
Intent: Withdraw funds
Allowed actions: [Withdraw only]
```

Surface type is a category. Intent is the contract. If you can't write a one-line intent → the screen is doing too many things.

**Search on execution surfaces:** Allowed ONLY for direct identifier lookup (e.g., NB# search when user already knows which item). This is still execution — user has decided, they just need to locate. Category filtering and browse-style search = explore only.

**Hybrid surface boundary — negative test.** If the user must do ANY of these, it's explore, not hybrid:
- Compare items against each other
- Choose between multiple strategies
- Interpret ratios or distributions
- Read an explanation before deciding
- Navigate a multi-step selection before reaching an action

**Cap ownership rule (execution surfaces):**

| Decision | Owner |
|---|---|
| Which items are actionable | Server (sends ordered `actionable_items`) |
| What order they appear in | Server (priority by urgency, cost, SLA) |
| Which one gets focus | Server (marks `is_primary_focus = true`) |
| How many to render | Client (caps at N) |
| Overflow count | Client (`total - cap` = display math, not business logic) |

This prevents: server coupling to viewport, and client deriving priority.

**Test:** DO something → execution. KNOW something → explore. Both → separate or tightly-scoped hybrid.

### B2. 2-Second Test `EXECUTION`

Within 2 seconds of opening an execution surface, the user must know:

1. **Total impact** — magnitude of the problem
2. **First action** — what to do next
3. **Urgency** — urgent or calm

If any requires scrolling, reading, or interpreting → surface fails.

**Inline failure signals:** Visual spec must carry §4 failure signals inline with the screen they apply to — not in a compliance table at the bottom. The designer must see "CSP hesitates > 3 sec before CTA" while designing the CTA placement, not in an appendix they'll skip.

### B3. Layout hierarchy `EXECUTION`

```
Top    → What is wrong (summary, magnitude)
Middle → What to fix (action cards)
Bottom → What else (links, navigation)
```

**Hard rule:** Nothing between summary and first actionable item. Links always bottom.

### B4. Decision compression `EXECUTION`

Show the answer, not the data.

- Max 1-2 numbers on primary surface
- Every visible number must lead to action in one step
- If user must synthesize multiple numbers to reach a decision → system failed

**Entry-point parity:** Same action may appear in multiple contexts IF all three conditions hold:

1. **Same component** — identical CTA atom, same visual treatment
2. **Same server call** — identical API endpoint and payload
3. **No logic duplication** — one action handler, multiple triggers

If any differ → it's a parallel path, not entry-point parity. Reject it.

This protects contextual acceleration: the system should not punish the user for arriving at a decision from a different starting point.

### B5. Header system `ALL`

One question per header.

| Screen type | Header answers | Shows |
|---|---|---|
| Home | "Who am I?" | CSP name + badge |
| Module | "Where am I?" | Section name + ⋮ |
| Flow | "What am I doing?" | ‹ back + title |

No CSP name outside Home. ⋮ on modules only. Max: 1 text + 1 action.

### B6. Action channel architecture `EXECUTION`

**Actions are separated by impact, not by initiator.**

The split is NOT "system vs user." The split is "state-changing vs non-critical." This aligns with the state-driven system: events → state → action → outcome.

**Two channels. Separated by what the action DOES.**

### Main Flow (Primary Channel)

Contains ALL actions that:
- Change system state (custody, routing, eligibility, lifecycle)
- Affect money (withdrawal, transfer, settlement)
- Require immediate decision
- Block progression if not taken

| Action type | Example | Why main flow |
|---|---|---|
| Device return (system-driven) | CSP returns idle device | Changes custody state |
| Device return (customer-driven) | Accept return from customer | Changes custody state |
| Restore resolution | Resolve customer issue | Changes lifecycle state |
| Dispatch | Start installation work | Changes task state |
| Withdrawal | CSP withdraws earnings | Money action |

**Invariant:** If an action changes system state now, it must be visible in the main flow. Never overflow. (Reinforces A10 Rule 3.)

### Secondary Channel (⋮ Bottom Sheet)

Contains ONLY actions that:
- Do NOT change system state immediately
- Are optional or exploratory
- Do not block execution

| Action type | Example | Why overflow |
|---|---|---|
| Inventory browsing | View all devices | Explore, no state change |
| Request / order | Request new device | Initiates a process, doesn't change state NOW |
| Batch operations | Batch return | Convenience grouping of main-flow actions |
| History / logs | View past actions | Read-only |

**Header ⋮ placement:**
- Right-aligned in header bar
- Icon + short label (≤4 chars) for low-exploration personas
- Neutral color (`text.onBrand` or muted) — NOT `brand.primary`
- Visual weight ≤ 24dp height — must not compete with summary or cards
- No badge, no dot, no count overlay — it's access, not notification

**Bottom sheet rules:**
- Max 4 items. If future needs push beyond 4 → move lowest-frequency to secondary screen. Never expand past 4.
- Each item: icon + label + subtitle. Must look tappable.
- Each item conditionally visible per server-sent eligibility flags.
- No additions without founder approval.
- **No elevated primary item.** All sheet items are equal — if one were more important, it belongs in main flow, not here.

### Prohibition

- No state-changing action in bottom sheet
- No parallel primary paths (cards + sheet competing for same intent)
- No ambiguity in where an action lives

**The test:** "If this action changes system state NOW, is it in the main flow?" If no → violation.

**One-line lock:** "The split is not who initiates. The split is what the action does."

### Dynamic Visibility

The same action may move between tiers based on system state. This is correct and expected.

| Action | State A (non-critical) | State B (required now) |
|---|---|---|
| Add to deposit | No issuance blocked → overflow | Issuance blocked for insufficient deposit → main flow |
| Accept return | No pending return → hidden | Pending return exists → main flow card |
| Inventory | Routine → overflow | Never becomes primary unless system requires inventory review |

**Visibility is state-driven, not feature-driven.** Server sends the state. UI reflects it. Agent never decides visibility locally.

### Context Binding

Actions must appear where the decision is made. Do not detach action from context.

| Wrong | Right |
|---|---|
| Device return state in feed, acceptance in global menu | Pending return card in feed with accept CTA |
| Compliance block visible on Home, resolve action on separate screen | Resolve CTA on the card that shows the block |

Overflow is allowed only when context is not critical to the action.

### B7. Visual weight = information encoding `EXECUTION`

Height, accent, tint encode decision-relevance. The inconsistency IS the information.

| Signal | Encoding |
|---|---|
| Item height | Tall = needs attention. Short = fine. |
| Accent color | Warm = cost. Alert = act now. Neutral = no urgency. |
| Background tint | One item highlighted = "this one first" |
| Content line presence | Cost line visible = "this is costing you." Absent = "this is fine." |

- Equal importance = equal visual weight (2×2 chip grid, not mixed sizes)
- Accent maps to decision-relevance (can you act?), not state severity (how bad?)
- Never normalize heights or visual weight — the inconsistency IS the information

### B8. Separate changing from stable `EXECUTION`

Execution surfaces show what's changing. Stable information → secondary/explore surfaces.

**Example:** 870 DEPLOYED devices at customer locations haven't changed. The 17 bleeding carry fee have. Show the 17, not the 870. The 870 belong on an explore surface — the 17 are execution.

### B9. Endpoint ≠ screen `ALL`

APIs define data shapes, not screen boundaries.

Screen boundaries are defined by:
- Intent (B1)
- User question

**Rules:**
- One screen may consume multiple endpoints.
- One endpoint may serve multiple screens.
- If screen structure follows API structure instead of intent → redesign required.

### B10. Vertical-first on constrained screens `EXECUTION`

Default to vertical stacking when:
- Text length is variable (Hindi, dynamic labels)
- Width < 320dp
- Element requires comprehension before action

Horizontal layout allowed ONLY when:
- Elements are short and fixed (icons, numbers, chips)
- No truncation risk
- No decision-critical content

If horizontal layout causes truncation or scanning delay → invalid.

### B11. Flow completeness `ALL`

Every actionable CTA must define its full lifecycle:

| Step | Must define |
|---|---|
| Entry | What opens (sheet / full screen / drilldown) |
| Input | What user provides (if any) |
| Confirmation | What user reviews before committing (if irreversible/financial) |
| Success | What user sees on success |
| Failure | What user sees on failure + reason + retry path |
| Exit | How user returns to parent screen |

If any step is missing → flow is incomplete. Do not lock.

**Test:** Can an engineer build this flow without asking a single question?

### B12. Screen state completeness `ALL`

Every screen must define these states:

| State | Mandatory? |
|---|---|
| LOADED (normal rendering) | ✅ Always |
| LOADING (data fetching — shimmer/skeleton) | ✅ Always |
| ERROR (API failed, no cached data) | ✅ Always |
| EMPTY (valid response, zero items) | ✅ Always |
| OFFLINE (no network, cached data available) | Only when applicable |
| ERROR + CACHE (API failed, cached data shown) | Only when applicable |
| PERMISSION variants (Owner vs Admin) | Only when roles differ |

**Rule:** Only include states that can actually occur. Do not force states that cannot happen.

**Rendering patterns (use these — do not reinvent):**

**LOADING:**
```
Shimmer skeleton matching screen layout shape.
- Hero block: rounded rect, `bg.disabled`, 120dp × 28dp
- Card block: rounded rect, full width, 80dp height
- Row block: rounded rect, full width, 48dp height
- Neutral grey shimmer. No brand color. No text.
- Number of blocks = number of sections in LOADED state.
```

**ERROR (no cache):**
```
Centered vertically:
  "अपडेट नहीं हो सका"     ← type.body, text.secondary
  space.md
  [ पुनः प्रयास ]           ← Secondary CTA atom
```
No blank screen. Ever. Screen must always show something.

**ERROR + CACHE:**
```
┌──[warning banner, top]────────────────────┐
│  अपडेट नहीं हो सका · पुरानी जानकारी       │
└───────────────────────────────────────────┘
  (cached content renders normally below)
  CTAs disabled — stale data, don't allow action.
```

**EMPTY:**
```
Centered:
  "[primary message]"       ← type.body, text.secondary
  space.sm
  "[subtitle]"              ← type.bodySmall, text.hint
```
Neutral tone. No illustration. No emoji. No "nothing here yet!" energy.

**OFFLINE:**
```
┌──[info banner, top]───────────────────────┐
│  ऑफ़लाइन — पिछला डेटा                     │
└───────────────────────────────────────────┘
  (cached content renders normally below)
  Action CTAs disabled with reason: "ऑफ़लाइन — कनेक्शन चाहिए"
```

### B13. Navigation completeness `ALL`

Every screen must define:

- **Entry points** — how user arrives (drawer, CTA, card tap, deep link)
- **Exit paths** — back behavior (where does ← go?)
- **CTA destinations** — every tap target has a defined destination

```
Every tap → defined destination.
Every destination → defined return path.
```

No orphan screens.

### B14. Edge handling `ALL`

Every dynamic element must define:

| Condition | Must spec |
|---|---|
| Zero items | Empty state (never blank) |
| Typical (5-10) | Normal rendering |
| Extreme (100+) | Pagination or cap |
| Max text length | Truncation behavior (ellipsis, wrap, never layout break) |

Layout must never break under extreme conditions.

### B15. Surface expansion rule `ALL`

**This is the completeness enforcement. The agent cannot stop at the first surface.**

For every screen:

1. Identify ALL CTAs on the screen.
2. For each CTA → define its full flow (B11).
3. Identify ALL data sections on the screen.
4. For each section → define its states (B12).

```
Spec is incomplete if:
  - Any CTA has no flow defined
  - Any screen has no state definitions
  - Any flow has no success/failure defined
```

**The expansion loop:** Screen → CTAs → Flows → Sub-screens → their CTAs → their Flows. Continue until no CTA is unexpanded.

### B16. Relevance over completeness `ALL`

When completeness rules (B11-B15) conflict with intent (B1):

**Intent wins.**

Spec only what:
- Affects user action
- Affects user understanding of state

Do not spec states that do not change behavior or perception on that screen.

**Example:** Wallet state HOLD affects Wallet Home (CTA absent, banner shown). HOLD does NOT affect Withdrawal History screen (past data, read-only, no action changes). Don't spec HOLD variant for Withdrawal History.

**The test:** If this state changed, would the user do anything differently on THIS screen? If no → don't spec it here.

### B17. Section spacing `EXECUTION`

| Between | Gap |
|---|---|
| Major sections (hero → card → CTA → nav) | `space.lg` |
| Related sub-elements within a section | `space.md` |
| List items | `space.sm` or 1dp divider |

If two sections visually merge into each other → spacing is insufficient → invalid.

### B18. CTA isolation `EXECUTION`

CTA must have `space.lg` above and below. No element within the CTA buffer zone.

CTA is a decision point. It must visually stand alone. If any content crowds the CTA → the decision is diluted.

### B19. Edge padding `ALL`

| Edge | Gap |
|---|---|
| Top (below header bar) | `space.lg` |
| Bottom (above nav bar / screen end) | `space.lg` |
| Left and right margins | `space.lg` |

Content width = screen width - (2 × `space.lg`).

### B20. Density control `EXECUTION`

On a small screen (~280dp width, 5-inch):

- Max 3 major sections visible above the fold
- CTA must be visible without scroll on decision surfaces
- If scroll is required before primary action → too dense above → redesign

**Not applied to:** Explore surfaces (scrollable by nature — lists, history, ledgers).

---
