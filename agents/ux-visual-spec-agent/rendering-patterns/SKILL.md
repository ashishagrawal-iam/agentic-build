# Rendering Patterns — Shared Visual Components

**Read after rules (A/B/C/D/AP).** This file defines HOW shared components look. Rules define WHEN to use them.

**All values use token names from Home v2.3 §1 (A9).**

---

## 1. Touch Targets

Every interactive element must meet minimum touch targets.

| Element | Minimum height | Minimum width |
|---|---|---|
| CTA button | 48dp | Full width (screen - 2×`space.lg`) |
| Nav link row | 48dp | Full width |
| List item (tappable) | 48dp | Full width |
| Bottom sheet item | 64dp | Full width |
| Chip / pill | 36dp | Content width + 24dp padding |
| Icon button (⋮, ←) | 48dp × 48dp | — |
| Toggle pill | 36dp | Content + 12dp horizontal padding |

**Why 48dp:** This user has rough hands from outdoor work. PhonePe and GPay use 48dp+ targets. Anything smaller → missed taps → frustration.

---

## 2. Indian Formatting Rules

### Numbers

| Format | Pattern | Example |
|---|---|---|
| Currency | Indian comma system | ₹1,00,000 (not ₹100,000) |
| Counts | Indian comma for ≥1,000 | 1,042 connections |
| Decimals | Period (standard) | ₹184.50 |

**Server sends display-formatted strings (A1).** This table is for the agent designing specs — server handles formatting. Agent must not assume Western comma placement in wireframes.

### Dates

| Context | Format | Example |
|---|---|---|
| On screen (Hindi) | [day] [month Hindi] | 7 अप्रैल |
| On screen (with year) | [day] [month Hindi] [year] | 7 अप्रैल 2026 |
| Relative (< 7 days) | "आज", "कल", "2 दिन बाद" | — |
| Time | 12-hour, Hindi AM/PM | 3:00 PM |

**Never:** "Apr 7", "2026-04-07", "04/07/2026". Always Hindi month names. Server sends ISO 8601 — app formats to Hindi.

### Month Names (reference)

जनवरी, फरवरी, मार्च, अप्रैल, मई, जून, जुलाई, अगस्त, सितंबर, अक्टूबर, नवंबर, दिसंबर

---

## 3. CTA Patterns

### Primary CTA

| Property | Value |
|---|---|
| Background | `brand.primary` |
| Text | `text.onBrand`, `type.cta` (16sp/700) |
| Height | 52dp |
| Radius | `radius.cta` (16dp) |
| Width | Full width (screen - 2×`space.lg`) |
| Position | Bottom-anchored on action screens. Above nav links on decision screens. |
| Isolation | `space.lg` above and below (B18) |

### Secondary CTA

| Property | Value |
|---|---|
| Background | `brand.tint` |
| Text | `brand.primary`, `type.cta` (16sp/700) |
| Border | 1dp `brand.stroke` |
| Height | 48dp |
| Radius | `radius.cta` (16dp) |

### Disabled CTA

| Property | Value |
|---|---|
| Background | `bg.disabled` (not `brand.primary` at 50% — fully distinct color) |
| Text | `text.hint` |
| Below CTA | Blocked reason in `type.bodySmall`, `text.secondary`. Always visible. (A6) |
| Tap behavior | No response. No toast. Reason is already visible. |

### CTA Loading State (ACTION_SHEET and FULL_SCREEN)

| Property | Value |
|---|---|
| Background | `brand.primary` (same as enabled) |
| Content | Spinner replaces text. White. 20dp. Centered. |
| Tap behavior | Disabled during loading. No double-submit. |
| Duration | Until server responds. No timeout on UI side. |

---

## 4. Card Pattern

| Property | Value |
|---|---|
| Background | `bg.surface` (#FFFFFF) |
| Radius | `radius.card` (12dp) |
| Border | 1dp `stroke.primary` |
| Internal padding | `space.lg` all sides |
| Between fields inside | `space.sm` |
| Divider inside card | 1dp `stroke.primary` + `space.md` above and below |
| Shadow | None (tonal elevation — Brand Guardrails) |

---

## 5. Banner Patterns

### Warning Banner (HOLD, overdue)

| Property | Value |
|---|---|
| Background | `bg.warning` |
| Text | `text.primary`, `type.body` |
| Icon | ⚠, `state.warning`, 18dp, left-aligned |
| Height | 44dp |
| Position | Below header, above content |
| Radius | 0 (full-width, edge-to-edge) |

### Critical Banner (FROZEN, system error)

| Property | Value |
|---|---|
| Background | `bg.negative` |
| Text | `text.onBrand` (white), `type.body` |
| Icon | ⚠, white, 18dp |
| Height | 44dp |

### Info Banner (offline, stale data)

| Property | Value |
|---|---|
| Background | `bg.secondary` |
| Text | `text.secondary`, `type.bodySmall` |
| Height | 36dp |
| Dismissible | No. Stays until state changes. |

---

## 6. Input Field Pattern

| Property | Value |
|---|---|
| Background | `#FAF8FC` (from Home v2.3 §1) |
| Border | 1dp `stroke.secondary`. Focused: `brand.primary`. Error: `state.negative`. |
| Height | 52dp |
| Text | `type.cta` (16sp/700), `text.primary` |
| Prefix (₹) | `text.secondary`, inside field, left-aligned |
| Placeholder | `text.hint`, `type.body` |
| Keyboard | `inputType = numberDecimal` for amounts. Numeric keyboard auto-opens. No QWERTY. |
| Margin | `space.lg` both sides |

### Inline Validation

| State | Response |
|---|---|
| Valid input | Green border (brief flash, 200ms) → normal border |
| Invalid input | `state.negative` border + error text below in `type.bodySmall`, `state.negative` |
| Empty | No error. CTA stays disabled. |

---

## 7. Success Screen Pattern

```
┌──────────────────────────────────────────┐
│                                          │
│              ✓                           │  Success icon: 48dp, state.positive, filled circle
│                                          │  space.lg
│           ₹{amount}                      │  type.heroValue, text.primary
│         [success message]                │  type.body, text.secondary
│                                          │  space.md
│  [context line]                          │  type.bodySmall, text.hint
│                                          │  space.xl
│         [ Return CTA ]                   │  Secondary CTA
│                                          │
└──────────────────────────────────────────┘
```

Auto-return after 3 seconds OR tap return CTA. Parent screen refreshes (C7).

---

## 8. Toast Pattern

| Property | Value |
|---|---|
| Position | Bottom of screen, 80dp above nav bar |
| Height | 48dp |
| Background | `brand.secondary` (dark) |
| Text | `text.onBrand` (white), `type.body` |
| Radius | `radius.card` (12dp) |
| Duration | 3 seconds. No manual dismiss. |
| Margin | `space.lg` both sides |

**Use toasts for:** Success confirmation on ACTION_SHEET flows, transient error messages.
**Do NOT use toasts for:** FULL_SCREEN success (use success screen instead), persistent errors (use inline error banner).

---

## 9. Bottom Sheet Pattern

| Property | Value |
|---|---|
| Background | `#F7F5FA` (dialog bg from Home v2.3 §1) |
| Top corners | 24dp radius |
| Overlay | 40% black behind sheet |
| Drag handle | Centered, 32dp × 4dp, `stroke.secondary`, `radius.chip` |
| Internal padding | `space.lg` all sides |
| Dismiss | Swipe down / tap overlay / back gesture |

---

## 10. Pill / Badge Pattern

| Property | Value |
|---|---|
| Height | 24dp |
| Horizontal padding | 8dp |
| Radius | `radius.chip` (6dp) |
| Text | `type.chipLabel` (11sp/600) |

| Variant | Background | Text color |
|---|---|---|
| Positive (COMPLETED, VERIFIED) | `bg.positive` | `state.positive` |
| Warning (PROCESSING, PROVISIONAL) | `bg.warning` | `state.warning` |
| Negative (FAILED) | `bg.negative` | `state.negative` |
| Neutral (default) | `bg.secondary` | `text.secondary` |

---

## 11. Nav Link Pattern

**Vertical stacking (B10) — not horizontal.**

| Property | Value |
|---|---|
| Height | 48dp per row |
| Background | `brand.tint` |
| Border | 1dp `brand.stroke` |
| Radius | `radius.chip` (6dp) |
| Text | `type.body`, `brand.primary` |
| Chevron | `›` or Material `chevron_right`, `text.hint`, right-aligned |
| Gap between links | `space.sm` |
| Tap area | Full row width |

**Why bordered + filled (not plain text):** C9 — this user's tappable vocabulary is PhonePe-style bordered elements. Plain text + chevron looks like a FAQ label, not a link.

---

## 12. Collapsible Block Pattern (Drilldowns)

**Must NOT look like FAQ.** FAQ = static text with ▸. Drilldown block = interactive data with visual weight.

| Property | Collapsed | Expanded |
|---|---|---|
| Indicator | ▸ (right), 12dp, `text.hint` | ▾ (down), 12dp, `text.hint` |
| Header | `type.cardIdentity` (14sp/600), `text.primary` | Same |
| State badge | Inline pill (OK/⚠/✗) after header text | Same |
| Background | `bg.surface` | Expanded area: `bg.secondary` |
| Border | 1dp `stroke.primary` bottom | Same |
| Tap target | Full row, 48dp | — |

**What makes it NOT look like FAQ:**
- State badge (pill) next to header → visual weight → "this has live data"
- Background change on expand → spatial separation
- Content inside is data (numbers, metrics, charts), not paragraphs of text
- Only ONE expanded at a time → feels like navigation, not reading

**The test:** Screenshot next to PhonePe's account details accordion. Does yours have equal visual weight? If PhonePe's feels tappable and yours feels like a label → redesign.

---

## 13. Transaction Row Pattern

| Property | Value |
|---|---|
| Height | 64dp minimum |
| Left: Type label | `type.body`, `text.primary`. From label key (A2 — never raw enum). |
| Left below: Reference | `type.bodySmall`, `text.hint`. Connection ID or device ID. |
| Right: Amount | `type.body`. Credit: `state.positive` + "+" prefix. Debit: `state.negative` + "-" prefix. |
| Right below: Date | `type.bodySmall`, `text.secondary`. Hindi date format (7 अप्रैल). |
| Direction signal | Color + prefix (+/-). Never color-only (A3: colorblind-safe). |
| Divider | 1dp `stroke.primary` between rows |
| Tap | Not tappable on explore surfaces. |

---

## 14. Timer + Escalation Stacking Pattern

Timer visual states can stack with escalation prefix (⚠).

| Timer state | Background | Text color |
|---|---|---|
| Normal (within SLA) | None | `text.secondary` |
| Urgent (approaching SLA) | `bg.warning` | `text.primary` |
| Overdue (past SLA) | `bg.overdue` | `state.negative` |

| Stacking | Rendering |
|---|---|
| Overdue + Escalated | `bg.overdue` + ⚠ prefix. Text switches to `state.negative` for contrast. |
| Urgent + Escalated | `bg.warning` + ⚠ prefix. Text stays `text.primary`. |

**Timer background:** Full-width strip behind reason + timer line. Escalation prefix ⚠ is inline, not a separate element.

---

## 15. Drilldown Visual Hierarchy

All drilldowns use the same structure:

```
┌──[Header]─────────────────────────────┐
│  Identity line + state badge           │
│  State summary (1 line)                │
├──[Body]───────────────────────────────┤
│  Detail sections (server-composed)     │
│  Progressive disclosure (C2):          │
│    Layer 1: H1 + State (ONE expanded)  │
│    Layer 2: Metrics (collapsed ▸)      │
│    Layer 3: Historical (collapsed ▸)   │
├──[Footer]─────────────────────────────┤
│  Action area (if applicable)           │
│  Exception link (if applicable — A7)   │
└───────────────────────────────────────┘
```

Uses only existing tokens. No new tokens per drilldown. Internal padding: `space.lg`.

---

## 16. Pagination / Overflow Link Pattern

| Property | Value |
|---|---|
| Format | `"{n} और बाकी →"` where {n} = server-sent remaining count |
| Height | 48dp tap target |
| Text | `type.body`, `brand.primary` |
| Chevron | `›` or `→`, `brand.primary` |
| Position | Below last visible item. Above bottom padding. |
| Tap | Load more (inline append) OR navigate to full list |
| Background | None (transparent). Looks like a text link, not a button. |

**Rules:**
- Count MUST come from server. Client never computes overflow = total - displayed.
- Count must have context. "और 25 बाकी" not just "25." CSP must know 25 WHAT.
- If count = 0 → link hidden. Not "और 0 बाकी."
- Position is always AFTER the last card/item. Never floating. Never between items.
- One pagination link per list. No "page 1 of 5" pattern — this is not a web table.

---

*Rendering Patterns | UX Agent Skills v2.1 | Reference — not rules*
*Use Home v2.3 §1 token names. Use Brand Guardrails v1.1 visual constraints.*
*These patterns are authoritative for visual consistency across modules.*
