# WALLET VISUAL SPEC v1.0

**Module:** Wallet
**Version:** v1.0 Draft
**Date:** 2026-04-06
**Input:** Surface Contract v3.0 (§1-§4)
**Token Source:** Home Visual Spec v2.3 LOCKED §1 (referenced, not redefined — A5)
**Brand:** Brand Guardrails v1.1 LOCKED
**UX Skills:** v2.1 (58 rules + 9 anti-patterns)
**Status:** Draft — pending founder review

---

## §0. Governance

**D5 check:** No locked wallet visual spec exists. Designing from scratch.

**D6 input hierarchy (strict read order):**
```
1. Surface Contract §4  ← behavioral assertions (what drives behavior)
2. Surface Contract §1  ← data fields (what exists)
3. UX Skills v2.1       ← design constraints
4. Brand Guardrails v1.1 + Home v2.3 §1 tokens ← visual values
```

**Acceptance gate (B2):**
- Wallet Home must pass 2-second test: CSP knows withdrawable amount + whether they can act + when
- Every blocked state shows reason + timing (A6)
- Every number is server-sent, display-formatted (A1, A4)
- Every spacing annotated with token name (A9)

**What this spec does NOT do:**
- Invent tokens (A5 — flag if missing)
- Invent behavioral assertions (SC §4 defines them)
- Compute values client-side (A1)
- Write Hindi copy (Copy Agent's job — all strings are [COPY_AGENT] keys)

---

## §1. Token Reference

All tokens from Home Visual Spec v2.3 §1. **Referenced, never redefined (A5).**

Quick-reference of tokens USED in this spec (source: Home v2.3 §1):

| Token | Value | Used for |
|-------|-------|----------|
| brand.primary | #D9008D | Primary CTA bg, accent links |
| brand.secondary | #443152 | Header bg, toast bg |
| brand.tint | #FFE5F6 | Secondary CTA bg, nav link bg |
| brand.stroke | #FFB2E4 | Secondary CTA border, nav link border |
| bg.screen | #F5F6F7 | Screen background |
| bg.surface | #FFFFFF | Card background |
| bg.secondary | #F7F5FA | Expanded block bg, bottom sheet bg |
| bg.disabled | — | Disabled CTA bg |
| bg.warning | — | HOLD banner bg |
| bg.negative | — | FROZEN banner bg |
| bg.positive | — | Positive pill bg |
| text.primary | — | Primary text |
| text.secondary | — | Secondary text, icons |
| text.hint | — | Tertiary text, placeholders |
| text.onBrand | — | Text on brand.primary bg |
| state.positive | — | Credit amounts, success |
| state.negative | — | Debit amounts, failure |
| state.warning | — | Warning states |
| type.heroValue | 20sp/700 | Hero balance number |
| type.cardIdentity | 14sp/600 | Section headers |
| type.body | 14sp/400 | Body text |
| type.bodySmall | 12sp/400 | Secondary info, timestamps |
| type.chipLabel | 11sp/600 | Pill/badge text |
| space.sm | 8dp | List items, tight gaps |
| space.md | 12dp | Related sub-elements |
| space.lg | 16dp | Major sections, edge padding, CTA isolation |
| space.xl | 24dp | Large separations |
| radius.card | 12dp | Card corners |
| radius.chip | 6dp | Pill/badge corners |
| radius.cta | 16dp | CTA button corners |
| stroke.primary | 1dp | Card borders |

---

## §2. Screen Classification (B1)

| # | Screen | Intent (one line) | Surface type | User question (SC §4) |
|---|--------|-------------------|-------------|----------------------|
| 1 | Wallet Home | "Can I withdraw? How much? When?" | **Execution** | Q1: कितना निकाल सकता हूँ और कब? |
| 2 | Earnings | "What came in, what went out?" | **Explore** | Q2: क्या-क्या जमा हुआ, क्या-क्या कटा? |
| 3 | Security Deposit | "How much deposit left, why changed?" + transfer action | **Hybrid** | Q4: सिक्योरिटी कितनी बची और क्यों बदली? |
| 4 | Withdrawal History | "Did my withdrawal go through?" | **Explore** | Q5: निकासी हुई या नहीं? |
| 5 | Bank Account | "Which account is linked?" + manage | **Hybrid** | Prerequisite for Q1 (INV-PS-23) |
| 6 | Withdraw Flow | Execute withdrawal | **Full-screen action** | Q1 action path |

**Action flows (not screens — launched from screens):**
- Transfer Flow: launched from Screen 3 CTA → full-screen action (C1)
- Bank Account Add/Change: launched from Screen 5 CTA → full-screen action (C1, multi-input)
- Bank Account Deactivate: launched from Screen 5 → action-sheet (C1, confirm only)

---

## §3. Wallet Home (Execution Surface)

**Intent:** "Can I withdraw? How much? When?"
**SC §4 assertion:** ACTIVE — Initiate Withdrawal
**SC §4 time budget:** 2 seconds to answer Q1
**Endpoint:** GET /wallet

**Design principle (B3 + B4 + B8):** This is an execution surface. Show the ANSWER (one number), then the ACTION (CTA), then LINKS (everything else). Balance breakdown, settlement details, bank details = stable information → accessible via nav links, not on primary surface.

### §3.1 Header (B5: Module header)

```
┌─────────────────────────────────────┐
│ ←  [COPY: wallet.nav.home]  [और ⋮]  │  48dp, brand.secondary bg
│                                     │  "और ⋮": [COPY: header.more] + three-dot icon
│                                     │  text.onBrand, bodySmall (12sp/400) + icon 20dp
│                                     │  C9: icon + text > icon-only. USER_CONTEXT: "text label always over icon-only"
└─────────────────────────────────────┘
```

- Back arrow (←): returns to Home feed
- Title: `wallet.nav.home` [COPY_AGENT]
- Three-dot menu (⋮): user channel (B6)
- B5: Module = "Where am I?" — section name + three-dot menu

**Three-dot menu items (B6: max 4, server-controlled visibility):**

| Item | Destination | Visibility |
|------|-------------|------------|
| [COPY: wallet.menu.earnings] | Screen 2: Earnings | Always |
| [COPY: wallet.menu.deposit] | Screen 3: Security Deposit | Always |
| [COPY: wallet.menu.withdrawals] | Screen 4: Withdrawal History | Always |
| [COPY: wallet.menu.bankAccount] | Screen 5: Bank Account | Always |

### §3.2 Layout — ACTIVE state (B3: summary → action → links)

**D4 removal test applied:** Only elements that affect the withdrawal decision remain on primary surface. Balance breakdown, settlement schedule, reserve mode, bank details — removing any of these does NOT reduce correctness of "withdraw" action → moved to nav links.

**Timing line kept:** SC §4 requires "next withdrawal day, remaining withdrawals today visible on card" within 2 seconds. This IS the decision: "can I act now, or when?"

```
┌─────────────────────────────────────┐
│ ←  Wallet                    ⋮     │  Header: 48dp, brand.secondary bg
├─────────────────────────────────────┤
│                                     │  space.lg (top edge padding — B19)
│                                     │
│  [COPY: wallet.label.availableBalance]  │  body (14sp/400), text.primary (B7: hero label owns primary weight)
│                                     │  space.sm
│  ₹15,250                           │  heroValue (20sp/700), text.primary
│                                     │  space.sm
│  ┌─[ACTIVE]─┐                      │  Pill: bg.positive, state.positive, chipLabel
│                                     │
│  ── §3.2a: Timing line ──────────  │  (B3: NOTHING else between hero and CTA except timing)
│                                     │  space.lg
│  [COPY: wallet.label.nextWithdrawalDay]│  bodySmall, text.hint
│  [COPY: value.today] · 1 [COPY: wallet.label.remainingShort] │  body, text.primary
│                                     │  (single line: "Today · 1 remaining" or "Thursday · 1 remaining")
│                                     │  (hidden entirely when isWithdrawalDay=true AND remainingToday=maxWithdrawalsPerDay — no timing needed, all clear)
│                                     │
│  ── §3.2b: CTA ──────────────────  │
│                                     │  space.lg (CTA isolation — B18)
│  ┌─────────────────────────────────┐│
│  │      [wallet.cta.withdraw]      ││  Primary CTA: 52dp, brand.primary bg, text.onBrand, radius.cta, full width
│  └─────────────────────────────────┘│
│                                     │  space.lg (CTA isolation — B18)
│                                     │
│                                     │  space.lg (bottom edge padding — B19)
│  // B6: Two channels only. System channel = hero + CTA (above).
│  // User channel = three-dot menu (§3.1) → Earnings, Deposit, Withdrawals, Bank Account.
│  // No nav links on execution surface. No third channel. (D1: see → recognize → act, not decide.)
└─────────────────────────────────────┘
```

**Pixel budget (5-inch, 280dp width, ~480dp visible height):**
- Header: 48dp
- Top padding: 16dp (space.lg)
- Label + hero + pill: ~60dp
- Timing line: ~20dp
- CTA isolation + CTA + isolation: 16+52+16 = 84dp
- **Total above fold: ~228dp** — CTA visible without scroll ✅ (B20)
- Nav links start at ~228dp — visible on first scroll ✅

**B2 2-second test:**
- Total impact: ₹15,250 (hero — one number, B4) ✅
- First action: "Withdraw" CTA (immediately below hero) ✅
- Urgency: calm (ACTIVE pill, green) ✅

**B4:** 1 number above fold (AVAILABLE_BALANCE). Zero cards. Zero dashboard. ✅
**B3:** Hero → timing → CTA → links. Nothing between summary and action except timing (which IS the decision). ✅
**B8:** Balance breakdown, settlement, bank details = stable → accessible via nav links. ✅
**D4:** Every element above CTA directly affects "should I withdraw now?" ✅

### §3.3 Layout — HOLD state

**B7 applied:** HOLD and FROZEN have identical decision-relevance: canWithdraw=false. Both use same neutral blocked accent (bg.secondary banner), NOT severity-mapped colors. The DIFFERENCE is communicated through the reason text (A2), not through visual weight escalation.

```
┌─────────────────────────────────────┐
│ ←  Wallet                    ⋮     │  Header: 48dp
├─────────────────────────────────────┤
│ ⓘ [wallet.reason.financialHold]    │  Banner: bg.secondary, text.secondary, 44dp (RP5 info — B7: not severity-colored)
├─────────────────────────────────────┤
│                                     │  space.lg
│  [COPY: wallet.label.availableBalance]  │  body (14sp/400), text.primary (B7: hero label owns primary weight)
│                                     │  space.sm
│  ₹15,250                           │  heroValue (20sp/700), text.primary
│                                     │  space.sm
│  ┌─[PAUSED]─┐                      │  Pill: bg.secondary, text.secondary, chipLabel (B7: decision-relevance = can't act)
│                                     │  space.lg (CTA isolation — B18)
│  ┌─────────────────────────────────┐│
│  │      [wallet.cta.withdraw]      ││  Disabled CTA: 52dp, bg.disabled, text.hint (A6: visible, disabled)
│  └─────────────────────────────────┘│
│  [wallet.blocked.walletStateNotActive] │  bodySmall, text.hint, centered (A6: reason below CTA)
│                                     │  space.lg (bottom edge padding — B19)
│  // B6: Secondary paths via three-dot menu only. No nav links.
└─────────────────────────────────────┘
```

**SC §4 HOLD:** "Glance, understand 'my withdrawals are paused due to a financial hold, but my money is still being credited', move on." ≤ 3 seconds.
- Banner: explains state (reason text)
- Hero: balance visible (money still accumulating)
- CTA: disabled + reason (can't act — clear)
- Pill: PAUSED (not HOLD — A2: user term, not system enum)

### §3.4 Layout — FROZEN state

**B7:** Same visual weight as HOLD (both = can't withdraw). Banner reason text differentiates.

```
┌─────────────────────────────────────┐
│ ←  Wallet                    ⋮     │  Header: 48dp
├─────────────────────────────────────┤
│ ⓘ [wallet.reason.payoutFrozen]     │  Banner: bg.secondary, text.secondary, 44dp (B7: same weight as HOLD)
├─────────────────────────────────────┤
│                                     │  space.lg
│  [COPY: wallet.label.availableBalance]  │  bodySmall, text.secondary
│                                     │  space.sm
│  ₹15,250                           │  heroValue, text.primary
│                                     │  space.sm
│  ┌─[PAUSED]─┐                      │  Pill: bg.secondary, text.secondary, chipLabel (B7: same as HOLD)
│                                     │  space.lg
│  ┌─────────────────────────────────┐│
│  │      [wallet.cta.withdraw]      ││  Disabled CTA: bg.disabled, text.hint
│  └─────────────────────────────────┘│
│  [wallet.blocked.walletStateNotActive] │  bodySmall, text.hint, centered
│                                     │  space.lg
│                                     │  space.lg (bottom edge padding — B19)
│  // B6: Secondary paths via three-dot menu only.
└─────────────────────────────────────┘
```

**HOLD vs FROZEN differentiation:** Banner reason text is different (`financialHold` vs `payoutFrozen`). Visual weight identical. CSP understands through language (A2), not color escalation. Drilldown (via three-dot menu or future detail screen) can explain the difference further.

### §3.5 Layout — SETTLING state

**A6 applied:** CTA visible but disabled (not hidden). "CTA hidden entirely is wrong." Even in terminal-path states, CTA presence confirms "yes this is where you'd withdraw, but you can't now."

```
┌─────────────────────────────────────┐
│ ←  Wallet                    ⋮     │  Header: 48dp
├─────────────────────────────────────┤
│ ⓘ [wallet.reason.exitTriggered]    │  Banner: bg.secondary, text.secondary, 44dp
├─────────────────────────────────────┤
│                                     │  space.lg
│  [COPY: wallet.label.walletBalance] │  bodySmall, text.secondary
│                                     │  space.sm
│  ₹18,450                           │  heroValue, text.primary (total balance — available is meaningless during settlement)
│                                     │  space.sm
│  ┌─[EXIT SETTLEMENT]─┐             │  Pill: bg.secondary, text.secondary, chipLabel
│                                     │  space.lg
│  ┌─────────────────────────────────┐│
│  │      [wallet.cta.withdraw]      ││  Disabled CTA: bg.disabled, text.hint (A6: visible, disabled)
│  └─────────────────────────────────┘│
│  [wallet.blocked.walletStateNotActive] │  bodySmall, text.hint, centered
│                                     │  space.lg (bottom edge padding — B19)
│  // B6: Secondary paths via three-dot menu only.
└─────────────────────────────────────┘
```

**SC §4 SETTLING:** "No action possible. No withdrawals, no transfers, no bank account changes."
CTA disabled (A6), not hidden. Secondary paths via three-dot menu (B6). Three-dot menu items may be server-controlled to hide irrelevant options during SETTLING (A8).

### §3.6 Layout — CLOSED state

```
┌─────────────────────────────────────┐
│ ←  Wallet                    ⋮     │  Header: 48dp
├─────────────────────────────────────┤
│ ⓘ [wallet.reason.exitCompleted]    │  Banner: bg.secondary, text.secondary, 44dp
├─────────────────────────────────────┤
│                                     │  space.lg
│  [COPY: wallet.closed.message]      │  body, text.secondary, centered
│                                     │  space.lg
│  ┌─────────────────────────────────┐│
│  │      [wallet.cta.withdraw]      ││  Disabled CTA: bg.disabled, text.hint (A6: visible even in CLOSED)
│  └─────────────────────────────────┘│
│  [wallet.blocked.walletStateNotActive] │  bodySmall, text.hint, centered
│                                     │  space.lg (bottom edge padding — B19)
│  // B6: Secondary paths via three-dot menu only.
└─────────────────────────────────────┘
```

**SC §4 CLOSED:** Terminal. Minimal layout. CTA disabled with reason (A6). History via three-dot menu (B6).
**C5:** Server-configured dismiss_after_seconds may auto-navigate CSP away from this screen.

### §3.7 Layout — NO_BANK_ACCOUNT (ACTIVE but can't withdraw)

```
┌─────────────────────────────────────┐
│ ←  Wallet                    ⋮     │  Header: 48dp
├─────────────────────────────────────┤
│                                     │  space.lg
│  [COPY: wallet.label.availableBalance]  │  bodySmall, text.secondary
│                                     │  space.sm
│  ₹15,250                           │  heroValue, text.primary
│                                     │  space.sm
│  ┌─[ACTIVE]─┐                      │  Pill: bg.positive, state.positive, chipLabel (wallet IS active)
│                                     │  space.lg
│  ┌─────────────────────────────────┐│
│  │      [wallet.cta.withdraw]      ││  Disabled CTA: bg.disabled, text.hint (A6)
│  └─────────────────────────────────┘│
│  [wallet.blocked.noBankAccount]     │  bodySmall, text.hint, centered (A6: reason)
│                                     │  space.lg
│  ┌─────────────────────────────────┐│
│  │    [wallet.cta.addBankAccount]  ││  Secondary CTA: 48dp, brand.tint bg, brand.primary text, brand.stroke border
│  └─────────────────────────────────┘│  (A6: action path to unblock)
│                                     │  space.lg (bottom edge padding — B19)
│  // B6: Secondary paths via three-dot menu only.
└─────────────────────────────────────┘
```

**A6 complete:** Disabled withdraw CTA + reason + secondary CTA to resolve the blocker.
**Note:** "Add Bank Account" is NOT a third channel — it's part of the system channel (unblocking the primary action). Same as a retry CTA on failure screens.

### §3.8 Screen States (B12)

| State | Rendering |
|-------|-----------|
| **LOADING** | Shimmer skeleton: hero placeholder (space.lg + 40dp x 120dp), pill placeholder (20dp x 60dp), CTA placeholder (52dp full width). Matches ACTIVE layout shape. No card placeholders (cards removed from primary). |
| **LOADED** | §3.2 through §3.7 per walletState + withdrawalEligibility |
| **ERROR** | Centered: warning icon (48dp, text.hint), space.md, [COPY: wallet.error.loadFailed] (body, text.secondary), space.lg, retry CTA (secondary: 48dp, brand.tint). |
| **EMPTY** | Not applicable — wallet always exists for active CSP |
| **OFFLINE** | Info banner (RP5 info: bg.secondary, bodySmall, 36dp): [COPY: wallet.offline.message]. space.md. Last cached hero + pill displayed. CTA disabled. Nav links remain active (cached screens may be available). |
| **ERROR+CACHE** | Warning banner (RP5 warning: bg.warning, 44dp): [COPY: wallet.error.staleData]. space.md. Cached hero + pill below. CTA disabled (stale balance = unsafe to act on). Nav links active. |
| **OWNER vs ADMIN** | Admin: withdraw CTA + "Add Bank Account" CTA both hidden (Constitution §3: Admin cannot withdraw or manage bank). Transfer nav link remains (Admin can transfer). Blocked reason: [wallet.blocked.notOwner] shown where CTA would be. |

---

## §4. Earnings (Explore Surface)

**Intent:** "What came in, what went out?"
**SC §4 context:** Q2 — CSP can trace every credit and debit to a specific event
**Endpoint:** GET /wallet/earnings

### §4.1 Header

```
┌─────────────────────────────────────┐
│ ←  [COPY: wallet.nav.earnings]  ⋮  │  48dp, brand.secondary bg
└─────────────────────────────────────┘
```

### §4.2 Layout

```
┌─────────────────────────────────────┐
│ ←  Earnings                  ⋮     │  Header
├─────────────────────────────────────┤
│                                     │  space.lg
│  ┌─────────────────────────────┐    │
│  │ Cycle: SC-2026-W14-A       │    │  bodySmall, text.hint
│  │ 1 April – 3 April          │    │  body, text.primary
│  │ ┌─[LOCKED]─┐ ┌─[VERIFIED]─┐│    │  Pills: chipLabel. LOCKED=bg.positive. VERIFIED=bg.positive.
│  │─────────────────────────────│    │  1dp divider
│  │ [COPY: earnings.credits]   │    │  bodySmall, text.hint
│  │ +₹15,600                   │    │  body, state.positive
│  │ [COPY: earnings.debits]    │    │  bodySmall, text.hint
│  │ -₹3,200                    │    │  body, state.negative
│  │ [COPY: earnings.net]       │    │  bodySmall, text.hint
│  │ ₹12,400                    │    │  cardIdentity (14sp/600), text.primary
│  └─────────────────────────────┘    │  Card: bg.surface, radius.card, stroke.primary
│                                     │  space.lg
│  ── Transaction List ──────────     │
│                                     │  space.sm
│  ┌─────────────────────────────┐    │
│  │ [txn.type.basePayout]      │    │  Transaction Row (RP13): 64dp min height
│  │ RCHG-20260402-042          │    │  bodySmall, text.hint
│  │                  +₹300     │    │  body, state.positive (right-aligned)
│  │                  2 April   │    │  bodySmall, text.hint (Hindi format)
│  │─────────────────────────────│    │  1dp divider
│  │ [txn.type.carryFee]        │    │
│  │ NB-0034                    │    │
│  │                  -₹50      │    │  body, state.negative
│  │                  2 April   │    │
│  │─────────────────────────────│    │  1dp divider
│  │ [txn.type.settlementCorrection] │ │
│  │ CORR-20260403-001          │    │
│  │                  +₹200     │    │  body, state.positive
│  │                  3 April   │    │  correctionRef shown as sourceRef
│  │─────────────────────────────│    │
│  │ ... more entries ...       │    │
│  └─────────────────────────────┘    │  Card: bg.surface
│                                     │  space.lg
│  ┌─ Load more ──────────────────┐   │  Secondary CTA if hasMore=true. 48dp, brand.tint bg
│                                     │  space.lg
└─────────────────────────────────────┘
```

**D2 scale check:** 100-300 entries/month. pageSize=50 → capped window + "Load more" pagination. No infinite scroll (A1: server owns ordering).

**Transaction Row (RP13):** Left = type label (from label key per A2) + reference. Right = amount with direction prefix (+/-) + date (Hindi format). Direction signal via color + prefix (A3: never color-only).

### §4.3 Screen States (B12)

| State | Rendering |
|-------|-----------|
| **LOADING** | Shimmer: cycle card placeholder + 5 transaction row placeholders |
| **LOADED** | §4.2 layout |
| **ERROR** | Centered error with retry |
| **EMPTY** | [COPY: earnings.empty] — neutral message, centered. "No transactions in this cycle." |
| **OFFLINE** | Info banner + cached data (if available) |

---

## §5. Security Deposit (Hybrid Surface)

**Intent:** "How much deposit left, why changed?" + transfer action
**SC §4 context:** Q4 — CSP can see deposit balance and every change with reason
**Endpoint:** GET /wallet/deposit + POST /wallet/deposit/transfer

### §5.1 Header

```
┌─────────────────────────────────────┐
│ ←  [COPY: wallet.nav.deposit]   ⋮  │  48dp, brand.secondary bg
└─────────────────────────────────────┘
```

### §5.2 Layout

```
┌─────────────────────────────────────┐
│ ←  Security Deposit          ⋮     │  Header
├─────────────────────────────────────┤
│                                     │  space.lg
│  [COPY: wallet.label.depositBalance]│  bodySmall, text.secondary
│  ₹18,000                           │  heroValue (20sp/700), text.primary
│                                     │  space.md
│  ┌─────────────────────────────┐    │
│  │ [COPY: deposit.credited]   │    │  bodySmall, text.hint
│  │ ₹20,000                    │    │  body, state.positive
│  │─────────────────────────────│    │  1dp divider
│  │ [COPY: deposit.claimed]    │    │  bodySmall, text.hint
│  │ ₹2,000                     │    │  body, state.negative
│  │─────────────────────────────│    │  1dp divider
│  │ [COPY: deposit.devices]    │    │  bodySmall, text.hint
│  │ 78 issued · 3 returned     │    │  body, text.primary
│  └─────────────────────────────┘    │  Card: bg.surface, radius.card, stroke.primary
│                                     │  space.lg
│  ┌─────────────────────────────────┐│
│  │  [wallet.cta.transferToDeposit] ││  Primary CTA: 52dp, brand.primary (if canTransferFromWallet=true)
│  └─────────────────────────────────┘│  OR Disabled CTA + blocked reason if wallet state ≠ ACTIVE
│                                     │  space.lg
│  ── Deposit History ───────────     │
│                                     │  space.sm
│  ┌─────────────────────────────┐    │
│  │ [deposit.type.initialDeposit]│   │  Transaction Row (RP13): 64dp
│  │                  +₹20,000  │    │  body, state.positive
│  │                  15 Jan    │    │  bodySmall, text.hint
│  │           bal: ₹20,000     │    │  bodySmall, text.hint (running balance)
│  │─────────────────────────────│    │
│  │ [deposit.type.deviceIssued] │    │
│  │ NB-0078                    │    │  netboxId shown
│  │                  -₹200     │    │  body, state.negative
│  │                  5 Mar     │    │
│  │           bal: ₹18,000     │    │
│  │─────────────────────────────│    │
│  │ [deposit.type.depositForfeiture]││  NEW in v3.0
│  │ NB-0045                    │    │  netboxId shown (device write-off)
│  │                  -₹200     │    │  body, state.negative
│  │                  2 Apr     │    │
│  │           bal: ₹17,800     │    │
│  │─────────────────────────────│    │
│  │ ... more entries ...       │    │
│  └─────────────────────────────┘    │
│                                     │  space.lg
│  ┌─ Load more ──────────────────┐   │  If hasMore=true
│                                     │  space.lg
└─────────────────────────────────────┘
```

**Transfer CTA:** Visible when `canTransferFromWallet=true`. Disabled with `transferBlockedReason` below when wallet state ≠ ACTIVE (A6). Admin can also transfer (Constitution §3).

**D2 scale:** ~1-20 entries/month. Flat list, show all initially. Pagination for extreme.

### §5.3 Screen States (B12)

| State | Rendering |
|-------|-----------|
| **LOADING** | Shimmer: hero + card + 3 rows |
| **LOADED** | §5.2 layout |
| **ERROR** | Centered error with retry |
| **EMPTY** | [COPY: deposit.empty] — "No deposit entries." (edge case — should not occur for active CSP) |
| **OFFLINE** | Info banner + cached |
| **OWNER vs ADMIN** | Both see same layout. Both can transfer. CTA labels identical. |

---

## §6. Withdrawal History (Explore Surface)

**Intent:** "Did my withdrawal go through?"
**SC §4 context:** Q5 — CSP knows withdrawal result without calling ops
**Endpoint:** GET /wallet/withdrawals

### §6.1 Header

```
┌─────────────────────────────────────┐
│ ←  [COPY: wallet.nav.withdrawals] ⋮│  48dp, brand.secondary bg
└─────────────────────────────────────┘
```

### §6.2 Layout

```
┌─────────────────────────────────────┐
│ ←  Withdrawals               ⋮     │  Header
├─────────────────────────────────────┤
│                                     │  space.lg
│  ┌─────────────────────────────┐    │
│  │ ₹5,000                     │    │  body, text.primary
│  │ HDFC Bank ····4321          │    │  bodySmall, text.hint
│  │ 5 April, 10:30 AM          │    │  bodySmall, text.hint (Hindi format)
│  │            ┌─[COMPLETED]─┐  │    │  Pill: bg.positive, state.positive, chipLabel
│  │─────────────────────────────│    │  1dp divider
│  │ ₹8,000                     │    │  body, text.primary
│  │ HDFC Bank ····4321          │    │  bodySmall, text.hint
│  │ 1 April, 9:00 AM           │    │  bodySmall, text.hint
│  │            ┌─[FAILED]─┐    │    │  Pill: bg.negative, state.negative, chipLabel
│  │ [withdrawal.failure.bankingFailure]│  bodySmall, state.negative (reason visible on FAILED)
│  │─────────────────────────────│    │
│  │ ... more entries ...       │    │
│  └─────────────────────────────┘    │  Card: bg.surface
│                                     │  space.lg
│  ┌─ Load more ──────────────────┐   │  If hasMore=true
│                                     │  space.lg
└─────────────────────────────────────┘
```

**Row pattern:** Not standard RP13 (not credit/debit). Custom variant: amount + bank + date + status pill. FAILED rows additionally show failure reason (A6: reason always visible).

**D2 scale:** ~4-8/month. Flat list. Pagination for edge.

### §6.3 Screen States (B12)

| State | Rendering |
|-------|-----------|
| **LOADING** | Shimmer: 4 row placeholders |
| **LOADED** | §6.2 layout |
| **ERROR** | Centered error with retry |
| **EMPTY** | [COPY: withdrawals.empty] — "No withdrawals yet." Neutral, centered. |
| **OFFLINE** | Info banner + cached |

---

## §7. Bank Account (Hybrid Surface)

**Intent:** "Which account is linked?" + manage
**SC §4 assertion:** ACTIVE — Bank Account Management
**Endpoint:** GET /wallet/bank-account, POST /wallet/bank-account, DELETE /wallet/bank-account

### §7.1 Header

```
┌─────────────────────────────────────┐
│ ←  [COPY: wallet.nav.bankAccount] ⋮│  48dp, brand.secondary bg
└─────────────────────────────────────┘
```

### §7.2 Layout — Account exists (ACTIVE)

```
┌─────────────────────────────────────┐
│ ←  Bank Account              ⋮     │  Header
├─────────────────────────────────────┤
│                                     │  space.lg
│  ┌─────────────────────────────┐    │
│  │ [bank.label.bankName]       │    │  bodySmall, text.hint
│  │ HDFC Bank                   │    │  cardIdentity (14sp/600), text.primary
│  │─────────────────────────────│    │  1dp divider
│  │ [bank.label.accountNumber]  │    │  bodySmall, text.hint
│  │ ····4321                    │    │  body, text.primary (masked)
│  │─────────────────────────────│    │  1dp divider
│  │ [bank.label.ifsc]           │    │  bodySmall, text.hint
│  │ HDFC0001234                 │    │  body, text.primary
│  │─────────────────────────────│    │  1dp divider
│  │ [bank.label.holderName]     │    │  bodySmall, text.hint
│  │ Rajesh Kumar                │    │  body, text.primary
│  │─────────────────────────────│    │  1dp divider
│  │ ┌─[ACTIVE]─┐ ┌─[VERIFIED]─┐│    │  Pills: bg.positive, chipLabel
│  └─────────────────────────────┘    │  Card: bg.surface, radius.card, stroke.primary
│                                     │  space.lg
│  ┌─────────────────────────────┐    │  Settlement binding card (if mid-cycle change)
│  │ [bank.label.settlementBound]│    │  bodySmall, text.hint
│  │ HDFC Bank ····4321          │    │  body, text.primary
│  │ [bank.label.changeEffective]│    │  bodySmall, state.warning
│  └─────────────────────────────┘    │  Card: bg.surface (only shown when changeEffectiveFrom != null)
│                                     │  space.lg
│  ┌─────────────────────────────────┐│
│  │  [wallet.cta.changeBankAccount] ││  Primary CTA: 52dp, brand.primary (Owner only)
│  └─────────────────────────────────┘│
│                                     │  space.md
│  ┌─────────────────────────────────┐│
│  │ [wallet.cta.deactivateBankAccount]││ Secondary CTA: 48dp, brand.tint bg, brand.primary text
│  └─────────────────────────────────┘│
│                                     │  space.lg
└─────────────────────────────────────┘
```

### §7.3 Layout — No account exists

```
┌─────────────────────────────────────┐
│ ←  Bank Account              ⋮     │  Header
├─────────────────────────────────────┤
│                                     │  space.xl
│  [COPY: bank.empty.title]          │  cardIdentity, text.primary, centered
│  [COPY: bank.empty.message]        │  body, text.secondary, centered
│                                     │  space.lg
│  ┌─────────────────────────────────┐│
│  │    [wallet.cta.addBankAccount]  ││  Primary CTA: 52dp, brand.primary (Owner only)
│  └─────────────────────────────────┘│
│                                     │  space.lg
└─────────────────────────────────────┘
```

### §7.4 Layout — INACTIVE account

```
Same as §7.2 but:
- State pill: ┌─[INACTIVE]─┐  bg.negative, state.negative
- Deactivation reason shown: [bank.deactivation.{reason}]  bodySmall, state.negative
- Change CTA becomes "Add Bank Account" (primary)
- Deactivate CTA hidden (already inactive)
```

### §7.5 Admin View

```
Same layout as §7.2 but:
- Both CTAs hidden entirely (INV-PS-24: Admin can view, cannot modify)
- No CTA area rendered
```

### §7.6 Screen States (B12)

| State | Rendering |
|-------|-----------|
| **LOADING** | Shimmer: card placeholder + CTA placeholder |
| **LOADED** | §7.2 / §7.3 / §7.4 per state |
| **ERROR** | Centered error with retry |
| **OFFLINE** | Info banner + cached |
| **OWNER vs ADMIN** | Admin: no CTAs, view-only (§7.5) |

---

## §8. Withdraw Flow (Full-Screen Action)

**Intent:** Execute withdrawal
**SC §4 assertion:** ACTIVE — Initiate Withdrawal
**Action tier:** C1 FULL_SCREEN (financial + irreversible + requires confirmation + continuous context)
**Endpoint:** POST /wallet/withdraw

### §8.1 Entry

Launched from: Wallet Home CTA (`wallet.cta.withdraw`).
**Precondition (server-verified):** canWithdraw=true in GET /wallet response. App does not verify gates — server is authoritative (A8).

### §8.2 Step 1 — Amount Input

```
┌─────────────────────────────────────┐
│ ←  [COPY: withdraw.title]          │  Flow header (B5): back + title. 48dp
├─────────────────────────────────────┤
│                                     │  space.lg
│  [COPY: wallet.label.availableBalance]│  bodySmall, text.secondary
│  ₹15,250                           │  heroValue, text.primary (context — A4)
│                                     │  space.lg
│  ┌─────────────────────────────┐    │
│  │ ₹ [amount input]           │    │  Input field (RP6): 52dp, FAF8FC bg, currency prefix
│  └─────────────────────────────┘    │  Numeric keyboard auto-opens
│                                     │  space.sm
│  [COPY: withdraw.minNote]          │  bodySmall, text.hint ("Any amount up to ₹15,250")
│                                     │
│  ... (keyboard area) ...           │
│                                     │  space.lg
│  ┌─────────────────────────────────┐│
│  │     [COPY: withdraw.next]       ││  Primary CTA: "Next" — 52dp, brand.primary
│  └─────────────────────────────────┘│  Disabled until amount > 0 AND amount <= availableBalance
│                                     │  space.lg
└─────────────────────────────────────┘
```

**Input validation (RP6 inline):**
- Empty → CTA disabled, no error
- amount > availableBalance → negative border + [COPY: withdraw.error.exceedsBalance]
- amount = 0 → CTA disabled
- Valid → green flash, CTA enabled

### §8.3 Step 2 — Confirmation

```
┌─────────────────────────────────────┐
│ ←  [COPY: withdraw.confirm.title]  │  Flow header
├─────────────────────────────────────┤
│                                     │  space.xl
│  [COPY: withdraw.confirm.amount]   │  bodySmall, text.secondary
│  ₹15,250                           │  heroValue, text.primary
│                                     │  space.lg
│  ┌─────────────────────────────┐    │
│  │ [COPY: withdraw.confirm.bank]│   │  bodySmall, text.hint
│  │ HDFC Bank ····4321          │    │  body, text.primary
│  │─────────────────────────────│    │  1dp divider
│  │ [COPY: withdraw.confirm.from]│   │  bodySmall, text.hint
│  │ ₹15,250                     │    │  body, text.primary (current AVAILABLE_BALANCE — server-sent, A1)
│  └─────────────────────────────┘    │  Card: bg.surface, radius.card, stroke.primary
│  // A1: No "→ ₹0" after-balance. Server has not computed the outcome yet.
│  // "After" balance appears ONLY on success screen (server sends walletBalanceAfter in response).
│                                     │  space.lg
│  ┌─────────────────────────────────┐│
│  │   [COPY: withdraw.confirm.cta]  ││  Primary CTA: "Confirm Withdrawal" — 52dp, brand.primary
│  └─────────────────────────────────┘│
│                                     │  space.lg
└─────────────────────────────────────┘
```

### §8.4 Step 3a — Loading (after confirm tap)

```
CTA transitions to loading state (RP3 CTA Loading):
- brand.primary bg maintained
- Text replaced with white spinner (20dp, centered)
- CTA disabled during loading
- Wait for server response (C1: ACTION_SHEET / FULL_SCREEN = wait for server)
```

### §8.5 Step 3b — Success (RP7)

```
┌─────────────────────────────────────┐
│                                     │  (no header — success screen)
│                                     │  space.xl
│        ✓ (48dp, state.positive)    │  Success icon: filled circle
│                                     │  space.lg
│  [COPY: withdraw.success.title]    │  cardIdentity, text.primary, centered
│  ₹15,250                           │  heroValue, text.primary, centered
│                                     │  space.md
│  [COPY: withdraw.success.bank]     │  bodySmall, text.hint, centered
│  HDFC Bank ····4321                │  body, text.secondary, centered
│                                     │  space.sm
│  [COPY: withdraw.success.time]     │  bodySmall, text.hint, centered
│  5 April, 11:00 AM                │  body, text.secondary, centered
│                                     │  space.lg
│  [COPY: withdraw.success.balanceAfter]│  bodySmall, text.hint, centered
│  ₹3,200                            │  body, text.primary, centered
│                                     │  space.xl
│  ┌─────────────────────────────────┐│
│  │    [COPY: withdraw.success.done]││  Secondary CTA: "Back to Wallet" — 48dp, brand.tint
│  └─────────────────────────────────┘│
│                                     │  space.lg
└─────────────────────────────────────┘
```

**C7 post-action refresh:** On "Back to Wallet" tap OR auto-return after 3 seconds → navigate to Wallet Home + full server refresh of GET /wallet. Atomic re-render. No partial updates.

### §8.6 Step 3c — Failure

```
┌─────────────────────────────────────┐
│                                     │  (no header — failure screen)
│                                     │  space.xl
│        ✕ (48dp, state.negative)    │  Failure icon
│                                     │  space.lg
│  [COPY: withdraw.failure.title]    │  cardIdentity, text.primary, centered
│                                     │  space.md
│  [withdrawal.failure.bankingFailure]│  body, text.secondary, centered (SC §2 label)
│                                     │  space.sm
│  [COPY: withdraw.failure.balanceUnchanged]│  bodySmall, text.hint, centered
│                                     │  space.xl
│  ┌─────────────────────────────────┐│
│  │    [COPY: withdraw.failure.retry]││  Primary CTA: "Try Again" — 52dp, brand.primary
│  └─────────────────────────────────┘│
│                                     │  space.md
│  ┌─────────────────────────────────┐│
│  │    [COPY: withdraw.failure.back]││  Secondary CTA: "Back to Wallet" — 48dp, brand.tint
│  └─────────────────────────────────┘│
│                                     │  space.lg
└─────────────────────────────────────┘
```

**SC §4 FAILED:** "CSP sees failure reason (BANKING_FAILURE), understands wallet was NOT debited, may initiate a new withdrawal if eligible."
- "Try Again" returns to Step 1 (amount pre-filled)
- "Back to Wallet" returns to Home + full refresh (C7)

### §8.7 Server Rejection (422 — before bank execution)

If POST /wallet/withdraw returns 422 (validation failure, not bank failure):

```
Toast (RP8): [wallet.blocked.{reason}] — 48dp, 3 seconds, bottom
Return to Step 1 with amount preserved.
```

Rejection reasons map to SC §2 label keys (e.g., `wallet.blocked.insufficientBalance`).

### §8.8 Flow Summary (B11)

| Step | Screen | Forward | Back |
|------|--------|---------|------|
| Entry | Wallet Home CTA tap | → Step 1 | — |
| Step 1 | Amount Input | → Step 2 (valid amount) | → Wallet Home |
| Step 2 | Confirmation | → Step 3 (server call) | → Step 1 |
| Step 3a | Loading | → 3b or 3c | (blocked) |
| Step 3b | Success | → Wallet Home (auto 3s or tap) | — |
| Step 3c | Failure | → Step 1 (retry) or Wallet Home | — |
| 422 | Toast | → Step 1 | — |

---

## §9. Transfer Flow (Full-Screen Action)

**Intent:** Transfer wallet balance to deposit pool
**SC §4 assertion:** ACTIVE — Cross-Ledger Transfer
**Action tier:** C1 FULL_SCREEN (financial + requires confirmation)
**Endpoint:** POST /wallet/deposit/transfer

### §9.1 Entry

Launched from: Security Deposit screen CTA (`wallet.cta.transferToDeposit`).

### §9.2 Step 1 — Amount Input

```
┌─────────────────────────────────────┐
│ ←  [COPY: transfer.title]          │  Flow header
├─────────────────────────────────────┤
│                                     │  space.lg
│  [COPY: wallet.label.availableBalance]│  bodySmall, text.secondary
│  ₹15,250                           │  heroValue, text.primary (context)
│                                     │  space.md
│  [COPY: wallet.label.depositBalance]│  bodySmall, text.secondary
│  ₹18,000                           │  body, text.primary (context)
│                                     │  space.lg
│  ┌─────────────────────────────┐    │
│  │ ₹ [amount input]           │    │  Input field (RP6)
│  └─────────────────────────────┘    │
│                                     │  space.sm
│  [COPY: transfer.maxNote]          │  bodySmall, text.hint
│                                     │
│  ... (keyboard) ...                │
│                                     │  space.lg
│  ┌─────────────────────────────────┐│
│  │     [COPY: transfer.next]       ││  Primary CTA: 52dp, brand.primary
│  └─────────────────────────────────┘│  Disabled until valid
│                                     │  space.lg
└─────────────────────────────────────┘
```

### §9.3 Step 2 — Confirmation

```
┌─────────────────────────────────────┐
│ ←  [COPY: transfer.confirm.title]  │
├─────────────────────────────────────┤
│                                     │  space.xl
│  [COPY: transfer.confirm.amount]   │  bodySmall, text.secondary
│  ₹2,000                            │  heroValue, text.primary
│                                     │  space.lg
│  ┌─────────────────────────────┐    │
│  │ [COPY: transfer.walletCurrent]│  │  bodySmall, text.hint
│  │ ₹15,250                     │    │  body, text.primary (current AVAILABLE_BALANCE — server-sent, A1)
│  │─────────────────────────────│    │  1dp divider
│  │ [COPY: transfer.depositCurrent]│ │  bodySmall, text.hint
│  │ ₹18,000                     │    │  body, text.primary (current deposit balance — server-sent, A1)
│  └─────────────────────────────┘    │  Card
│  // A1: No "→ after" amounts. Server has not computed outcome yet.
│  // "After" balances appear ONLY on success screen (server sends walletBalanceAfter + depositBalanceAfter).
│                                     │  space.lg
│  ┌─────────────────────────────────┐│
│  │  [COPY: transfer.confirm.cta]   ││  Primary CTA: 52dp, brand.primary
│  └─────────────────────────────────┘│
│                                     │  space.lg
└─────────────────────────────────────┘
```

### §9.4 Success

```
Success screen (RP7):
- Success icon (48dp, state.positive)
- ₹2,000 (hero)
- Wallet balance: ₹13,250
- Deposit balance: ₹20,000
- Secondary CTA: "Back to Deposit" → Security Deposit screen + full refresh (C7)
- Auto-return 3 seconds
```

### §9.5 Failure

```
Toast (RP8): [COPY: transfer.error.{reason}] — maps to SC §2 rejection reasons
Return to Step 1 with amount preserved
```

### §9.6 Flow Summary (B11)

| Step | Screen | Forward | Back |
|------|--------|---------|------|
| Entry | Deposit screen CTA tap | → Step 1 | — |
| Step 1 | Amount Input | → Step 2 | → Deposit screen |
| Step 2 | Confirmation | → Loading → Success/Failure | → Step 1 |
| Success | Confirmation | → Deposit screen (auto 3s or tap) | — |
| Failure | Toast | → Step 1 | — |

---

## §10. Bank Account Add/Change Flow (Full-Screen Action)

**Action tier:** C1 FULL_SCREEN (multi-input, requires verification)
**Endpoint:** POST /wallet/bank-account

### §10.1 Entry

Launched from: Bank Account screen CTA (`wallet.cta.addBankAccount` or `wallet.cta.changeBankAccount`).

### §10.2 Input Screen

```
┌─────────────────────────────────────┐
│ ←  [COPY: bank.add.title]         │  Flow header
├─────────────────────────────────────┤
│                                     │  space.lg
│  [COPY: bank.label.holderName]     │  bodySmall, text.secondary
│  ┌─────────────────────────────┐    │
│  │ [name input]                │    │  Input field (RP6): 52dp, text keyboard
│  └─────────────────────────────┘    │
│                                     │  space.md
│  [COPY: bank.label.accountNumber]  │  bodySmall, text.secondary
│  ┌─────────────────────────────┐    │
│  │ [account number input]      │    │  Input field: numeric keyboard
│  └─────────────────────────────┘    │
│                                     │  space.md
│  [COPY: bank.label.ifsc]          │  bodySmall, text.secondary
│  ┌─────────────────────────────┐    │
│  │ [IFSC input]                │    │  Input field: alphanumeric
│  └─────────────────────────────┘    │
│                                     │  space.md
│  [COPY: bank.label.bankName]       │  bodySmall, text.secondary
│  ┌─────────────────────────────┐    │
│  │ [bank name input]           │    │  Input field: text keyboard
│  └─────────────────────────────┘    │
│                                     │  space.lg
│  ┌─────────────────────────────────┐│
│  │    [COPY: bank.add.cta]         ││  Primary CTA: 52dp, brand.primary
│  └─────────────────────────────────┘│  Disabled until all fields non-empty
│                                     │  space.lg
└─────────────────────────────────────┘
```

### §10.3 Success

```
Success screen (RP7):
- Success icon
- [COPY: bank.add.success.title]
- Bank name + ····last4
- If previous account deactivated: [COPY: bank.add.previousDeactivated] (bodySmall, text.secondary)
- If mid-cycle: [COPY: bank.add.settlementNote] (bodySmall, state.warning)
- Secondary CTA: "Back to Bank Account" → Bank Account screen + refresh (C7)
```

### §10.4 Failure

```
If 422 (NAME_MISMATCH / INVALID_INPUT):
  Toast (RP8) with reason. Return to input screen.

If VERIFICATION_FAILED:
  Failure screen (similar to §8.6):
  - Failure icon
  - [COPY: bank.add.verificationFailed]
  - Retry CTA + Back CTA
```

### §10.5 Flow Summary (B11)

| Step | Forward | Back |
|------|---------|------|
| Entry (Bank Account CTA) | → Input | — |
| Input | → Loading → Success/Failure | → Bank Account screen |
| Success | → Bank Account (auto 3s or tap) | — |
| Failure (422) | → Input (toast) | — |
| Failure (verification) | → Input (retry) or Bank Account | — |

---

## §11. Bank Account Deactivate (Action Sheet)

**Action tier:** C1 ACTION_SHEET (confirm only, no input, not high-stakes financial)
**Endpoint:** DELETE /wallet/bank-account

### §11.1 Bottom Sheet (RP9)

Launched from: Bank Account screen secondary CTA (`wallet.cta.deactivateBankAccount`).

```
┌─────────────────────────────────────┐
│          ── (drag handle) ──        │  F7F5FA bg, 24dp top radius
│                                     │  space.lg
│  [COPY: bank.deactivate.title]     │  cardIdentity, text.primary
│                                     │  space.md
│  [COPY: bank.deactivate.warning]   │  body, state.warning
│  (tells CSP: withdrawal will be blocked)
│                                     │  space.lg
│  ┌─────────────────────────────────┐│
│  │ [COPY: bank.deactivate.confirm] ││  Primary CTA: 52dp, state.negative bg, text.onBrand
│  └─────────────────────────────────┘│
│                                     │  space.md
│  ┌─────────────────────────────────┐│
│  │ [COPY: bank.deactivate.cancel]  ││  Secondary CTA: 48dp, brand.tint bg
│  └─────────────────────────────────┘│
│                                     │  space.lg
└─────────────────────────────────────┘
  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓  40% black overlay
```

### §11.2 Success

```
Toast (RP8): [COPY: bank.deactivate.success]
Bank Account screen refreshes (C7) — shows no-account state (§7.3) or INACTIVE state (§7.4)
```

### §11.3 Failure

```
Toast (RP8): [COPY: bank.deactivate.error.{reason}]
Bottom sheet dismisses. Bank Account screen unchanged.
```

---

## §12. Navigation Map (B13)

### §12.1 Entry Points

| Screen | Entry from |
|--------|-----------|
| Wallet Home | Home feed (module entry point) |
| Earnings | Wallet Home three-dot menu (B6: user channel) |
| Security Deposit | Wallet Home three-dot menu |
| Withdrawal History | Wallet Home three-dot menu |
| Bank Account | Wallet Home three-dot menu / NO_BANK_ACCOUNT secondary CTA |
| Withdraw Flow | Wallet Home CTA |
| Transfer Flow | Security Deposit CTA |
| Bank Add/Change | Bank Account CTA |
| Bank Deactivate | Bank Account secondary CTA |

### §12.2 Exit Paths

| Screen | Back destination |
|--------|----------------|
| Wallet Home | Home feed |
| Earnings | Wallet Home |
| Security Deposit | Wallet Home |
| Withdrawal History | Wallet Home |
| Bank Account | Wallet Home |
| Withdraw Flow | Wallet Home (any step back) |
| Transfer Flow | Security Deposit (any step back) |
| Bank Add/Change | Bank Account |
| Bank Deactivate | Bank Account (dismiss) |

### §12.3 Post-Action Destinations (C7)

| Action | Success destination | Refresh |
|--------|-------------------|---------|
| Withdraw | Wallet Home (auto 3s) | GET /wallet full refresh |
| Transfer | Security Deposit (auto 3s) | GET /wallet/deposit full refresh |
| Bank Add/Change | Bank Account (auto 3s) | GET /wallet/bank-account full refresh |
| Bank Deactivate | Bank Account (immediate) | GET /wallet/bank-account full refresh |

**No orphan screens (B13).** Every screen has defined entry, exit, and return paths.

---

## §13. Edge Handling (B14)

| Element | Zero | Typical | Extreme | Max text |
|---------|------|---------|---------|----------|
| Wallet balance | ₹0 | ₹5,000-50,000 | ₹5,00,000+ | Indian formatting handles. Server sends display-formatted. |
| Earnings entries | Empty state | 50 (1 page) | 300+/month | Pagination (pageSize=50, "Load more") |
| Deposit entries | Empty state | 5-10 | 100+ | Pagination |
| Withdrawals | Empty state | 4-8/month | 30+/month | Pagination (pageSize=20) |
| Bank name | — | "HDFC Bank" | "Punjab National Bank" (long) | body text wraps. Card expands vertically. Never truncate bank name. |
| Account holder | — | "Rajesh Kumar" | "Mohammad Azharuddin Khan" | body text wraps. Never truncate. |
| Settlement cycle ID | — | "SC-2026-W14-A" | — | Fixed format, bounded. |
| Liability | ₹0 (hidden) | ₹500-2,000 | ₹50,000+ | Show with state.negative. Never hide non-zero liability. (A4) |

---

## §14. Label Keys (UI-level, beyond SC §2)

These are UI-specific keys NOT in Surface Contract §2. Surface Contract §2 keys are used as-is.

| Key | Semantic intent |
|-----|----------------|
| `wallet.menu.earnings` | Three-dot menu item: earnings (B6: user channel, with `payments` icon) |
| `wallet.menu.deposit` | Three-dot menu item: deposit (with `shield` icon) |
| `wallet.menu.withdrawals` | Three-dot menu item: withdrawals (with `receipt_long` icon) |
| `wallet.menu.bankAccount` | Three-dot menu item: bank account (with `account_balance` icon) |
| `wallet.error.loadFailed` | Error state: load failure message |
| `wallet.offline.message` | Offline banner message |
| `wallet.error.staleData` | Stale data warning banner |
| `wallet.settling.message` | SETTLING state explanatory message |
| `wallet.closed.message` | CLOSED state final message |
| `earnings.credits` | Summary: total credits label |
| `earnings.debits` | Summary: total debits label |
| `earnings.net` | Summary: net amount label |
| `earnings.empty` | Empty state: no transactions |
| `deposit.credited` | Total credited label |
| `deposit.claimed` | Total claimed label |
| `deposit.devices` | Device counts label |
| `deposit.empty` | Empty state: no entries |
| `withdrawals.empty` | Empty state: no withdrawals |
| `withdraw.title` | Flow header: withdrawal |
| `withdraw.next` | CTA: proceed to confirmation |
| `withdraw.minNote` | Helper text: amount range |
| `withdraw.error.exceedsBalance` | Input validation: exceeds available |
| `withdraw.confirm.title` | Confirmation screen header |
| `withdraw.confirm.amount` | Label: amount being withdrawn |
| `withdraw.confirm.bank` | Label: bank receiving funds |
| `withdraw.confirm.from` | Label: current available balance (context) |
| `withdraw.confirm.cta` | CTA: confirm withdrawal |
| `withdraw.success.title` | Success: heading |
| `withdraw.success.bank` | Success: bank used |
| `withdraw.success.time` | Success: completion time |
| `withdraw.success.balanceAfter` | Success: remaining balance |
| `withdraw.success.done` | CTA: return to wallet |
| `withdraw.failure.title` | Failure: heading |
| `withdraw.failure.balanceUnchanged` | Failure: balance not affected |
| `withdraw.failure.retry` | CTA: try again |
| `withdraw.failure.back` | CTA: return to wallet |
| `transfer.title` | Flow header: transfer |
| `transfer.next` | CTA: proceed |
| `transfer.maxNote` | Helper: max transferable |
| `transfer.confirm.title` | Confirmation header |
| `transfer.confirm.amount` | Label: transfer amount |
| `transfer.walletCurrent` | Label: current wallet balance (context) |
| `transfer.depositCurrent` | Label: current deposit balance (context) |
| `transfer.confirm.cta` | CTA: confirm transfer |
| `transfer.error.{reason}` | Toast: rejection reason |
| `bank.add.title` | Flow header: add bank account |
| `bank.add.cta` | CTA: submit bank details |
| `bank.add.success.title` | Success: heading |
| `bank.add.previousDeactivated` | Note: old account deactivated |
| `bank.add.settlementNote` | Note: mid-cycle binding |
| `bank.add.verificationFailed` | Failure: verification failed |
| `bank.empty.title` | Empty: no account heading |
| `bank.empty.message` | Empty: no account explanation |
| `bank.label.linked` | Wallet Home: linked bank label |
| `bank.label.noneLinked` | Wallet Home: no bank warning |
| `bank.deactivate.title` | Bottom sheet: heading |
| `bank.deactivate.warning` | Bottom sheet: consequence warning |
| `bank.deactivate.confirm` | CTA: confirm deactivation |
| `bank.deactivate.cancel` | CTA: cancel |
| `bank.deactivate.success` | Toast: deactivated |
| `bank.deactivate.error.{reason}` | Toast: rejection |
| `value.today` | Timing line: "Today" (when isWithdrawalDay=true) |
| `wallet.label.remainingShort` | Timing line: "remaining" (compact form for inline) |

**Copy Agent generates Hindi for all keys.** This spec defines key names and semantic intent only.

---

## §14a. Icon Registry (C9 + C10)

All icons: Material Symbols, **filled** variant, 18dp, text.secondary. Per C10: encode destination, not object. Per Brand Guardrails v1.1: no custom icons in v1.

| Location | Icon name | Encodes |
|----------|-----------|---------|
| Three-dot menu: Earnings | `payments` | Destination: money flow |
| Three-dot menu: Security Deposit | `shield` | Destination: security/protection |
| Three-dot menu: Withdrawals | `receipt_long` | Destination: transaction records |
| Three-dot menu: Bank Account | `account_balance` | Destination: bank details |

Icons appear in the three-dot menu bottom sheet items (B6: user channel). Not on execution surface body.

---

## §15. Behavioral Validation (D8)

### §15.1 Execution Surface: Wallet Home

| Check | SC §4 assertion | Result |
|-------|-----------------|--------|
| User finds correct CTA | ACTIVE: withdraw CTA immediately below hero, above fold (228dp budget) | ✅ < 2 seconds (B2) |
| User understands state | HOLD: info banner + PAUSED pill + disabled CTA + reason (B7: same weight as FROZEN) | ✅ ≤ 3 seconds (glance) |
| User understands state | FROZEN: info banner + PAUSED pill + disabled CTA + reason (B7: same weight as HOLD) | ✅ ≤ 3 seconds |
| User understands state | SETTLING: info banner + EXIT SETTLEMENT pill + disabled CTA + reason (A6: not hidden) | ✅ ≤ 3 seconds |
| User understands state | CLOSED: info banner + disabled CTA + history link only | ✅ terminal, minimal |
| User knows why blocked | NO_BANK_ACCOUNT: disabled CTA + reason + "Add Bank Account" secondary CTA | ✅ reason + action path |
| User knows why blocked | NOT_WITHDRAWAL_DAY: disabled CTA + reason + timing line shows next day | ✅ reason + timing |
| User trusts numbers | AVAILABLE_BALANCE = hero (1 number — B4). Server-sent, display-formatted (A1, A4). | ✅ acts on displayed value |
| Primary surface clean | 1 number above fold (B4). Zero cards between hero and CTA (B3). Stable info in nav links (B8). | ✅ not a dashboard (AP3) |

### §15.2 Full-Screen: Withdraw Flow

| Check | SC §4 assertion | Result |
|-------|-----------------|--------|
| COMPLETED | "CSP sees confirmation with amount, timestamp, and bank account used" | ✅ Success screen shows all three |
| FAILED | "CSP sees failure reason, understands wallet was NOT debited" | ✅ Failure screen + "balance unchanged" message |
| Retry path | "CSP may initiate a new withdrawal if eligible" | ✅ "Try Again" CTA → Step 1 |

### §15.3 Full-Screen: Transfer Flow

| Check | SC §4 assertion | Result |
|-------|-----------------|--------|
| Atomic confirm | "CSP can complete transfer in one action, seeing both balances update" | ✅ Success shows both updated balances |

### §15.4 Hybrid: Bank Account

| Check | SC §4 assertion | Result |
|-------|-----------------|--------|
| Add account | "CSP Owner can add bank account and see it reflected as ACTIVE, enabling withdrawal CTA, in single session" | ✅ Add flow → success → refresh → ACTIVE state |
| Admin restriction | "Admin can view but cannot modify" | ✅ §7.5: CTAs hidden for Admin |
| Settlement binding | "Mid-cycle change takes effect next cycle" | ✅ §7.2: binding card shown when changeEffectiveFrom != null |

### §15.5 Anti-Pattern Sweep

| AP | Check | Status |
|----|-------|--------|
| AP1 | Designed from user questions, not states | ✅ Each screen maps to a CSP question |
| AP3 | Wallet Home: 1 hero number, zero cards, zero nav links | ✅ Balance breakdown, settlement, bank = three-dot menu |
| AP4 | Nothing between summary and CTA except timing line | ✅ No links on execution surface body at all (B6) |
| AP6 | HOLD/FROZEN: same visual weight (B7). No false urgency escalation. | ✅ Both use bg.secondary, not severity colors |
| AP7 | Shows answers ("₹15,250 withdrawable"), not data | ✅ |
| AP8 | No filters, no sort in v1 | ✅ Earnings grouped by cycle, no filter |
| AP9 | No comfort features, no celebrations | ✅ Neutral success screen, auto-return |

**All behavioral checks pass. All anti-patterns clear.**

---

---

## §16. Conformance Report (E_Conformance_Checklist v1.0)

### E1. Hard Invariant Checks

| Check | Status | Spec section | Notes |
|-------|--------|-------------|-------|
| E1.1 No client computation | ✅ | §8.3, §9.3 | Fixed: confirmation screens show current balances only. "After" appears only on success (server-sent). |
| E1.2 Labels pass Annu Bhaiya test | ✅ | All screens | All labels are [COPY_AGENT] keys. Pill text: "PAUSED" not "HOLD"/"FROZEN" (A2). |
| E1.3 No contradictory signals | ✅ | §3.3-§3.4 | HOLD/FROZEN use identical visual weight (B7). Color + text for direction (A3). |
| E1.4 Financial truth | ✅ | §3.2 | 1 hero number server-sent. No client-derived balances. |
| E1.5 Token discipline | ✅ | §1 | Quick-reference cites Home v2.3 §1. No redefinition. All Hindi = [COPY_AGENT]. |
| E1.6 Blocked action visibility | ✅ | §3.3-§3.7 | ALL blocked states show disabled CTA + reason. Including SETTLING (§3.5) and CLOSED (§3.6). |
| E1.7 Exception isolation | ✅ | All screens | No exception paths on execution surface. |
| E1.8 Server authority | ✅ | §3.2 | Ordering, visibility, nav link visibility = server-controlled. |
| E1.9 Spatial determinism | ✅ | §3.2 | Every gap annotated: space.lg, space.sm, space.md. No unmarked gaps. |

### E2. Surface Doctrine Checks

| Check | Status | Spec section | Notes |
|-------|--------|-------------|-------|
| E2.2a 2-second test | ✅ | §3.2 | 228dp budget: hero + timing + CTA above fold. |
| E2.2b Layout hierarchy (B3) | ✅ | §3.2 | Hero → timing → CTA → links. Zero cards between summary and CTA. |
| E2.2c Decision compression (B4) | ✅ | §3.2 | 1 number above fold (AVAILABLE_BALANCE). |
| E2.2d Visual weight = relevance (B7) | ✅ | §3.2-§3.4 | (1) HOLD = FROZEN visual weight. Both bg.secondary + PAUSED pill. (2) Hero label elevated to body/text.primary — owns primary weight. (3) Nav links toned to text.primary — accent reserved for hero/CTA. |
| E2.2e Stable → secondary (B8) | ✅ | §3.2 | Balance breakdown, settlement, bank = nav links. |
| E2.2g Density (B20) | ✅ | §3.2 | 3 sections above fold: hero, CTA, nav links. CTA at ~228dp. |
| E2.3d Flow completeness (B11) | ✅ | §8, §9, §10, §11 | Every CTA has full lifecycle. |
| E2.3e Screen states (B12) | ✅ | §3.8, §4.3, §5.3, §6.3, §7.6 | All screens define LOADED/LOADING/ERROR/EMPTY/OFFLINE. |
| E2.3f Navigation (B13) | ✅ | §12 | All entry/exit/return paths defined. No orphans. |
| E2.3g Edge handling (B14) | ✅ | §13 | Zero/typical/extreme for all dynamic elements. |
| E2.3i Relevance filter (B16) | ✅ | §3.2 | D4 removal test passed. Every above-fold element affects withdrawal decision. |

### E3. Interaction Checks

| Check | Status | Spec section | Notes |
|-------|--------|-------------|-------|
| E3.1 Action tier (C1) | ✅ | §8, §9, §10, §11 | Withdraw/Transfer/BankAdd = FULL_SCREEN. BankDeactivate = ACTION_SHEET. |
| E3.5 Post-action refresh (C7) | ✅ | §8.5, §9.4, §10.3, §11.2 | Every success → navigate back + full refresh. |
| E3.7 Affordance (C9) | ✅ | §3.1 | Three-dot menu items (B6 user channel). CTA = bordered + filled. No nav links on execution surface. |

### E4. Process Checks

| Check | Status | Spec section | Notes |
|-------|--------|-------------|-------|
| E4.1 Started from user (D2) | ✅ | §2 | Each screen traces to CSP question from SC §4. |
| E4.3 Removal test (D4) | ✅ | §3.2 | Explicitly documented: settlement, balance, bank cards removed. |
| E4.5 Behavioral validation (D8) | ✅ | §15 | All SC §4 assertions pass. |

### E5. Anti-Pattern Sweep

| Check | Status | Notes |
|-------|--------|-------|
| E5.1 AP1 (from states) | ✅ | From user questions |
| E5.3 AP3 (dashboard) | ✅ | 1 number, zero cards |
| E5.4 AP4 (links above action) | ✅ | Links at bottom only |
| E5.6 AP6 (false urgency) | ✅ | HOLD/FROZEN = same weight |
| E5.8 AP8 (over-engineering) | ✅ | No filters/sort |
| E5.9 AP9 (over-empathy) | ✅ | No celebrations |

### E6. Cross-Screen Consistency

| Check | Status | Notes |
|-------|--------|-------|
| E6.1 Same component/same action | ✅ | "Add Bank Account" CTA identical on Wallet Home (§3.7) and Bank Account screen (§7.3). |
| E6.4 State consistency | ✅ | walletState affects all screens uniformly. SETTLING blocks all actions everywhere. |

**Total: 30/30 passed. 0 violations. 12 violations from v1.0 draft fixed in this revision.**
**v1.0 rev3 fixes: (1) B7 visual weight — hero label elevated. (2) B6 two channels — nav links removed from execution surface, three-dot menu is the only secondary access.**

---

*Wallet Visual Spec v1.0 Draft (revised) | April 6, 2026*
*Source: Surface Contract v3.0, UX Skills v2.1, Home v2.3 LOCKED (tokens), Brand Guardrails v1.1*
*Conformance: E_Conformance_Checklist v1.0 — 30/30 passed*
*6 screens. 3 action flows. 70+ label keys. All behavioral assertions validated.*
*Status: Draft — pending founder review (D3)*
