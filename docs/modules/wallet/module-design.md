# MODULE DESIGN: Wallet (All 6 Screens)

**Template:** Module Design Template v1.3 (LOCKED)
**Generated:** 2026-04-05
**Primary OS:** Payment & Settlement OS v1.8
**Secondary OSes:** Compensation OS v1.9, Enforcement & FPV OS v1.6, Asset Custody OS v1.5
**Tertiary OS:** Exit OS v1.7

---

## §0. Start Here (Non-Negotiable)

### A. User reality

> **"CSP doesn't know how much money they can actually take out, when the next settlement happens, what got added, what got deducted, whether their withdrawal went through, or if something is silently eating their deposit."**

CSP's daily money questions:
1. कितना निकाल सकता हूँ और कब? (How much can I withdraw and when?)
2. क्या-क्या जमा हुआ, क्या-क्या कटा? (What came in, what went out?)
3. मेरा पैसा पक्का है या अभी बदल सकता है? (Is my money final or still changing?)
4. सिक्योरिटी कितनी बची और क्यों बदली? (How much security left and why did it change?)
5. निकासी हुई या नहीं? (Did my withdrawal go through?)

### B. System truth

> **The Payment & Settlement OS maintains three balances (WALLET_BALANCE, RESERVED_FOR_SETTLEMENT, AVAILABLE_BALANCE), a deposit ledger, a liability ledger, wallet state (ACTIVE/HOLD/FROZEN/SETTLING/CLOSED), withdrawal lifecycle (INITIATED/COMPLETED/FAILED), and settlement schedule — all of which are invisible to the CSP today.**

Connection test: System truth directly answers every CSP question:
- Q1 → AVAILABLE_BALANCE + P175 withdrawal days + wallet state gate
- Q2 → Wallet ledger entries (credits/debits) + deposit ledger entries
- Q3 → SETTLEMENT_LOCKED badge + Compensation posture state + wallet state
- Q4 → Deposit ledger (INITIAL_DEPOSIT, DEVICE_ISSUED, DEVICE_RETURN_CREDIT, DAMAGE_CLAIM, LOSS_RECOVERY, SECURITY_PAID, SECURITY_FROM_WALLET)
- Q5 → Withdrawal lifecycle (INITIATED → COMPLETED / FAILED)

### C. Breakage test

| Perspective | What breaks |
|-------------|-------------|
| **CSP** | Cannot plan expenses. Doesn't know when settlement happens. Doesn't know if carry fee is eating balance. Cannot verify whether withdrawal reached bank. Doesn't understand deposit deductions. |
| **System** | Withdrawal requests fail silently. Liability accumulates invisibly. Deposit claims have no CSP awareness. Settlement cadence has no visibility surface. Wallet freeze has no explanation channel. |
| **Behavior** | CSP calls ops repeatedly asking "where's my money?" CSP mistrusts system because deductions appear without explanation. CSP hoards devices thinking no cost (carry fee invisible). CSP withdraws at wrong time, gets rejected, concludes system is broken. |

### D. Scale test

> **1 per CSP.** One wallet per CSP. One deposit pool per CSP. Multiple concurrent withdrawal requests possible (but rare — P176 caps per-day). Transaction history grows linearly with recharges + device events.

Volume characteristics:
- Wallet ledger: ~100-300 entries/month (recharge credits + bonus + carry fee debits)
- Deposit ledger: ~1-20 entries/month (device issuance/return events)
- Withdrawal history: ~4-8/month (twice-weekly settlement days)
- No batch/collapse needed — single instance per CSP

---

## §1. Objective (LOCKED)

### 1.1 User need (in CSP's words)

> "मुझे अपना पूरा पैसे का हिसाब एक जगह दिखाओ — कितना आया, कितना कटा, कितना निकाल सकता हूँ, कब निकाल सकता हूँ, और निकासी हुई कि नहीं। सिक्योरिटी का भी अलग हिसाब चाहिए।"

### 1.2 One-line system objective

```
CSP can see wallet balance, deposit pool, settlement schedule, and transaction history,
and take withdrawal action when eligible,
to achieve cash flow control and financial trust,
eliminating invisible deductions, unclear settlement timing, and untracked withdrawals.
```

### 1.3 Expanded objective

- **Truth visible:** Three-balance model (total / reserved / available), wallet state, deposit pool balance, transaction ledger (credits + debits with line-item detail), settlement schedule + next date, withdrawal lifecycle status
- **Actions possible:** Initiate withdrawal (when wallet state = ACTIVE + withdrawal day + AVAILABLE_BALANCE > 0)
- **Failure prevented:** Invisible carry fee accumulation, unexplained deposit deductions, untracked withdrawal status, unclear settlement timing, surprise wallet freeze
- **Breaks without module:** CSP has zero financial visibility. Every money question requires ops call. Trust collapses.

---

## §2. System Truth (Source of Module)

### 2.1 Which OS owns this module?

| Role | OS | Version |
|---|---|---|
| **Primary** | Payment & Settlement OS | v1.8 LOCKED |
| Secondary | Compensation OS | v1.9 LOCKED |
| Secondary | Enforcement & FPV OS | v1.6 LOCKED |
| Secondary | Asset Custody OS | v1.5 LOCKED |
| Tertiary | Exit OS | v1.7 LOCKED |

### 2.2 What truth does this OS produce?

| Truth type | What | Source OS |
|---|---|---|
| **Balances** | WALLET_BALANCE, RESERVED_FOR_SETTLEMENT, AVAILABLE_BALANCE | Payment OS §4.4 |
| **Wallet state** | ACTIVE / HOLD / FROZEN / SETTLING / CLOSED | Payment OS §4.1 |
| **Deposit pool balance** | current_ledger_balance (deposit ledger) | Payment OS §7.2 |
| **Liability balance** | Total outstanding liability (carry fee overflow, damage/loss excess) | Payment OS §5.2 |
| **Settlement schedule** | Next settlement date, last settlement amount, cadence (twice-weekly) | Payment OS §5.1 |
| **Withdrawal lifecycle** | INITIATED / COMPLETED / FAILED per withdrawal_id | Payment OS §4.5 |
| **Withdrawal window** | Is today a withdrawal day? Remaining withdrawals today? Next withdrawal day? | Payment OS §4 (P175, P176) |
| **Wallet ledger entries** | Credits: BASE_PAYOUT, BONUS_CREDIT. Debits: CARRY_FEE, NETBOX_SECURITY_DEDUCTION, FPV_DEDUCTION, LIABILITY_AUTO_ADJUST. Releases: FPV_RELEASED. | Payment OS §4.6, Appendix B |
| **Deposit ledger entries** | INITIAL_DEPOSIT, DEVICE_ISSUED, DEVICE_RETURN_CREDIT, DAMAGE_CLAIM, LOSS_RECOVERY, SECURITY_PAID, SECURITY_FROM_WALLET, SETTLEMENT_RELEASE | Payment OS §7.2 |
| **Compensation posture** | COMP_STATE_FULL / BONUS_SUSPENDED / FINANCIAL_HOLD / PAYOUT_FROZEN / SETTLED | Compensation OS §3 |
| **Enforcement posture** | ENF_STATE_CLEAR / RESTRICTED / FPV_FLAGGED / SUSPENDED | Enforcement OS §3 |
| **Settlement lock badge** | SETTLEMENT_LOCKED status + posture_verification_status (VERIFIED / UNVERIFIED) | Payment OS §4.4, Compensation OS §3 |
| **Exit settlement triggers** | EXIT_TRIGGER_TRANCHE_1 (S5 entry → wallet SETTLING), EXIT_TRIGGER_TRANCHE_2 (custody confirmed → deposit reconciliation), P36 forced S6 → wallet CLOSED | Exit OS §6.3 |
| **Exit state** | S0–S6 progression (CSP exit lifecycle). S5 = OFFBOARDING triggers settlement. S6 = EXIT_COMPLETE closes wallet. | Exit OS §4.5 |

### 2.3 What this OS explicitly does NOT do

(From Payment OS §2.2 — prevents scope creep)

- Does not: **Compute entitlement** — Compensation OS decides how much to credit. Wallet module shows the result, never computes it.
- Does not: **Interpret SLA state** — Quality OS domain. Wallet may show that bonus is suspended, never why SLA failed.
- Does not: **Determine bonus eligibility or tier** — Compensation OS. Wallet shows bonus credit line items, never tier logic.
- Does not: **Execute collections against CSP** — Payment OS is not a collections engine. POST_EXIT_RECOVERABLE_DUE is an accounting state.
- Does not: **Apply discretionary corrections or rounding** — Every deduction is system-defined, versioned, deterministic.
- Does not: **Decide routing state** — Demand & Allocation OS. Wallet has zero routing information.

### 2.4 Events (only what matters for this module)

| Event | Source | Why it matters to this module |
|---|---|---|
| SETTLEMENT_LOCKED | Payment OS | Settlement amount becomes final for this cycle. RESERVED_FOR_SETTLEMENT updates. Badge changes to "locked". |
| WITHDRAWAL_INITIATED | Payment OS | Withdrawal request accepted. Amount reserved. Lifecycle card appears. |
| WITHDRAWAL_COMPLETED | Payment OS | Banking confirmed. Terminal success. Card updates. |
| WITHDRAWAL_FAILED | Payment OS | Banking failure or timeout (P192). Reserved amount released. Card updates with reason. |
| DEPOSIT_BALANCE_UPDATED | Payment OS | Any deposit ledger entry. Deposit pool balance changes. |
| ENFORCEMENT_POSTURE_UPDATED | Enforcement OS (via Compensation OS) | Wallet state may change (ACTIVE→HOLD→FROZEN). Withdrawal eligibility changes. |
| ASSET_LIABILITY_SETTLED | Asset Custody OS | Write-off processed. Deposit forfeited toward liability. Deposit pool decreases. |
| EXIT_TRIGGER_TRANCHE_1 | Exit OS | S5 entry. Wallet transitions to SETTLING. Tranche 1 (wallet balance post liability auto-adjust) executes. |
| EXIT_TRIGGER_TRANCHE_2 | Exit OS | Custody confirmation or write-off received. Deposit reconciliation (refund remainder after claims). |
| EXIT_TRIGGER_OFFBOARD_EXTEND | Exit OS | T_offboard expiry without settlement gate met. Extends by P35, up to P36 absolute cap. |
| EXIT_COMPLETED (S6) | Exit OS | Terminal. P36 forced or settlement complete. Wallet → CLOSED. Unresolved amounts → POST_EXIT_RECOVERABLE_DUE. |

---

## §3. State Model (Core of Module)

### 3.1 State list (exact OS enum values)

**Wallet state** (Payment OS §4.1):

| State | Meaning (system truth) |
|---|---|
| **ACTIVE** | Credits flow. Withdrawals open (subject to withdrawal day + available balance). Default state. |
| **HOLD** | Credits flow. Withdrawals blocked. FPV investigation in progress. Wallet balance held. |
| **FROZEN** | Credits flow (accrual continues). Withdrawals blocked. CSP is suspended. Most severe pre-exit posture. |
| **SETTLING** | Exit triggered. Final settlement sequence. Tranche logic applies. |
| **CLOSED** | Terminal. All balances resolved. Ledger archived. CSP has exited. |

**Withdrawal lifecycle** (Payment OS §4.5):

| State | Meaning |
|---|---|
| **INITIATED** | Request accepted. Amount reserved from AVAILABLE_BALANCE. Clock starts (P192 = 24hrs). |
| **COMPLETED** | Banking rail confirmed. Funds transferred. Terminal. |
| **FAILED** | Banking failure, timeout, or freeze intervened. Reserved amount released. Terminal. |

**Compensation posture** (shown as context, not owned — Compensation OS §3):

| State | Wallet impact |
|---|---|
| **COMP_STATE_FULL** | Wallet = ACTIVE. All normal. |
| **COMP_STATE_BONUS_SUSPENDED** | Wallet = ACTIVE. Bonus credits stop. Base continues. |
| **COMP_STATE_FINANCIAL_HOLD** | Wallet = HOLD. Withdrawals blocked. |
| **COMP_STATE_PAYOUT_FROZEN** | Wallet = FROZEN. Withdrawals blocked. |
| **COMP_STATE_SETTLED** | Wallet = SETTLING → CLOSED. Terminal. |

### 3.2 State → Action mapping

| State | Allowed action | Why |
|---|---|---|
| ACTIVE (+ withdrawal day + AVAILABLE_BALANCE > 0) | **Initiate withdrawal** | Only state where CSP can act. Must pass: wallet ACTIVE + today in P175 + amount <= AVAILABLE_BALANCE + remaining_today < P176. |
| ACTIVE (+ wallet-to-deposit eligible) | **Cross-ledger transfer** (wallet → deposit) | Top up deposit for new device issuance. Wallet must be ACTIVE. |
| HOLD | No withdrawal action | Blocked by FPV hold. CSP waits for investigation resolution. |
| FROZEN | No withdrawal action | Blocked by suspension. CSP waits for posture restoration. |
| SETTLING | No CSP action | System executing exit settlement tranches. Triggered by EXIT_TRIGGER_TRANCHE_1 from Exit OS (S5 entry). Tranche 1 (wallet) + Tranche 2 (deposit) execute automatically. |
| CLOSED | No CSP action | Terminal. Archived. Triggered by EXIT_COMPLETED (S6) from Exit OS — either settlement complete or P36 forced closure. |

### 3.3 State → Consequence mapping

| State | What happens if no CSP action |
|---|---|
| ACTIVE | Balance accumulates. Liability auto-adjusts (100% of credit until liability=0). Settlement happens on schedule. No negative consequence — system runs automatically. |
| HOLD | Balance accumulates but is not withdrawable. If FPV clears → releases to ACTIVE. If FPV confirmed → deduction applied, possible FROZEN escalation. |
| FROZEN | Balance accumulates. Withdrawals remain blocked. If posture returns to FULL → wallet returns to ACTIVE with accumulated balance. If exit triggered → SETTLING. |
| SETTLING | Tranche 1 (wallet) + Tranche 2 (deposit) execute automatically. P36 forces S6 if not resolved. |
| CLOSED | Nothing. Terminal. POST_EXIT_RECOVERABLE_DUE may exist as accounting state. |

### 3.4 Deadline visibility (per state)

| State | CSP is bottleneck? | Deadline on card? | Rationale |
|---|---|---|---|
| ACTIVE | Yes (withdrawal timing) | **Yes** — next settlement date, next withdrawal day, remaining withdrawals today | CSP must know when they can act |
| HOLD | No (system investigating) | No — drilldown only: "Investigation in progress" | CSP cannot speed up FPV investigation |
| FROZEN | No (system posture) | No — drilldown: "Payout frozen — posture restoration required" | CSP has no direct action to unfreeze |
| SETTLING | No (system executing) | Drilldown: P36 absolute cap date | Exit is system-driven |
| CLOSED | N/A | N/A | Terminal |
| INITIATED (withdrawal) | No (banking processing) | **Yes** — P192 timeout (24hrs) on withdrawal card | CSP should know when timeout fires |

### 3.5 No-action states

| No-action state | Why no action | Card behavior |
|---|---|---|
| HOLD | FPV investigation active. CSP cannot resolve. | Wallet card shows balance + "Withdrawal paused — investigation in progress". No withdraw CTA. Informational only. |
| FROZEN | CSP suspended. Posture must restore. | Wallet card shows balance + "Payout frozen". No withdraw CTA. Balance continues to accumulate visibly. |
| SETTLING | Exit in progress. System executing. | Wallet card shows "Exit settlement in progress". Tranche status if available. No CTA. |
| CLOSED | Terminal. | Wallet card shows final summary or disappears per exit design. |

---

## §4. Action Model (Strict)

### 4.1 Allowed actions

| Action | Maps to OS transition | Permission | Gate |
|---|---|---|---|
| **Initiate withdrawal** | Payment OS §4.5: creates WITHDRAWAL_INITIATED event | Owner + Admin cannot (Admin cannot withdraw per Constitution §3) → **Owner only** | wallet_state = ACTIVE AND today in P175 AND amount <= AVAILABLE_BALANCE AND remaining_withdrawals_today < P176 |
| **Cross-ledger transfer** (wallet → deposit) | Payment OS §4.6: atomic NETBOX_SECURITY_DEDUCTION (wallet) + SECURITY_FROM_WALLET (deposit) | Owner + Admin (Admin can add money per Constitution §3) | wallet_state = ACTIVE AND amount > 0 AND amount <= WALLET_BALANCE (INV-PAY-02: no negative wallet) |

### 4.2 Disallowed actions

- No: **Editing or reversing any ledger entry** — all entries are immutable (E1)
- No: **Manually freezing or unfreezing wallet** — follows Compensation posture only (Payment OS §4.2)
- No: **Changing settlement schedule or cadence** — system-defined, non-configurable per CSP (Payment OS §5.1)
- No: **Computing or disputing entitlement amounts** — Compensation OS authority
- No: **Withdrawing when wallet state ≠ ACTIVE** — hard gate
- No: **Withdrawing on non-withdrawal days** — P175 gate
- No: **Admin withdrawing money** — Constitution §3: "Admin can put money IN but cannot take money OUT"
- No: **Transferring deposit back to wallet** — one-way transfer only (wallet→deposit per §4.6)

---

## §5. Outcome Model (Cross-OS Effects)

### 5.1 Downstream consequences

| Event | Affects which OS | What changes |
|---|---|---|
| WITHDRAWAL_INITIATED | Payment OS (internal) | AVAILABLE_BALANCE decreases by reserved amount. Withdrawal lifecycle starts. |
| WITHDRAWAL_COMPLETED | Payment OS (internal) | WALLET_BALANCE decreases. Funds leave system to CSP bank account. |
| WITHDRAWAL_FAILED | Payment OS (internal) | Reserved amount returns to AVAILABLE_BALANCE. No external change. |
| Cross-ledger transfer | Payment OS (internal) | WALLET_BALANCE decreases. Deposit pool increases. No external cash movement. |
| SETTLEMENT_LOCKED (upstream) | Payment OS → wallet display | RESERVED_FOR_SETTLEMENT updates. AVAILABLE_BALANCE changes. Badge shows "locked". |
| ENFORCEMENT_POSTURE_UPDATED (upstream) | Enforcement → Compensation → Payment | Wallet state may change. Withdrawal eligibility changes. |
| EXIT_TRIGGER_TRANCHE_1 (upstream) | Exit OS → Payment OS | Wallet enters SETTLING. Tranche 1 executes. No CSP action possible. |
| EXIT_TRIGGER_TRANCHE_2 (upstream) | Exit OS → Payment OS | Deposit reconciliation executes. Remainder refunded or POST_EXIT_RECOVERABLE_DUE created. |
| EXIT_COMPLETED / S6 (upstream) | Exit OS → Payment OS | Wallet enters CLOSED. Terminal. Ledger archived. |

### 5.2 What module SHOWS vs what it OWNS

| Data type | Owner | This module's role |
|---|---|---|
| Wallet balance (3 balances) | Payment OS | **Shows** (read-only) |
| Wallet state | Payment OS (follows Compensation posture) | **Shows** (read-only) |
| Withdrawal lifecycle | Payment OS | **Shows** + **triggers** WITHDRAWAL_INITIATED (Owner only) |
| Cross-ledger transfer | Payment OS | **Triggers** transfer action |
| Wallet ledger entries | Payment OS (credits from Compensation OS) | **Shows** (read-only) |
| Deposit ledger entries | Payment OS (events from Asset Custody OS) | **Shows** (read-only) |
| Deposit pool balance | Payment OS | **Shows** (read-only) |
| Liability balance | Payment OS | **Shows** (read-only) |
| Settlement schedule | Payment OS | **Shows** (read-only) |
| Compensation posture | Compensation OS | **Shows** (read-only, as context for wallet state) |
| Enforcement posture | Enforcement OS | **Shows** (read-only, as reason for HOLD/FROZEN) |
| Exit state (S0–S6) | Exit OS | **Shows** (read-only, as trigger for SETTLING/CLOSED) |
| Exit settlement tranches | Exit OS → Payment OS | **Shows** (read-only — tranche status during SETTLING) |

---

## §6. Failure Modes (Why Module Exists)

| Type | Failure this module prevents |
|---|---|
| **Invisible** | Carry fee silently accumulates. Liability auto-adjusts without CSP knowing. Deposit shrinks from damage claims with no visibility. |
| **Delayed** | CSP doesn't know next settlement date. Doesn't know withdrawal was rejected until ops call. Doesn't know freeze lifted and balance is now available. |
| **Incorrect** | CSP thinks WALLET_BALANCE is withdrawable (doesn't know about RESERVED_FOR_SETTLEMENT). CSP thinks deposit is unchanged (doesn't see device issuance deductions). |
| **Stuck** | Withdrawal in INITIATED state — CSP doesn't know if it went through or timed out. Wallet in HOLD — CSP doesn't understand why or what to expect. |
| **Misrouted responsibility** | CSP calls ops asking "where's my money?" because system provides no self-service financial visibility. CSP blames Wiom for deductions that are deterministic carry fee or damage claims. |

### 6.2 Optimistic UI rollback (for DIRECT actions)

| DIRECT action | Optimistic UI behavior | On server rejection |
|---|---|---|
| Initiate withdrawal | Show withdrawal card as INITIATED. Decrease AVAILABLE_BALANCE by amount. | Revert AVAILABLE_BALANCE. Remove withdrawal card. Show error toast: "Withdrawal failed: {reason}" (e.g., WITHDRAWAL_WINDOW_CLOSED, INSUFFICIENT_BALANCE, WALLET_STATE_NOT_ACTIVE, DAILY_LIMIT_REACHED). |
| Cross-ledger transfer | Show wallet debit + deposit credit. Update both balances. | Revert both balances. Show error toast: "Transfer failed: {reason}" (e.g., WALLET_STATE_NOT_ACTIVE, INSUFFICIENT_BALANCE). |

---

## §7. Non-Scope (Hard Boundary)

- Not a **compensation calculation** module — does not explain why ₹300 per recharge or why bonus tier is Good/VG/Excellent
- Does not handle **SLA or quality display** — bonus suspension reason is Enforcement posture, not wallet domain
- Does not compute **carry fee rate or idle threshold** — Asset Custody OS + Compensation OS authority; wallet shows the debit entry only
- Does not decide **when to freeze/unfreeze** — follows Compensation posture state mechanically
- Does not show **routing, allocation, or zone data** — zero overlap with D&A/Capacity OS
- Does not govern **customer payment or customer recharge** — CSP wallet and customer money are structurally separate (BDN-SYSTEM-01)
- Does not handle **exit settlement negotiation** — exit settlement is deterministic tranches, not negotiable
- Does not provide **analytics, trends, or projections** — shows current state and history, never forecasts (Constitution §11 equivalent: no execution-layer analytics in OS module)

---

## §8. Success Criteria

### System criteria (module is correct if):

- [x] **Truth is always visible:** All three balances, wallet state, deposit pool, liability, settlement schedule, withdrawal status visible at all times
- [x] **No action ambiguity:** Withdrawal CTA appears only when all gates pass (ACTIVE + withdrawal day + balance > 0 + Owner). Absent otherwise — not disabled.
- [x] **No invisible consequence:** Every deduction has a line item. Every freeze has a reason. Every settlement has a date.
- [x] **Lifecycle always progresses:** Withdrawal moves from INITIATED → COMPLETED/FAILED within P192 (24hrs). Settlement executes twice-weekly. No stuck states.
- [x] **Same input → same outcome:** Withdrawal gate is deterministic. Same balance + same state + same day → same eligibility.

### User criteria (module is useful if):

For each CSP question:

| CSP Question | System criterion | User criterion |
|---|---|---|
| Q1: कितना निकाल सकता हूँ और कब? | AVAILABLE_BALANCE + P175 days + wallet state gate always computed | CSP sees withdrawable amount + next withdrawal day within 2 seconds |
| Q2: क्या-क्या जमा हुआ, क्या-क्या कटा? | Wallet ledger + deposit ledger entries with line-item detail | CSP can trace every credit and debit to a specific event |
| Q3: मेरा पैसा पक्का है या अभी बदल सकता है? | SETTLEMENT_LOCKED badge + posture verification status | CSP knows whether current cycle amount is final or still changing |
| Q4: सिक्योरिटी कितनी बची और क्यों बदली? | Deposit ledger with all entry types | CSP can see deposit balance and every change with reason |
| Q5: निकासी हुई या नहीं? | Withdrawal lifecycle INITIATED/COMPLETED/FAILED with timestamps | CSP knows withdrawal status without calling ops |

---

## §9. Design Principle (1 line)

> **"Show every rupee's journey — from where it came, what it became, and where it went — so the CSP never has to ask."**

---

## §10. Derived Layers (DO AFTER ABOVE)

**NOT FILLED** — §10 is derived after §0-§9 lock. Screens, API contract, copy keys, UX flows, deep-links, build spec, and test suite come after module lock.

---

## Validation Trace

| Template field | Source | Verified |
|---|---|---|
| §2.2 Wallet state enum | Payment OS §4.1 (ACTIVE/HOLD/FROZEN/SETTLING/CLOSED) | Exact match |
| §2.2 Three-balance model | Payment OS §4.4 (WALLET_BALANCE/RESERVED_FOR_SETTLEMENT/AVAILABLE_BALANCE) | Exact match |
| §2.2 Withdrawal lifecycle | Payment OS §4.5 (INITIATED/COMPLETED/FAILED) | Exact match |
| §2.2 Deposit entry types | Payment OS §7.2 (7 types + SETTLEMENT_RELEASE) | Exact match |
| §2.2 Compensation posture | Compensation OS §3 (5 states) | Exact match |
| §3.1 All states | OS enum values — no invention | Verified |
| §4.1 Withdrawal action | Payment OS §4.5 transition | Verified |
| §4.1 Cross-ledger transfer | Payment OS §4.6 transition | Verified |
| §4.1 Permission: Owner only withdraw | Constitution §3: "Admin cannot take money OUT" | Verified |
| §4.1 Permission: Admin can transfer | Constitution §3: "Admin can add money (deposits)" | Verified |
| §7 Non-scope | Payment OS §2.2 boundary + BDN-SYSTEM-01 | Verified |
| §2.1 Exit OS tertiary | Exit OS §6.3 downstream triggers to Payment OS | Verified |
| §2.4 Exit events | EXIT_TRIGGER_TRANCHE_1/2, EXIT_COMPLETED from Exit OS §6.3 | Verified |
| §3.2 SETTLING trigger | Payment OS §4.2: "Any state → SETTLING: On exit trigger from Exit OS" | Verified |
| §3.2 CLOSED trigger | Payment OS §4.2: "SETTLING → CLOSED: On final tranche + reconciliation, OR P36 forced closure" | Verified |

**Gaps flagged:** None. All 5 CSP questions trace to OS authority.

---

*Wallet Module Design v1.0 | April 5, 2026 | Template v1.3*
*Primary OS: Payment & Settlement OS v1.8 LOCKED*
