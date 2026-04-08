# CSP App — Component Registry & Design System
## Version 1.0

**Extracted from:** Home Visual Spec v2.3 (LOCKED) + Addendum v2.3.1
**Status:** Draft — pending freeze
**Scope:** App-level. Shared by all screens. No screen-specific content.

---

## §1 — Token Sheet (Wiom Figma Aligned)

Source: Wiom CA_Design System Figma. All hex values are Wiom actuals + sunlight-safe defaults.

### §1.1 — Color Tokens

**Token naming convention:** Every token has `light` and `dark` variant. v1.0 implements light only. Dark mode = Tier 1 parameter change.

**Brand**

| Token | Light | Figma Source | Usage |
|---|---|---|---|
| `brand.primary` | `#D9008D` | brand/600 | Primary CTA bg, brand accent |
| `brand.secondary` | `#443152` | brand/secondary | Header bg, dark brand surfaces |
| `brand.tint` | `#FFE5F6` | brand/100 | Brand tinted bg, secondary CTA bg |
| `brand.stroke` | `#FFB2E4` | brand/300 | Low emphasis brand strokes |
| `brand.selection` | `#FFCCED` | brand/200 | Selected item bg, card borders |

**Text**

| Token | Light | Figma Source | Sunlight (×0.7) | Usage |
|---|---|---|---|---|
| `text.primary` | `#161021` | neutral/900 | 13.0:1 PASS | Primary content |
| `text.secondary` | `#5C5469` | neutral/700 darkened | 5.0:1 PASS | Labels, hints, secondary info |
| `text.hint` | `#A7A1B2` | neutral/500 | 1.8:1 (decorative only) | Placeholder, disabled. Never for critical info. |
| `text.inverse` | `#FFFFFF` | neutral/white | — | Text on dark/brand backgrounds |
| `text.onBrand` | `#FFFFFF` | pri_cta_fg | 3.4:1 PASS (large) | Text on brand/600 CTA |

Sunlight fix: Wiom neutral/700 (#665E75) scores 4.3:1 in sunlight — fails WCAG AA. Darkened to #5C5469 → 5.0:1. Use #665E75 only in dark mode or on tinted backgrounds.

**Backgrounds**

| Token | Light | Source | Usage |
|---|---|---|---|
| `bg.screen` | `#F5F6F7` | Grayscale/100 | Screen background |
| `bg.surface` | `#FFFFFF` | neutral/white | Card surfaces |
| `bg.secondary` | `#E8E4F0` | neutral/200 | Tertiary backgrounds |
| `bg.disabled` | `#D7D3E0` | neutral/300 | Disabled state backgrounds |
| `bg.brandTint` | `#FFE5F6` | brand/100 | Brand tinted areas |
| `bg.overdue` | `#FFEBEE` | negative tint | Overdue timer strip |
| `bg.urgent` | `#FFF3E0` | warning tint | Urgent timer strip |
| `bg.positive` | `#E8F5E9` | positive/100 | Success backgrounds |
| `bg.negative` | `#FFEBEE` | negative/100 | Error backgrounds |
| `bg.warning` | `#FFF3E0` | warning/200 | Warning backgrounds |
| `bg.caution` | `#FFF8E1` | caution/200 | Caution backgrounds |
| `bg.info` | `#E3F2FD` | info/100 | Info backgrounds |

**State / Semantic Colors**

| Token | Light | Source | Sunlight on white (×0.7) | Usage |
|---|---|---|---|---|
| `state.positive` | `#2E7D32` | positive/600 | 3.6:1 PASS (large) | Success, compliant |
| `state.negative` | `#C62828` | negative/600 | 4.0:1 PASS (large) | Error, overdue |
| `state.warning` | `#BF360C` | sunlight-safe replacement | 3.9:1 PASS (large) | Urgent |
| `state.caution` | `#E65100` | caution/600 | 2.7:1 (on tinted bg only) | Always on `bg.caution`, never on white |
| `state.info` | `#0D47A1` | info/600 | 6.0:1 PASS | Informational |

All state colors used for text must appear at ≥14sp (large text threshold).

**Strokes & Dividers**

| Token | Light | Source | Usage |
|---|---|---|---|
| `stroke.primary` | `#E8E4F0` | neutral/200 | Card borders, dividers |
| `stroke.secondary` | `#D7D3E0` | neutral/300 | Alternative borders, disabled |
| `stroke.focus` | `#352D42` | neutral/800 | Focused state borders |
| `stroke.brand` | `#FFB2E4` | brand/300 | Brand accent strokes |

### §1.2 — Typography Scale

Font: Noto Sans Devanagari / System default (Material 3). Pre-installed on Android.

Devanagari headroom: All line heights include +4dp for matras.
Tracking: All text ≤12sp uses 0.3-0.4sp letter-spacing.
Scale: 12 / 14 / 16 / 20 / 24 / 32 / 40 / 48. No sizes outside this scale.
Weights: 400 (Regular), 600 (SemiBold), 700 (Bold). No weight 500.

| Token | Size | Weight | Line Height | Tracking | Figma Style | Usage |
|---|---|---|---|---|---|---|
| `type.chipValue` | 20sp | 700 | 32dp (+4) | 0.0sp | T3_20_Bold | Large chip values |
| `type.chipLabel` | 12sp | 600 | 20dp (+4) | 0.3sp | L3_12_Semibold | Chip labels |
| `type.chipState` | 12sp | 600 | 20dp (+4) | 0.3sp | L3_12_Semibold | State labels on chips |
| `type.cardIdentity` | 14sp | 600 | 24dp (+4) | 0.0sp | L2_14_Semibold | Type · #ID · Locality |
| `type.reasonTimer` | 14sp | 600 | 24dp (+4) | 0.0sp | L2_14_Semibold | Merged reason+timer |
| `type.reasonTimerOverdue` | 14sp | 700 | 24dp (+4) | 0.0sp | B2_14→Bold | Overdue merged line |
| `type.cta` | 16sp | 700 | 28dp (+4) | 0.0sp | L1_16_Bold | CTA button labels |
| `type.ctaSecondary` | 14sp | 600 | 24dp (+4) | 0.0sp | L2_14_Semibold | Secondary CTA text |
| `type.body` | 14sp | 400 | 24dp (+4) | 0.0sp | B2_14_Regular | General body text |
| `type.bodySmall` | 12sp | 400 | 20dp (+4) | 0.4sp | B3_12_Regular | Secondary info |
| `type.bannerText` | 14sp | 600 | 24dp (+4) | 0.0sp | L2_14_Semibold | Banner messages |
| `type.batchCount` | 16sp | 700 | 28dp (+4) | 0.0sp | T4_16_Bold | Batch headline |
| `type.batchRow` | 14sp | 400 | 24dp (+4) | 0.0sp | B2_14_Regular | Batch expanded row |
| `type.menuItem` | 16sp | 400 | 28dp (+4) | 0.0sp | L1_16_Regular | Menu drawer items |
| `type.headerTitle` | 16sp | 700 | 28dp (+4) | 0.0sp | T4_16_Bold | Header CSP name |

### §1.3 — Spacing (4dp Grid)

| Token | Value | Usage |
|---|---|---|
| `space.xxs` | 2dp | Dot-to-label gap |
| `space.xs` | 4dp | Icon-to-text, tight inline |
| `space.sm` | 8dp | Between cards, chip internal |
| `space.md` | 12dp | Card content padding |
| `space.lg` | 16dp | Screen horizontal margin |
| `space.xl` | 20dp | Strip horizontal padding |

### §1.4 — Elevation & Borders

Tonal elevation (budget GPU constraint). No shadows except menu drawer and modals.

| Level | Usage | Treatment |
|---|---|---|
| 0 | Screen bg | `bg.screen` |
| 1 | Cards, chips | `bg.surface`, 1dp border `stroke.primary` |
| 2 | Banners, header | `brand.secondary` for header. Banners use severity bg. |
| 4 | Menu drawer | Shadow: `0dp 4dp 12dp rgba(22,16,33,0.25)` (purple-tinted) |

| Token | Value | Usage |
|---|---|---|
| `radius.card` | 12dp | All cards |
| `radius.chip` | 6dp | Assurance chips |
| `radius.cta` | 16dp | CTA buttons |
| `radius.dialog` | 24dp | Bottom sheets, action sheets (top corners only) |
| `border.accentWidth` | 4dp | Left accent border on cards |

### §1.5 — Figma Component Notes

| Component | Figma Value | Note |
|---|---|---|
| Header icon size | 48dp | Wiom standard. Not 24dp icon + 48dp tap target. |
| Input field bg | `#FAF8FC` | Warm purple-tinted. For action sheet fields. |
| Input field border | `#D7D3E0` | Normal. Focused = brand/600. Error = negative/600. |
| Dialog bg | `#F7F5FA` | Warm surface. For bottom sheets / action sheets. |
| Dialog radius | 24dp | Rounder than cards (12dp). |
| Dialog shadow | `0px 2px 10px rgba(0,0,0,1)` | Dialogs use real shadows (modal exception). |

---

## §2 — Shared Components

### §2.1 — Header

```
┌──────────────────────────────────────────┐  48dp, #443152 bg, NO shadow
│ [☰]  CSP Name · Admin          [🔔 2]   │
└──────────────────────────────────────────┘
```

| Element | Spec |
|---|---|
| Height | 48dp |
| Background | `brand.secondary` — no shadow, 1dp bottom border `stroke.primary` |
| Hamburger | Left, 16dp from edge, 48dp icon, 48×48dp tap target |
| CSP name | `type.headerTitle`, `text.inverse`, max 180dp truncated |
| Permission | `· [role_label]`, rgba(255,255,255,0.6), 12sp/600 |
| Bell | Right, 16dp from edge, 48dp icon, 48×48dp tap target |
| Unread badge | 14×14dp circle, `state.negative` bg, 10sp white bold, max "9+" |

**Menu Drawer:** Left-side, 260dp wide, overlay with scrim. CSP name + ID + permission in header. 48dp rows, 24dp icon + Hindi label + English subtitle. Support fixed at bottom, separated by divider + 8dp gap.

### §2.2 — Primary CTA Atom

| Property | Value |
|---|---|
| Background | `brand.primary` (#D9008D) |
| Text | `type.cta` (16sp/700), `text.onBrand` (#FFFFFF) |
| Border radius | `radius.cta` (16dp) |
| Padding | 12dp vertical, 16dp horizontal |
| Height | ~52dp (content-hugging: 12+28+12) |
| Disabled bg | `text.hint` (#A7A1B2) |

### §2.3 — Secondary CTA Atom (filled, NOT text-only)

| Property | Value |
|---|---|
| Background | `brand.tint` (#FFE5F6) |
| Text | `type.ctaSecondary` (14sp/600), `brand.primary` (#D9008D) |
| Border | 1dp `brand.stroke` (#FFB2E4) |
| Border radius | `radius.cta` (16dp) |
| Padding | 12dp vertical, 16dp horizontal |

### §2.4 — Card Container

| Property | Value |
|---|---|
| Background | `bg.surface` |
| Border radius | `radius.card` (12dp) |
| Border | 1dp `stroke.primary` |
| Elevation | Level 1 (tonal) |
| Horizontal margin | `space.lg` (16dp) |
| Internal padding | 12dp |
| Inter-card gap | 10dp |
| Left accent | 4dp width — color per card type |

### §2.5 — Banner Component

Single generic component. Renders from schema: `{ type, severity, text_hi, text_en, color, dismissible }`.

Max 1 visible. Server resolves conflicts — client never chooses which banner to show.

| Property | Value |
|---|---|
| Height | 44dp min |
| Margin | 12dp horizontal, 4dp top |
| Left accent stripe | 3dp, color from severity map |
| Icon | 18dp, severity-dependent |
| Text | `type.bannerText`, severity text color |
| Dismiss | 24dp tap, only if `dismissible: true` |

**Severity map:**

| Severity | bg | text | icon |
|---|---|---|---|
| `warning` | `bg.warning` | `state.warning` | `state.warning` |
| `info` | `bg.info` | `state.info` | `state.info` |
| `critical` | `bg.negative` | `state.negative` | `state.negative` |

### §2.6 — Toast Component

| Property | Value |
|---|---|
| Position | Bottom of screen, above safe area |
| Duration | 2 seconds, auto-dismiss |
| Background | `bg.secondary` (#E8E4F0) |
| Text | `type.body` (14sp/400), `text.primary` |
| Max | 1 toast. New replaces previous. |

### §2.7 — ACTION_SHEET Container

| Property | Value |
|---|---|
| Background | `#F7F5FA` (dialog bg) |
| Radius | `radius.dialog` (24dp, top corners only) |
| Drag handle | 36dp × 4dp, `stroke.secondary`, centered, 12dp from top |
| Overlay | 40% black on content behind |
| Dismiss | Tap overlay, swipe down, or back gesture |
| Confirm CTA | Primary CTA atom. Disabled until required input provided. |

Reusable across all modules. Module specs define the content inside it.

### §2.8 — Type Icons (Task Identity)

| Task Type | Icon | Size | Color |
|---|---|---|---|
| Install | `build` (filled hammer) | 16dp | `text.secondary` |
| Restore | `healing` (filled) | 16dp | `state.negative` (#C62828) |
| NetBox | `router` (filled) | 16dp | `text.secondary` |
| Renewal | `autorenew` (filled) | 16dp | `text.secondary` |

Restore icon inherits `state.negative` because restore = urgent by definition. All others use `text.secondary`.

### §2.9 — StateIcon Component (for state chips)

| State | Icon | Size | Color |
|---|---|---|---|
| COMPLIANT | ✓ (check) | 24dp | `state.positive` |
| AT_RISK | ⚠ (warning triangle) | 24dp | `state.warning` |
| NON_COMPLIANT | ✗ (cross) | 24dp | `state.negative` |
| RECOVERY | ↑ (arrow up) | 24dp | `state.info` |

Shape carries meaning without color (colorblind safe, sunlight safe).

### §2.10 — Empty States

| State | Treatment |
|---|---|
| No tasks | Title + subtitle. Neutral, no emotion, no icon. |
| First time | Welcome title + subtitle. |
| Loading | Shimmer skeleton, 3 cards. No text. |
| Error | Title + subtitle + retry button. |
| Offline | Opacity 0.96 on screen + offline banner. Content visible, CTAs work (queued). |

---

## §3 — Rendering & Accessibility

### §3.1 — Sunlight Contrast

Budget Android screens lose ~30% perceived contrast in direct sunlight. All color pairs must pass after ×0.7 degradation.

`effective_contrast = lab_contrast × 0.7 ≥ WCAG_AA_threshold`

| Pair | Sunlight (×0.7) | Threshold | Verdict |
|---|---|---|---|
| `text.primary` on `bg.surface` | 12.7:1 | 4.5:1 | PASS |
| `text.secondary` on `bg.surface` | 5.0:1 | 4.5:1 | PASS |
| `state.negative` on `bg.surface` | 4.0:1 | 3.0:1 (large) | PASS |
| `state.warning` on `bg.surface` | 3.9:1 | 3.0:1 (large) | PASS |
| `text.onBrand` on `brand.primary` | 3.4:1 | 3.0:1 (large) | PASS |
| `brand.primary` on `brand.tint` | 2.9:1 | 3.0:1 (large) | **BORDERLINE** (border compensates) |

### §3.2 — Devanagari Rendering

All line heights include +4dp headroom for Devanagari matras. Prevents clipping on budget device text renderers.

### §3.3 — Letter-Spacing for Small Text

All text ≤12sp uses 0.3-0.4sp tracking. Improves scan speed on low-DPI, legibility in motion, character discrimination in Devanagari conjuncts.

### §3.4 — Screen Reader

| Element | Description Pattern |
|---|---|
| Hamburger | `[a11y.menuOpen]` |
| Bell | `[a11y.notifications]` with dynamic count |
| Chip | `{label}: {value}. [a11y.chipTapHint]` |
| Task card | 3-stop focus: (1) Identity+Reason, (2) Status, (3) Actions |
| CTA | `{cta_label}, बटन` |

**"Never color alone" rule:** Every status indicator pairs color + text label. No information conveyed by color alone.

### §3.5 — Tonal Elevation

Budget GPUs handle surface tint faster than shadow blur. All elevation uses tonal overlay. Exceptions: menu drawer shadow, dialog/bottom sheet shadows.

### §3.6 — Dark Mode Architecture (Reserved)

Every token has dark variant defined but not active. v1.0 = light only. Activation = Tier 1 parameter change (swap resolution target).

---

## §4 — Accent Border Rules

| Card Type | Accent Color |
|---|---|
| Restore | `accent.restore` = `state.negative` (#C62828) |
| All others | `accent.default` = `#D7D3E0` (neutral/300) |

Future task types added here. Screen specs reference this table, not hardcode colors.

---

*CSP App — Component Registry & Design System v1.0*
*App-level. Shared by all screens. Extracted from Home Visual Spec v2.3 + Addendum v2.3.1.*
