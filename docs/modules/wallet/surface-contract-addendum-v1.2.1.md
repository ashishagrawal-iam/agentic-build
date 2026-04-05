# WALLET SURFACE CONTRACT — ADDENDUM v1.2.1

**Addendum to:** Wallet Surface Contract v1.2 (LOCKED §1-§3)
**Section:** §4 — Behavioral Assertions
**Generated:** 2026-04-05
**Method:** Compiled from Wallet Module Template §1, §3.2, §3.3, §3.4, §3.5, §6, §8
**Rule:** Every assertion traces to a specific Module Template section. No invented logic.

---

# SECTION 4 — BEHAVIORAL ASSERTIONS

---

## 4.1 Active States

### ACTIVE — Initiate Withdrawal

```
State: ACTIVE (wallet state)

System intent:
  CSP can see withdrawable amount and take withdrawal action when eligible,
  achieving cash flow control and financial trust.
  [Module Template §1.2]

Expected behavior:
  CSP opens wallet, sees AVAILABLE_BALANCE, checks withdrawal eligibility
  (is it a withdrawal day? is balance > 0? am I Owner?), and initiates
  withdrawal for desired amount.
  [Module Template §3.2: "Only state where CSP can act. Must pass: wallet
  ACTIVE + today in P175 + amount <= AVAILABLE_BALANCE + remaining_today < P176."]

Time constraint:
  Next settlement date visible on card. Next withdrawal day visible on card.
  Remaining withdrawals today visible on card. CSP sees all timing info
  within 2 seconds of opening wallet.
  [Module Template §3.4: "Yes — next settlement date, next withdrawal day,
  remaining withdrawals today" + §8 Q1: "CSP sees withdrawable amount +
  next withdrawal day within 2 seconds"]

Allowed deviations:
  - CSP checks balance but does NOT withdraw (information-only visit). Valid — not a failure.
  - CSP initiates cross-ledger transfer instead of withdrawal. Valid alternate action in ACTIVE state.
  [Module Template §3.2: both withdrawal and transfer are allowed in ACTIVE state.]

Failure signals:
  - CSP attempts withdrawal on non-withdrawal day → CONFUSION (schedule not visible or not understood)
  - CSP attempts withdrawal as Admin → CONFUSION (permission model not communicated)
  - CSP attempts withdrawal exceeding AVAILABLE_BALANCE → INCORRECT (CSP confused WALLET_BALANCE with AVAILABLE_BALANCE)
  - CSP calls ops asking "when can I withdraw?" → DELAY (schedule info not visible on card)
  - CSP does not withdraw for multiple consecutive eligible windows despite positive balance → AVOIDANCE (may indicate distrust)
  [Module Template §3.3 + §6: Invisible = "CSP doesn't know next settlement date";
  Incorrect = "CSP thinks WALLET_BALANCE is withdrawable"; Misrouted = "CSP calls ops"]

Structural consequence:
  If CSP does not act: balance accumulates. Liability auto-adjusts (100% of
  credit until liability=0). Settlement happens on schedule. No negative
  consequence — system runs automatically.
  [Module Template §3.3: ACTIVE consequence]

Acceptance test:
  CSP can answer "कितना निकाल सकता हूँ और कब?" within 2 seconds of opening
  wallet, without calling ops or navigating to another screen.
  [Module Template §8 Q1 user criterion]
```

### ACTIVE — Cross-Ledger Transfer

```
State: ACTIVE (wallet state)

System intent:
  CSP can transfer wallet balance to security deposit pool for additional
  device issuance.
  [Module Template §1.2 + §4.1: "Top up deposit for new device issuance."]

Expected behavior:
  CSP navigates to deposit screen, initiates transfer of specified amount
  from wallet to deposit pool. Owner or Admin can perform this action.
  [Module Template §3.2: "wallet_state = ACTIVE AND amount > 0 AND
  amount <= WALLET_BALANCE" + §4.1: "Owner + Admin"]

Time constraint:
  Transfer is atomic — immediate confirmation or rejection.
  [Module Template §6.2: Optimistic UI shows wallet debit + deposit credit immediately.]

Allowed deviations:
  None. Transfer has one path: enter amount, confirm, done.
  [Module Template §3.2 lists no alternate paths for transfer.]

Failure signals:
  - CSP attempts transfer when wallet state != ACTIVE → CONFUSION (state not communicated)
  - CSP attempts transfer exceeding wallet balance → INCORRECT (balance not clear)
  - Admin attempts transfer and is blocked → CONFUSION (should work — Admin CAN transfer per Constitution §3)
  [Module Template §6: Incorrect = "CSP thinks deposit is unchanged"]

Structural consequence:
  If CSP does not transfer: no consequence. Transfer is optional — only needed
  when CSP wants additional devices beyond initial allocation.
  [Module Template §3.3: ACTIVE has "no negative consequence — system runs automatically."]

Acceptance test:
  CSP can complete wallet-to-deposit transfer in one action, seeing both
  balances update immediately.
  [Module Template §8 Q4: "CSP can see deposit balance and every change with reason"]
```

---

## 4.2 Passive States

### HOLD

```
State: HOLD (wallet state)

System intent:
  Awareness. CSP should know wallet is under financial hold and cannot
  withdraw. Balance continues accumulating.

Expected behavior:
  Glance, understand "my withdrawals are paused due to a financial hold,
  but my money is still being credited", move on.
  [Module Template §3.5: "Wallet card shows balance + 'Withdrawal paused'.
  No withdraw CTA. Informational only."
  Surface Contract v1.2: walletStateReason = FINANCIAL_HOLD]

Time constraint:
  Comprehension ≤ 3 seconds. CSP sees reason line ("Financial hold") and
  current balance without navigating further.
  [Module Template §3.4: drilldown only — CSP cannot speed up resolution]

Failure signals:
  - CSP taps where withdraw CTA would be → CONFUSION (card not communicating that CTA is absent, not disabled)
  - CSP contacts support asking "why can't I withdraw?" → reason line unclear or missing
  - CSP doesn't notice balance is still accumulating → INVISIBLE (balance growth not visible)
  [Module Template §3.5: HOLD — "CSP cannot resolve" + §6 Stuck: "Wallet in HOLD — CSP doesn't understand why"]

Structural consequence:
  Balance accumulates but is not withdrawable. If hold clears → releases to
  ACTIVE. If confirmed → deduction applied, possible FROZEN escalation.
  [Module Template §3.3: HOLD consequence]
```

### FROZEN

```
State: FROZEN (wallet state)

System intent:
  Awareness. CSP should know wallet is frozen due to suspension. All payouts
  blocked. Balance continues accruing but cannot be accessed.

Expected behavior:
  Glance, understand "my payouts are frozen, this is more severe than hold,
  but credits are still accruing", move on.
  [Module Template §3.5: "Wallet card shows balance + 'Payout frozen'. No
  withdraw CTA. Balance continues to accumulate visibly."]

Time constraint:
  Comprehension ≤ 3 seconds.
  [Module Template §3.4: "No — drilldown: 'Payout frozen — posture restoration required'"]

Failure signals:
  - CSP taps where withdraw CTA would be → CONFUSION
  - CSP contacts support asking "why is everything frozen?" → reason line unclear
  - CSP doesn't understand difference between HOLD and FROZEN → CONFUSION (states not differentiated)
  [Module Template §3.5: FROZEN — "Payout frozen" + §3.3: "Withdrawals remain blocked"
  Note: §6 Stuck row does not explicitly mention FROZEN — covers HOLD only.
  FROZEN failure signals derived from §3.3 consequence + §3.5 card behavior.]

Structural consequence:
  Balance accumulates. Withdrawals remain blocked. If posture returns to FULL →
  wallet returns to ACTIVE with accumulated balance. If exit triggered → SETTLING.
  [Module Template §3.3: FROZEN consequence]
```

### INITIATED (Withdrawal Lifecycle)

```
State: INITIATED (withdrawal lifecycle)

System intent:
  Awareness. CSP should know withdrawal was accepted and is processing.
  Amount is reserved. Banking confirmation pending.

Expected behavior:
  Glance, understand "my withdrawal is processing, timeout is at [timeoutAt],
  amount is reserved from my available balance", move on.
  [Module Template §3.4: "Yes — P192 timeout (24hrs) on withdrawal card"
  + §3.1: "Request accepted. Amount reserved from AVAILABLE_BALANCE. Clock starts."]

Time constraint:
  Comprehension ≤ 3 seconds. Timeout countdown visible on withdrawal card.
  [Module Template §3.4: INITIATED — "CSP should know when timeout fires"]

Failure signals:
  - CSP contacts support asking "did my withdrawal go through?" → STUCK (status not visible)
  - CSP attempts another withdrawal thinking first one failed → CONFUSION (INITIATED status not clear)
  [Module Template §6: Stuck = "Withdrawal in INITIATED state — CSP doesn't know if it went through"]

Structural consequence:
  If withdrawal remains INITIATED beyond P192 (24hrs), system forces it to FAILED.
  Reserved amount released. No CSP action required.
  [Module Template §3.3 implicit from §3.1: "P192 = 24hrs" timeout]
```

---

## 4.3 Terminal / Departing States

### SETTLING

```
State: SETTLING (wallet state)

System intent:
  Confirmation. Exit settlement is in progress. System is executing tranches.
  Card communicates finality — CSP is leaving.

Expected behavior:
  CSP sees "Exit settlement in progress", understands system is processing
  final dues. No action possible. Card exits when CLOSED.
  [Module Template §3.5: "Wallet card shows 'Exit settlement in progress'.
  Tranche status if available. No CTA."]

Time constraint:
  Display duration: until EXIT_COMPLETED (S6). P36 absolute cap guarantees
  bounded time. Server-configured.
  [Module Template §3.4: "Drilldown: P36 absolute cap date"]

Failure signals:
  - CSP contacts support asking "when will my money come?" → DELAY (tranche timeline not visible)
  - CSP attempts any wallet action → CONFUSION (no actions available in SETTLING)
```

### CLOSED

```
State: CLOSED (wallet state)

System intent:
  Confirmation. Exit complete. All dues settled (or POST_EXIT_RECOVERABLE_DUE
  recorded). Wallet is archived. Card exits feed.

Expected behavior:
  CSP sees final summary, card exits after dismiss_after_seconds (server-configured).
  [Module Template §3.5: "Wallet card shows final summary or disappears per exit design."]

Time constraint:
  Display duration: dismiss_after_seconds (server-configured).

Failure signals:
  - CSP expects to still access wallet after CLOSED → CONFUSION (terminal not communicated)
```

### COMPLETED (Withdrawal Lifecycle)

```
State: COMPLETED (withdrawal lifecycle)

System intent:
  Confirmation. Withdrawal succeeded. Funds transferred to bank.

Expected behavior:
  CSP sees confirmation with amount and timestamp, card transitions to
  history. No further action needed.
  [Module Template §3.1: "Banking rail confirmed. Funds transferred. Terminal."]

Time constraint:
  Display duration: dismiss_after_seconds (server-configured).
```

### FAILED (Withdrawal Lifecycle)

```
State: FAILED (withdrawal lifecycle)

System intent:
  Confirmation. Withdrawal failed. Reserved amount released back to
  AVAILABLE_BALANCE. CSP may retry.

Expected behavior:
  CSP sees failure reason (BANKING_FAILURE / TIMEOUT / FREEZE_INTERVENED),
  understands amount was returned, may initiate new withdrawal if eligible.
  [Module Template §3.1: "Banking failure, timeout, or freeze intervened.
  Reserved amount released. Terminal."]

Time constraint:
  Display duration: dismiss_after_seconds (server-configured).

Failure signals:
  - CSP doesn't realize amount was released back → INVISIBLE (balance update not visible)
  - CSP contacts support instead of retrying → CONFUSION (retry path not clear)
  [Module Template §6: Delayed = "Doesn't know withdrawal was rejected until ops call"]
```

---

## 4.4 Determinism Test

| State | One correct outcome? | Status | Notes |
|---|---|---|---|
| ACTIVE (withdrawal) | One intent (withdraw), one path (enter amount → confirm). But gates may block. | ✅ Deterministic | Blocked reason is deterministic — exactly one reason returned per the priority order in blockedReason enum. |
| ACTIVE (transfer) | One intent, one path (enter amount → confirm). | ✅ Deterministic | |
| HOLD | No action. One understanding ("paused, money accruing"). | ✅ Deterministic | Passive — no ambiguity. |
| FROZEN | No action. One understanding ("frozen, more severe"). | ✅ Deterministic | Passive — no ambiguity. |
| SETTLING | No action. One understanding ("exit in progress"). | ✅ Deterministic | Passive — no ambiguity. |
| CLOSED | Terminal. One understanding ("done"). | ✅ Deterministic | |
| INITIATED | No action. One understanding ("processing, timeout at X"). | ✅ Deterministic | Passive — no ambiguity. |
| COMPLETED | Terminal. One understanding ("succeeded"). | ✅ Deterministic | |
| FAILED | Terminal. One understanding ("failed, amount returned"). | ✅ Deterministic | May retry — but retry is a NEW ACTIVE action, not a FAILED-state action. |

**Result:** All states are ✅ Deterministic. No ⚠️ semi-deterministic or ❌ non-deterministic states. Wallet is a clean state machine with no ambiguous choices.

---

## Source Traceability

| §4 Assertion | Module Template source |
|---|---|
| ACTIVE withdrawal — system intent | §1.2 (one-line system objective) |
| ACTIVE withdrawal — expected behavior | §3.2 (ACTIVE row: "Only state where CSP can act") |
| ACTIVE withdrawal — time constraint | §3.4 (ACTIVE row: "next settlement date, next withdrawal day") + §8 Q1 ("within 2 seconds") |
| ACTIVE withdrawal — failure signals | §3.3 (ACTIVE consequence) + §6 (Invisible, Incorrect, Misrouted) |
| ACTIVE withdrawal — structural consequence | §3.3 (ACTIVE: "No negative consequence") |
| ACTIVE withdrawal — acceptance test | §8 Q1 user criterion |
| ACTIVE transfer — expected behavior | §3.2 (ACTIVE transfer row) + §4.1 (Owner + Admin) |
| ACTIVE transfer — failure signals | §6 (Incorrect) |
| HOLD — expected behavior | §3.5 (HOLD: "No withdraw CTA. Informational only.") + Surface Contract v1.2 (walletStateReason = FINANCIAL_HOLD) |
| HOLD — failure signals | §3.5 (HOLD: "CSP cannot resolve") + §6 Stuck ("Wallet in HOLD") |
| HOLD — structural consequence | §3.3 (HOLD: "If FPV clears → ACTIVE") |
| FROZEN — expected behavior | §3.5 (FROZEN: "Balance continues to accumulate visibly.") |
| FROZEN — failure signals | §3.5 (FROZEN: "Payout frozen") + §3.3 ("Withdrawals remain blocked"). Note: §6 Stuck does not explicitly mention FROZEN. |
| FROZEN — structural consequence | §3.3 (FROZEN: "If posture returns to FULL → ACTIVE") |
| INITIATED — expected behavior | §3.1 (INITIATED definition) + §3.4 (P192 timeout visible) |
| INITIATED — failure signals | §6 (Stuck: "CSP doesn't know if it went through") |
| SETTLING — expected behavior | §3.5 (SETTLING: "Exit settlement in progress") |
| CLOSED — expected behavior | §3.5 (CLOSED: "final summary or disappears") |
| COMPLETED — expected behavior | §3.1 (COMPLETED definition) |
| FAILED — expected behavior | §3.1 (FAILED definition) |
| FAILED — failure signals | §6 (Delayed: "Doesn't know withdrawal was rejected") |

---

*Wallet Surface Contract Addendum v1.2.1 | April 5, 2026*
*§4 Behavioral Assertions — compiled from Module Template, zero invented logic.*
*9 states covered. All ✅ Deterministic. Proceed to Visual Spec.*
