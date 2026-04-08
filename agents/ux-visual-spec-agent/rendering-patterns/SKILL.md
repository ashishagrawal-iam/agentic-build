<!-- Conforms to AGENT_STACK_FORMAT.md §5.4 -->

# Rendering Patterns

**Version:** 1.0
**Skill type:** Foundation
**Loading:** Always loaded as reference while designing

---

## 1. PURPOSE

Define the 13 shared visual component specifications that every module screen must use. These patterns ensure visual consistency, touch accessibility, and cultural formatting correctness across the entire CSP application. All values use token names from Home v2.3 §1 (A9).

---

## 2. WHEN

- Always. This is a foundation skill — loaded as passive reference during every design task.
- Referenced whenever the agent produces a wireframe, visual spec, or screen layout.
- Referenced when reviewing another agent's output for visual compliance.

---

## 3. REQUIRED INPUTS

| Input | Source | Why needed |
|-------|--------|------------|
| Home v2.3 §1 token definitions | Design system doc | All values reference these tokens by name |
| Brand Guardrails v1.1 | Design system doc | Visual constraints (no shadows, tonal elevation) |
| Screen context (action vs. decision) | Module spec | Determines CTA placement rules |
| Data type being rendered | Module spec | Determines which pattern applies |

---

## 4. FRAMEWORK

### Pattern 1: Touch Targets

Every interactive element must meet minimum touch targets.

| Element | Height | Width |
|---------|--------|-------|
| CTA button | 48dp | Full width (screen - 2×space.lg) |
| Nav link row | 48dp | Full width |
| List item (tappable) | 48dp | Full width |
| Bottom sheet item | 64dp | Full width |
| Chip / pill | 36dp | Content width + 24dp padding |
| Icon button (⋮, ←) | 48dp × 48dp | 48dp × 48dp |
| Toggle pill | 36dp | Content + 12dp horizontal padding |

**Why 48dp:** This user has rough hands from outdoor work. PhonePe and GPay use 48dp+ targets. Anything smaller → missed taps → frustration.

---

### Pattern 2: Indian Formatting Rules

#### Numbers

| Type | Rule | Example |
|------|------|---------|
| Currency | Indian comma system | ₹1,00,000 (not ₹100,000) |
| Counts | Indian comma for ≥1,000 | 1,042 connections |
| Decimals | Period (standard) | ₹184.50 |

Server sends display-formatted strings (A1). This table is for the agent designing specs — server handles formatting. Agent must not assume Western comma placement in wireframes.

#### Dates

| Context | Format | Example |
|---------|--------|---------|
| On screen (Hindi) | [day] [month Hindi] | 7 अप्रैल |
| On screen (with year) | [day] [month Hindi] [year] | 7 अप्रैल 2026 |
| Relative (< 7 days) | Hindi relative | "आज", "कल", "2 दिन बाद" |
| Time | 12-hour, Hindi AM/PM | 3:00 PM |

**Never:** "Apr 7", "2026-04-07", "04/07/2026". Always Hindi month names. Server sends ISO 8601 — app formats to Hindi.

#### Month Names (reference)

जनवरी, फरवरी, मार्च, अप्रैल, मई, जून, जुलाई, अगस्त, सितंबर, अक्टूबर, नवंबर, दिसंबर

---

### Pattern 3: CTA Patterns

#### Primary CTA

| Property | Value |
|----------|-------|
| Background | brand.primary |
| Text | text.onBrand, type.cta (16sp/700) |
| Height | 52dp |
| Radius | radius.cta (16dp) |
| Width | Full width (screen - 2×space.lg) |
| Position | Bottom-anchored on action screens. Above nav links on decision screens. |
| Isolation | space.lg above and below (B18) |

#### Secondary CTA

| Property | Value |
|----------|-------|
| Background | brand.tint |
| Text | brand.primary, type.cta (16sp/700) |
| Border | 1dp brand.stroke |
| Height | 48dp |
| Radius | radius.cta (16dp) |

#### Disabled CTA

| Property | Value |
|----------|-------|
| Background | bg.disabled (not brand.primary at 50% — fully distinct color) |
| Text | text.hint |
| Below CTA | Blocked reason in type.bodySmall, text.secondary. Always visible. (A6) |
| Tap behavior | No response. No toast. Reason is already visible. |

#### CTA Loading State

| Property | Value |
|----------|-------|
| Background | brand.primary (same as enabled) |
| Content | Spinner replaces text. White. 20dp. Centered. |
| Tap behavior | Disabled during loading. No double-submit. |
| Duration | Until server responds. No timeout on UI side. |

---

### Pattern 4: Card Pattern

| Property | Value |
|----------|-------|
| Background | bg.surface (#FFFFFF) |
| Radius | radius.card (12dp) |
| Border | 1dp stroke.primary |
| Internal padding | space.lg all sides |
| Between fields inside | space.sm |
| Divider inside card | 1dp stroke.primary + space.md above and below |
| Shadow | None (tonal elevation — Brand Guardrails) |

---

### Pattern 5: Banner Patterns

#### Warning Banner (HOLD, overdue)

| Property | Value |
|----------|-------|
| Background | bg.warning |
| Text | text.primary, type.body |
| Icon | ⚠, state.warning, 18dp, left-aligned |
| Height | 44dp |
| Position | Below header, above content |
| Radius | 0 (full-width, edge-to-edge) |

#### Critical Banner (FROZEN, system error)

| Property | Value |
|----------|-------|
| Background | bg.negative |
| Text | text.onBrand (white), type.body |
| Icon | ⚠, white, 18dp |
| Height | 44dp |

#### Info Banner (offline, stale data)

| Property | Value |
|----------|-------|
| Background | bg.secondary |
| Text | text.secondary, type.bodySmall |
| Height | 36dp |
| Dismissible | No. Stays until state changes. |

---

### Pattern 6: Input Field Pattern

| Property | Value |
|----------|-------|
| Background | #FAF8FC (from Home v2.3 §1) |
| Border | 1dp stroke.secondary. Focused: brand.primary. Error: state.negative. |
| Height | 52dp |
| Text | type.cta (16sp/700), text.primary |
| Prefix (₹) | text.secondary, inside field, left-aligned |
| Placeholder | text.hint, type.body |
| Keyboard | inputType = numberDecimal for amounts. Numeric keyboard auto-opens. No QWERTY. |
| Margin | space.lg both sides |

#### Inline Validation

| State | Behavior |
|-------|----------|
| Valid input | Green border (brief flash, 200ms) → normal border |
| Invalid input | state.negative border + error text below in type.bodySmall, state.negative |
| Empty | No error. CTA stays disabled. |

---

### Pattern 7: Success Screen Pattern

```
┌─────────────────────────┐
│                         │
│      ✓ (filled)         │  48dp, state.positive, filled circle
│                         │
│      space.lg           │
│                         │
│    ₹{amount}            │  type.heroValue, text.primary
│  [success message]      │  type.body, text.secondary
│                         │
│      space.md           │
│                         │
│   [context line]        │  type.bodySmall, text.hint
│                         │
│      space.xl           │
│                         │
│  [ Return CTA ]         │  Secondary CTA
│                         │
└─────────────────────────┘
```

Auto-return after 3 seconds OR tap return CTA. Parent screen refreshes (C7).

---

### Pattern 8: Toast Pattern

| Property | Value |
|----------|-------|
| Position | Bottom of screen, 80dp above nav bar |
| Height | 48dp |
| Background | brand.secondary (dark) |
| Text | text.onBrand (white), type.body |
| Radius | radius.card (12dp) |
| Duration | 3 seconds. No manual dismiss. |
| Margin | space.lg both sides |

**Use toasts for:** Success confirmation on ACTION_SHEET flows, transient error messages.

**Do NOT use toasts for:** FULL_SCREEN success (use success screen instead), persistent errors (use inline error banner).

---

### Pattern 9: Bottom Sheet Pattern

| Property | Value |
|----------|-------|
| Background | #F7F5FA (dialog bg from Home v2.3 §1) |
| Top corners | 24dp radius |
| Overlay | 40% black behind sheet |
| Drag handle | Centered, 32dp × 4dp, stroke.secondary, radius.chip |
| Internal padding | space.lg all sides |
| Dismiss | Swipe down / tap overlay / back gesture |

---

### Pattern 10: Pill / Badge Pattern

#### Base

| Property | Value |
|----------|-------|
| Height | 24dp |
| Horizontal padding | 8dp |
| Radius | radius.chip (6dp) |
| Text | type.chipLabel (11sp/600) |

#### Variants

| Variant | Use case | Background / Text color |
|---------|----------|------------------------|
| Positive | COMPLETED, VERIFIED | bg.positive / state.positive |
| Warning | PROCESSING, PROVISIONAL | bg.warning / state.warning |
| Negative | FAILED | bg.negative / state.negative |
| Neutral | default | bg.secondary / text.secondary |

---

### Pattern 11: Nav Link Pattern

Vertical stacking (B10) — not horizontal.

| Property | Value |
|----------|-------|
| Height | 48dp per row |
| Background | brand.tint |
| Border | 1dp brand.stroke |
| Radius | radius.chip (6dp) |
| Text | type.body, brand.primary |
| Chevron | › or Material chevron_right, text.hint, right-aligned |
| Gap between links | space.sm |
| Tap area | Full row width |

**Why bordered + filled (not plain text):** C9 — this user's tappable vocabulary is PhonePe-style bordered elements. Plain text + chevron looks like a FAQ label, not a link.

---

### Pattern 12: Collapsible Block Pattern (Drilldowns)

Must NOT look like FAQ. FAQ = static text with ▸. Drilldown block = interactive data with visual weight.

| Property | Collapsed | Expanded |
|----------|-----------|----------|
| Indicator | ▸ (right) 12dp text.hint | ▾ (down) 12dp text.hint |
| Header | type.cardIdentity (14sp/600), text.primary | Same |
| State badge | Inline pill (OK/⚠/✗) after header text | Same |
| Background | bg.surface | Expanded area: bg.secondary |
| Border | 1dp stroke.primary bottom | Same |
| Tap target | Full row, 48dp | — |

**What makes it NOT look like FAQ:**

- State badge (pill) next to header → visual weight → "this has live data".
- Background change on expand → spatial separation.
- Content inside is data (numbers, metrics, charts), not paragraphs of text.
- Only ONE expanded at a time → feels like navigation, not reading.

**The test:** Screenshot next to PhonePe's account details accordion. Does yours have equal visual weight? If PhonePe's feels tappable and yours feels like a label → redesign.

---

### Pattern 13: Transaction Row Pattern

| Property | Value |
|----------|-------|
| Height | 64dp minimum |
| Left | Type label: type.body, text.primary. From label key (A2 — never raw enum). |
| Left below | Reference: type.bodySmall, text.hint. Connection ID or device ID. |
| Right | Amount: type.body. Credit: state.positive + "+" prefix. Debit: state.negative + "-" prefix. |
| Right below | Date: type.bodySmall, text.secondary. Hindi date format (7 अप्रैल). |
| Direction signal | Color + prefix (+/-). Never color-only (A3: colorblind-safe). |
| Divider | 1dp stroke.primary between rows |
| Tap | Not tappable on explore surfaces |

---

### Footer

- Use Home v2.3 §1 token names for all values.
- Use Brand Guardrails v1.1 visual constraints for all patterns.
- These patterns are authoritative for visual consistency across modules.

---

## 5. RULES

| # | Condition | Then apply |
|---|-----------|------------|
| R1 | IF element is interactive | THEN enforce Pattern 1 (Touch Targets) — minimum 48dp height, 36dp for chips/pills |
| R2 | IF screen displays currency | THEN enforce Pattern 2 Indian comma system (₹1,00,000) |
| R3 | IF screen displays a date | THEN enforce Pattern 2 Hindi date format (7 अप्रैल), never English month abbreviations |
| R4 | IF screen has a primary action | THEN use Pattern 3 Primary CTA — 52dp, full width, bottom-anchored on action screens |
| R5 | IF screen has a secondary action | THEN use Pattern 3 Secondary CTA — 48dp, brand.tint background, 1dp border |
| R6 | IF CTA preconditions not met | THEN use Pattern 3 Disabled CTA — bg.disabled, reason visible below, no toast on tap |
| R7 | IF CTA triggers server call | THEN use Pattern 3 Loading State — spinner replaces text, no double-submit |
| R8 | IF content is grouped in a card | THEN use Pattern 4 — bg.surface, 12dp radius, 1dp border, no shadow |
| R9 | IF state is HOLD or overdue | THEN show Pattern 5 Warning Banner — bg.warning, full width, below header |
| R10 | IF state is FROZEN or system error | THEN show Pattern 5 Critical Banner — bg.negative, white text |
| R11 | IF device is offline or data is stale | THEN show Pattern 5 Info Banner — bg.secondary, 36dp, non-dismissible |
| R12 | IF screen requires user text/number input | THEN use Pattern 6 Input Field — 52dp, numeric keyboard for amounts |
| R13 | IF input validation fails | THEN use Pattern 6 Inline Validation — state.negative border + error text below |
| R14 | IF action completed successfully (FULL_SCREEN) | THEN show Pattern 7 Success Screen — auto-return 3s, parent refreshes |
| R15 | IF action completed successfully (ACTION_SHEET) | THEN show Pattern 8 Toast — 3s, 80dp above nav, no manual dismiss |
| R16 | IF transient error occurs | THEN show Pattern 8 Toast — not inline error banner |
| R17 | IF screen needs modal selection or confirmation | THEN use Pattern 9 Bottom Sheet — #F7F5FA, 24dp top radius, 40% overlay |
| R18 | IF status indicator needed | THEN use Pattern 10 Pill — match variant to state (positive/warning/negative/neutral) |
| R19 | IF navigation options listed | THEN use Pattern 11 Nav Link — vertical stack, bordered + filled, never plain text |
| R20 | IF data can be expanded/collapsed | THEN use Pattern 12 Collapsible Block — state badge, bg change on expand, one-at-a-time |
| R21 | IF displaying financial transactions | THEN use Pattern 13 Transaction Row — 64dp, +/- prefix with color, Hindi date, never color-only |
| R22 | IF any interactive element < 48dp (or < 36dp for chip) | THEN REJECT — touch target violation |
| R23 | IF shadow is applied to any element | THEN REJECT — Brand Guardrails prohibit shadows, use tonal elevation |
| R24 | IF date shown in English format | THEN REJECT — must be Hindi month names per Pattern 2 |
| R25 | IF currency shown with Western commas | THEN REJECT — must use Indian comma system per Pattern 2 |

---

## 6. OUTPUT

- Visual spec with every component referencing the correct pattern number and token names.
- Wireframe annotations citing pattern number (e.g., "Pattern 3: Primary CTA") for each element.
- Validation checklist confirming all 13 patterns were checked against the screen spec.

---

## 7. FAIL CONDITIONS

| # | Condition | Outcome |
|---|-----------|---------|
| F1 | Any interactive element below 48dp height (36dp for chips/pills) | FAIL — touch target violation |
| F2 | Currency displayed with Western comma grouping (₹100,000 instead of ₹1,00,000) | FAIL — formatting violation |
| F3 | Date displayed in English month abbreviation or ISO format | FAIL — must use Hindi month names |
| F4 | Shadow applied to any card or component | FAIL — Brand Guardrails violation |
| F5 | Disabled CTA shows toast on tap instead of inline reason | FAIL — Pattern 3 disabled spec violation |
| F6 | Color-only direction signal on transaction amounts (no +/- prefix) | FAIL — A3 colorblind-safe violation |
| F7 | Nav links rendered as plain text without border/fill | FAIL — C9 tappable vocabulary violation |
| F8 | Collapsible block lacks state badge (pill) next to header | FAIL — looks like FAQ, not drilldown |
| F9 | Multiple collapsible blocks expanded simultaneously | FAIL — must be one-at-a-time |
| F10 | Primary CTA not bottom-anchored on action screen | FAIL — Pattern 3 position violation |
| F11 | Success screen missing auto-return or parent refresh | FAIL — Pattern 7 / C7 violation |
| F12 | Toast used for persistent error instead of inline banner | FAIL — wrong pattern selection |
| F13 | Input field opens QWERTY keyboard for amount entry | FAIL — must use numeric keyboard |

---

## 8. DOES NOT DO

- Does not define screen layouts or screen-level composition — that is the module spec's responsibility.
- Does not define navigation flow between screens — that is the flow spec's responsibility.
- Does not define API contracts or data shapes — patterns consume display-ready data from server.
- Does not define animation/transition timing beyond the 200ms validation flash and 3s auto-return.
- Does not define token values (hex codes, sp sizes) — tokens are defined in Home v2.3 §1. This skill references tokens by name.
- Does not override module-specific specs — if a module spec explicitly deviates from a pattern with rationale, the module spec wins.

---

## 9. TRACEABILITY

| Pattern | Source | Axiom/Constraint |
|---------|--------|------------------|
| Pattern 1: Touch Targets | Home v2.3 §1, PhonePe/GPay benchmark | User profile: rough hands, outdoor work |
| Pattern 2: Indian Formatting | A1 (server-formatted strings), Hindi locale | Cultural correctness, never Western defaults |
| Pattern 3: CTA Patterns | A6 (disabled reason visible), B18 (isolation) | Action clarity, no hidden blockers |
| Pattern 4: Card Pattern | Brand Guardrails v1.1 | No shadows, tonal elevation only |
| Pattern 5: Banner Patterns | State machine (HOLD/FROZEN/offline) | Severity-appropriate visual weight |
| Pattern 6: Input Field | Home v2.3 §1 (#FAF8FC) | Numeric-first for CSP financial workflows |
| Pattern 7: Success Screen | C7 (parent refresh) | Confirmation + auto-navigation |
| Pattern 8: Toast Pattern | ACTION_SHEET flow convention | Transient feedback, not persistent |
| Pattern 9: Bottom Sheet | Home v2.3 §1 (#F7F5FA) | Modal selection without full-screen transition |
| Pattern 10: Pill / Badge | State machine enum mapping | Visual state at a glance |
| Pattern 11: Nav Link | B10 (vertical stack), C9 (tappable vocabulary) | PhonePe-style bordered elements |
| Pattern 12: Collapsible Block | PhonePe account accordion benchmark | Data drilldown, not FAQ |
| Pattern 13: Transaction Row | A2 (label keys), A3 (colorblind-safe) | Financial clarity, accessibility |
