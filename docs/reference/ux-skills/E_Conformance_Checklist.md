# Class E — Conformance Checklist

**Purpose:** Systematic verification that every UX skill rule was applied to a Visual Spec before submission. Run AFTER spec is written, BEFORE founder review.

**Origin:** Wallet Visual Spec v1.0 shipped with 10 rule violations that could have been caught mechanically. This checklist exists to prevent that.

**Process:** For each check, cite the specific section in your spec that satisfies it. If you cannot cite a section → violation. Fix before submission.

---

## E1. Hard Invariant Checks (Class A)

Run first. Any failure here = spec is broken.

| # | Check | Rule | How to verify |
|---|-------|------|---------------|
| E1.1 | **No client-side computation** | A1 | Scan every screen: is any displayed value derived from other displayed values? "₹X → ₹Y" on confirmation screens — does server send the "after" value, or does client compute it? If client computes → violation. |
| E1.2 | **Labels pass Annu Bhaiya test** | A2 | For every label that is NOT a [COPY_AGENT] key: say it in Hindi to a 35-year-old cable operator. If "matlab?" → violation. System enums must never appear as labels. |
| E1.3 | **No contradictory signals** | A3 | For every visual unit (card, section): do all signals point same direction? Shape carries meaning without color (colorblind-safe)? |
| E1.4 | **Financial truth** | A4 | All financial values server-sent? No client-derived balances? Certainty on primary, projections in drilldown only? Money types visually separated? Credit vs debit direction always shown? |
| E1.5 | **Token discipline** | A5 | Zero hardcoded dp/sp/color. Every Hindi string is [COPY_AGENT] key. Module spec references Home v2.3 §1 tokens, never redefines. No token TABLES (quick-reference citing source is OK). |
| E1.6 | **Blocked action: reason + timing visible** | A6 | For EVERY state where a CTA is disabled or an action is unavailable: is the reason shown? Is timing shown (or explicitly "system-driven, no estimate")? Is CTA visible but disabled (not hidden)? "CTA hidden entirely is wrong" — verify for ALL blocked states including terminal. |
| E1.7 | **Exception isolation** | A7 | No exception paths on execution surfaces. Exception links in drilldowns only. |
| E1.8 | **Server authority** | A8 | Client never resolves conflicts, chooses priority, interprets governance. Ordering = server. Visibility = server. Action availability = server. |
| E1.9 | **Spatial determinism** | A9 | EVERY gap in EVERY wireframe has a token name annotation. No unmarked gaps. No raw dp values. Scan wireframes line by line — if two elements are adjacent, the gap between them must have a token name. |

---

## E2. Surface Doctrine Checks (Class B)

Run per screen.

### E2.1 Classification + Intent

| # | Check | Rule | How to verify |
|---|-------|------|---------------|
| E2.1a | **Surface classified** | B1 | Does spec state surface type (Execution/Explore/Hybrid) for EVERY screen? |
| E2.1b | **Intent locked** | B1 | Does each screen have a ONE-LINE intent statement? |
| E2.1c | **Correct classification** | B1 | Run B1 negative test on hybrids: does user need to compare items, choose strategies, interpret ratios? If yes → it's Explore, not Hybrid. |

### E2.2 Execution Surface Rules (apply ONLY to Execution + Hybrid screens)

| # | Check | Rule | How to verify |
|---|-------|------|---------------|
| E2.2a | **2-second test** | B2 | Open execution surface wireframe. Can user identify: (1) total impact/magnitude, (2) first action, (3) urgency — WITHOUT scrolling, reading, or interpreting? If any requires scrolling → fail. |
| E2.2b | **Layout hierarchy** | B3 | Top = summary. Middle = action. Bottom = links. **HARD RULE: nothing between summary and first actionable CTA.** Count elements between hero/summary and primary CTA. If count > 0 cards/sections → violation. |
| E2.2c | **Decision compression** | B4 | Count distinct numbers on primary surface (above fold). Max 1-2. If 3+ → violation (AP3). Does every visible number lead to action in one step? If not → move to drilldown. |
| E2.2d | **Visual weight = information encoding** | B7 | Does accent color map to decision-relevance (CAN you act?) or state severity (HOW BAD is it?)? Run on EVERY pair of elements on the screen, not just states: (1) Two states with same decision-relevance must have same visual weight (e.g., HOLD vs FROZEN). (2) Hero section must have MORE visual pull than secondary paths (nav links, drilldown links). If nav links use accent color (brand.primary) but hero label uses text.secondary → weight inversion. (3) CTA must be the strongest affordance. Scan: does any non-CTA element use brand.primary or bolder weight than the CTA? |
| E2.2e | **Separate changing from stable** | B8 | List every element on execution surface. For each: does this change between user visits? If stable across visits → move to secondary/explore surface. Settlement schedule, balance breakdown, bank details = stable. |
| E2.2f | **Vertical-first** | B10 | Any horizontal layout? Verify: elements are short+fixed, no truncation risk, no decision-critical content. Otherwise → vertical. |
| E2.2g | **Density control** | B20 | On 5-inch (280dp width): count major sections visible above fold. Max 3. Is CTA visible without scroll on decision surface? |

### E2.3 Completeness Rules (apply to ALL screens)

| # | Check | Rule | How to verify |
|---|-------|------|---------------|
| E2.3a | **Header correct** | B5 | Home = name+badge. Module = section+three-dot. Flow = back+title. No CSP name outside Home. Max 1 text + 1 action. |
| E2.3b | **Two channels only** | B6 | System channel (main flow) + User channel (three-dot → bottom sheet). Not three channels. |
| E2.3c | **Endpoint ≠ screen** | B9 | Screens defined by intent, not API. If screen count matches endpoint count exactly → suspicious. |
| E2.3d | **Flow completeness** | B11 | Every CTA has: entry, input, confirmation, success, failure, exit. Can engineer build without asking a question? |
| E2.3e | **Screen state completeness** | B12 | Every screen defines: LOADED, LOADING, ERROR, EMPTY (if applicable), OFFLINE, OWNER vs ADMIN (if roles differ). |
| E2.3f | **Navigation completeness** | B13 | Every screen has entry points + exit paths. Every tap has destination. Every destination has return path. No orphans. |
| E2.3g | **Edge handling** | B14 | Every dynamic element defines: zero, typical, extreme, max text length. Layout never breaks. |
| E2.3h | **Expansion loop** | B15 | All CTAs expanded → flows → sub-screens → their CTAs → their flows. Until no CTA unexpanded. |
| E2.3i | **Relevance filter** | B16 | For every element on every screen: "If this state changed, would user do anything differently on THIS screen?" If no → remove. Intent wins over completeness. |
| E2.3j | **Section spacing** | B17 | Major sections: space.lg. Sub-elements: space.md. List items: space.sm or 1dp divider. |
| E2.3k | **CTA isolation** | B18 | space.lg above AND below every CTA. No element in buffer zone. |
| E2.3l | **Edge padding** | B19 | Top/bottom/left/right = space.lg. Content width = screen - (2 × space.lg). |

---

## E3. Interaction Pattern Checks (Class C)

| # | Check | Rule | How to verify |
|---|-------|------|---------------|
| E3.1 | **Action tier correct** | C1 | Financial + irreversible + confirmation + multi-step = FULL_SCREEN. Confirm-only = ACTION_SHEET. One-tap = DIRECT. "Never ACTION_SHEET for high-stakes financial." |
| E3.2 | **Progressive disclosure** | C2 | Drilldown surfaces: only ONE block expanded. Three layers (H1+state, metrics, historical). |
| E3.3 | **Passive states** | C4 | No-action states: zero CTA. Card body tap = only interaction. Reason line in active voice. |
| E3.4 | **Terminal display** | C5 | Terminal states: server-configured dismiss_after_seconds. No lingering. |
| E3.5 | **Post-action refresh** | C7 | Every success: navigate back + full server refresh + atomic re-render. No partial updates. No stale numbers. |
| E3.6 | **Timing explicit** | C8 | Every time reference is concrete. No "processing time varies." Dates, days, durations — always explicit. |
| E3.7 | **Affordance matching** | C9 | Tappable = bordered + background fill. Not plain text + chevron. Matches PhonePe/GPay vocabulary. Text label always over icon-only. |

---

## E4. Process Checks (Class D)

| # | Check | Rule | How to verify |
|---|-------|------|---------------|
| E4.1 | **Started from user** | D2 | Each screen traces to a user question, not a system state or endpoint. |
| E4.2 | **Scale verified** | D2 | For every list/collection: stated realistic upper bound, typical count, growth pattern. Design handles extreme. |
| E4.3 | **Removal/addition test** | D4 | For every element: "If removing doesn't reduce correctness of next action → REMOVE." Run on every element before lock. |
| E4.4 | **Input hierarchy respected** | D6 | SC §4 > SC §1 > UX Skills > Brand. Higher overrides lower. No UX preference overriding SC assertion. |
| E4.5 | **Behavioral validation** | D8 | For every execution surface: expected action (from §4), time budget (from §4), failure signals (from §4). Simulated walkthrough passes. |

---

## E5. Anti-Pattern Sweep (Class AP)

Run as final pass. Any match = redesign that section.

| # | Anti-Pattern | How to detect |
|---|-------------|---------------|
| E5.1 | **Designing from states** (AP1) | One section per system state? Should be one section per user question. |
| E5.2 | **Wrong doctrine** (AP2) | Applying execution rules to explore surface, or vice versa? |
| E5.3 | **Dashboard on execution** (AP3) | 3+ numbers on primary surface. |
| E5.4 | **Links above action** (AP4) | Navigation between summary and first CTA. |
| E5.5 | **Blocking action for architecture** (AP5) | User sees problem on screen A, must navigate to B to act. |
| E5.6 | **False urgency** (AP6) | Red/negative accent on terminal states requiring no action. Accent = decision-relevance, not severity. |
| E5.7 | **Showing data not answers** (AP7) | Ratios, averages, distributions requiring user synthesis. |
| E5.8 | **Over-engineering** (AP8) | Filters, sort, multi-select, advanced controls in v1. |
| E5.9 | **Over-empathizing** (AP9) | Comfort features, celebrations, explanatory text, flexibility. |

---

## E6. Cross-Screen Consistency

| # | Check | How to verify |
|---|-------|---------------|
| E6.1 | **Same component for same action** | If an action appears in multiple contexts (e.g., "Add Bank Account" on Wallet Home AND Bank Account screen), verify: same component, same CTA label, same server call. No logic duplication. |
| E6.2 | **Same token for same purpose** | No two screens using different tokens for same semantic purpose. |
| E6.3 | **Navigation symmetry** | If screen A links to screen B, verify B has a return path to A. |
| E6.4 | **State consistency** | If Wallet Home shows walletState=HOLD, Bank Account screen (if opened) must also reflect that state's constraints. |

---

## How to Run

### Phase 1: PER-ELEMENT GATE (run DURING design, not after)

Before placing ANY element on ANY screen, answer these three questions:

```
Q1: Does this element serve the screen's ONE intent? (B1)
    NO  → do not place it. It belongs on another surface or in three-dot menu.
    YES → proceed to Q2.

Q2: Does this element use visual weight proportional to its decision-relevance? (B7)
    - Is it more prominent than the hero? → violation.
    - Is it using accent color but not decision-relevant? → violation.
    - Does it introduce a third channel beyond system + user? → B6 violation.
    Fix weight before placing.

Q3: Can I remove this element without reducing correctness of the next action? (D4)
    YES → do not place it.
    NO  → place it.
```

**If you skip this gate and place elements first, you WILL violate B3/B4/B6/B7/B8. Every time.** The gate exists because intuition adds elements. Discipline removes them.

### Phase 2: PER-SCREEN CHECK (run after each screen is designed)

```
1. Count channels. If > 2 (system + user) → remove third channel. (B6)
2. Count numbers above fold. If > 2 → remove. (B4)
3. Count elements between summary and CTA. If > 0 non-timing elements → remove. (B3)
4. For every element: if state changed, would user act differently? If no → remove. (B16)
5. Scan all accent/brand colors: are they ONLY on hero + CTA? If nav/secondary uses accent → tone down. (B7)
```

### Phase 3: FULL CONFORMANCE (run after all screens designed, before submission)

```
1. Run E1 (Hard Invariants) — any failure = fix immediately
2. Run E2 per screen — fix layout/architecture issues
3. Run E3 (Interactions) — fix pattern mismatches
4. Run E4 (Process) — verify derivation chain
5. Run E5 (Anti-Patterns) — final sweep
6. Run E6 (Cross-Screen) — consistency
7. For every violation found: cite the check ID + fix applied
8. Submit spec with conformance report attached
```

**Rule:** Do not submit a spec that has not completed all three phases. Phase 1 prevents violations. Phase 2 catches what Phase 1 missed. Phase 3 is the final sweep. A conformance report (pass/fail per check with citations) must accompany every visual spec submission.

---

## Conformance Report Template

```markdown
## Conformance Report — [Module] Visual Spec v[X]

| Check | Status | Spec section | Notes |
|-------|--------|-------------|-------|
| E1.1  | ✅/❌  | §X.Y        | ...   |
| E1.2  | ✅/❌  | §X.Y        | ...   |
| ...   |        |             |       |

**Total:** X/Y passed. Z violations found and fixed.
**Unresolved:** [list any that need founder decision]
```

---

*UX Conformance Checklist v1.0 | April 6, 2026*
*Origin: Wallet Visual Spec v1.0 — 10 violations caught post-submission that should have been caught pre-submission.*
*38 checks across 6 categories. Mandatory for every visual spec.*
