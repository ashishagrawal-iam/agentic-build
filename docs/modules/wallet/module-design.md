# MODULE DESIGN: Wallet (All 6 Screens)

**Template:** Module Design Template v1.3 (LOCKED)
**Generated:** 2026-04-05
**Primary OS:** Payment & Settlement OS v2.1
**Secondary OSes:** Compensation OS v1.9, Asset Custody OS v1.5
**Tertiary OS:** Exit OS v1.7
**Removed (v2.0.1):** Enforcement & FPV OS — no longer a direct dependency. All freeze signals route through Compensation posture (INV-PAY-11).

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

> **The Payment & Settlement OS maintains three balances (WALLET_BALANCE, RESERVED_FOR_SETTLEMENT, AVAILABLE_BALANCE), a deposit ledger, a liability ledger, wallet state (ACTIVE/HOLD/FROZEN/SETTLING/CLOSED), withdrawal as atomic debit-execute-or-rollback (COMPLETED/FAILED — no intermediate state), wallet mutation priority order, and settlement schedule — all of which are invisible to the CSP today.**

Connection test: System truth directly answers every CSP question:
- Q1 → AVAILABLE_BALANCE + P175 withdrawal days + wallet state gate
- Q2 → Wallet ledger entries (credits/debits) + deposit ledger entries
- Q3 → SETTLEMENT_LOCKED badge + Compensation posture state + wallet state
- Q4 → Deposit ledger (INITIAL_DEPOSIT, DEVICE_ISSUED, DEVICE_RETURN_CREDIT, DAMAGE_CLAIM, LOSS_RECOVERY, SECURITY_PAID, SECURITY_FROM_WALLET)
- Q5 → Withdrawal outcome (COMPLETED / FAILED — atomic, no intermediate state)

### C. Breakage test

| Perspective | What breaks |
|-------------|-------------|
| **CSP** | Cannot plan expenses. Doesn't know when settlement happens. Doesn't know if carry fee is eating balance. Cannot verify whether withdrawal reached bank. Doesn't understand deposit deductions. |
| **System** | Withdrawal requests fail silently. Liability accumulates invisibly. Deposit claims have no CSP awareness. Settlement cadence has no visibility surface. Wallet freeze has no explanation channel. |
| **Behavior** | CSP calls ops repeatedly asking "where's my money?" CSP mistrusts system because deductions appear without explanation. CSP hoards devices thinking no cost (carry fee invisible). CSP withdraws at wrong time, gets rejected, concludes system is broken. |

### D. Scale test

> **1 per CSP.** One wallet per CSP. One deposit pool per CSP. Withdrawal is atomic (no concurrent requests — P176 default=1 per day). Transaction history grows linearly with recharges + device events.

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
| **Primary** | Payment & Settlement OS | v2.1 LOCKED |
| Secondary | Compensation OS | v1.9 LOCKED |
| Secondary | Asset Custody OS | v1.5 LOCKED |
| Tertiary | Exit OS | v1.7 LOCKED |
| Removed | ~~Enforcement & FPV OS~~ | All freeze signals route through Compensation posture (INV-PAY-11). Not a direct dependency. |

### 2.2 What truth does this OS produce?

| Truth type | What | Source OS |
|---|---|---|
| **Balances** | WALLET_BALANCE, RESERVED_FOR_SETTLEMENT, AVAILABLE_BALANCE | Payment OS §4.4 |
| **Wallet state** | ACTIVE / HOLD / FROZEN / SETTLING / CLOSED | Payment OS §4.1 |
| **Deposit pool balance** | current_ledger_balance (deposit ledger) | Payment OS §7.2 |
| **Liability balance** | Total outstanding liability (types: carry fee overflow, damage/loss excess, FPV debit overflow). Exhaustive — new types require OS version increment. | Payment OS v2.1 §5.2 |
| **Settlement schedule** | Next settlement date, last settlement amount, cadence (twice-weekly). Settlement is atomic per-CSP wallet credit — no settlement state machine. Settlement completes before Tranche 1 executes. | Payment OS v2.1 §4.4, §5.1 |
| **Withdrawal outcome** | COMPLETED / FAILED per withdrawal_id. Atomic debit-execute-or-rollback. No INITIATED state. No reservation. | Payment OS v2.1 §4.5 |
| **Wallet mutation priority** | (1) Liability auto-adjust, (2) Settlement reservation, (3) Carry fee/FPV deduction, (4) Withdrawal, (5) Cross-ledger transfer. Per-event at execution time. | Payment OS v2.1 §4.4 |
| **Withdrawal window** | Is today a withdrawal day? Remaining withdrawals today (P176 default=1)? Next withdrawal day? | Payment OS v2.1 §4 (P175, P176) |
| **Wallet ledger entries** | **Canonical authoritative enum (v2.1 §4.4).** Credits: BASE_PAYOUT, BONUS_CREDIT, FPV_RELEASED, INTERVENTION_CREDIT, SETTLEMENT_CORRECTION (credit). Debits: CARRY_FEE, NETBOX_SECURITY_DEDUCTION, FPV_DEDUCTION, LIABILITY_AUTO_ADJUST, SETTLEMENT_CORRECTION (debit), WITHDRAWAL. 10 total entry types — downstream artifacts must use these exact names. | Payment OS v2.1 §4.4 Wallet Ledger Entry Types |
| **Deposit ledger entries** | INITIAL_DEPOSIT, DEVICE_ISSUED, DEVICE_RETURN_CREDIT, DAMAGE_CLAIM, LOSS_RECOVERY, SECURITY_PAID, SECURITY_FROM_WALLET, DEPOSIT_FORFEITURE (v2.1 — device write-off via ASSET_LIABILITY_SETTLED, not mapped to LOSS_RECOVERY), SETTLEMENT_RELEASE | Payment OS v2.1 §7.2 |
| **Compensation posture** | COMP_STATE_FULL / BONUS_SUSPENDED / FINANCIAL_HOLD / PAYOUT_FROZEN / SETTLED | Compensation OS §3 |
| ~~Enforcement posture~~ | **Removed (v2.0.1).** All freeze signals route through Compensation posture (COMP_POSTURE_CHANGED). Payment OS does not consume Enforcement events directly. | INV-PAY-11 |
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
| WITHDRAWAL_COMPLETED | Payment OS | Bank confirmed within atomic transaction. Wallet debited. Terminal success. |
| WITHDRAWAL_FAILED | Payment OS | Bank rejected or unavailable. Wallet unchanged. CSP may retry. |
| DEPOSIT_BALANCE_UPDATED | Payment OS | Any deposit ledger entry. Deposit pool balance changes. |
| COMP_POSTURE_CHANGED | Compensation OS v1.9 | Wallet state transitions per §4.1 mapping. Includes all freeze/unfreeze signals (Enforcement routes through Compensation). Replaces direct Enforcement dependency. |
| SETTLEMENT_CORRECTION_ISSUED | Compensation OS v1.9 | Forward-effective correction entry in wallet ledger. correction_ref links to original. |
| COMP_INTERVENTION_SUPPORT_CREATED | Compensation OS v1.9 | Wallet credit (intervention support). Subject to liability auto-adjust. |
| ASSET_LIABILITY_SETTLED | Asset Custody OS | Write-off processed. Deposit forfeited toward liability. Deposit pool decreases. |
| EXIT_TRIGGER_TRANCHE_1 | Exit OS | S5 entry. Wallet transitions to SETTLING. Current operation completes first. Settlement completes before Tranche 1. |
| EXIT_TRIGGER_TRANCHE_2 | Exit OS | Custody confirmation or write-off received. Deposit reconciliation (refund remainder after claims). |
| EXIT_COMPLETED (S6) | Exit OS | Terminal. P36 forced or settlement complete. Wallet → CLOSED. Unresolved amounts → POST_EXIT_RECOVERABLE_DUE. |
| BANK_ACCOUNT_ADDED | Payment OS v2.1 §4.8 | New bank account added and verified. Payload: csp_id, bank_account_id, bank_name, state. Enables withdrawal routing. |
| BANK_ACCOUNT_DEACTIVATED | Payment OS v2.1 §4.8 | Bank account deactivated. Payload: csp_id, bank_account_id, reason (OWNER_DEACTIVATED / VERIFICATION_FAILED). If no active account remains, withdrawal gate blocks (NO_BANK_ACCOUNT). |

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

**Withdrawal outcome** (Payment OS v2.1 §4.5 — atomic, no lifecycle):

| Outcome | Meaning |
|---|---|
| **COMPLETED** | Bank confirmed within atomic transaction. Wallet debited. Funds transferred. Terminal. |
| **FAILED** | Bank rejected or unavailable. Wallet unchanged. CSP may retry manually. Terminal. |

No INITIATED state. No reservation. No P192 timeout. Withdrawal is synchronous atomic debit-execute-or-rollback per ASM-PAY-06.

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
| ACTIVE (+ withdrawal day + AVAILABLE_BALANCE > 0 + active bank account) | **Initiate withdrawal** | Only state where CSP can act. Must pass: wallet ACTIVE + active bank account exists (INV-PS-23) + today in P175 + amount <= AVAILABLE_BALANCE + remaining_today < P176. No bank account = NO_BANK_ACCOUNT rejection. |
| ACTIVE (+ wallet-to-deposit eligible) | **Cross-ledger transfer** (wallet → deposit) | Top up deposit for new device issuance. Wallet must be ACTIVE. |
| HOLD | No withdrawal action | Blocked by FPV hold. CSP waits for investigation resolution. |
| FROZEN | No withdrawal action | Blocked by suspension. CSP waits for posture restoration. |
| SETTLING | No CSP action | System executing exit settlement tranches. Triggered by EXIT_TRIGGER_TRANCHE_1 from Exit OS (S5 entry). Tranche 1 (wallet) + Tranche 2 (deposit) execute automatically. |
| CLOSED | No CSP action | Terminal. Archived. Triggered by EXIT_COMPLETED (S6) from Exit OS — either settlement complete or P36 forced closure. |

### 3.3 State → Consequence mapping

| State | What happens if no CSP action |
|---|---|
| ACTIVE | Balance accumulates. Liability auto-adjusts (100% of credit until liability=0). Settlement happens on schedule. If withdrawal attempted during settlement batch processing, system returns WITHDRAWAL_DELAYED_BY_SETTLEMENT — CSP retries after settlement completes. No queue, no persistent wait. No negative consequence for inaction — system runs automatically. [PS v2.0.1 §4.4, FM-PAY-08] |
| HOLD | Balance accumulates but is not withdrawable. If posture changes to FULL/BONUS_SUSPENDED → ACTIVE. If posture changes to PAYOUT_FROZEN → FROZEN. |
| FROZEN | Balance accumulates. Withdrawals remain blocked. If posture returns to FULL/BONUS_SUSPENDED → ACTIVE. If posture changes to FINANCIAL_HOLD → HOLD. If exit triggered → SETTLING. [v2.0.1: FROZEN exit follows §4.1 posture mapping, not just "return to FULL"] |
| SETTLING | Tranche 1 (wallet) + Tranche 2 (deposit) execute automatically. P36 forces S6 if not resolved. Posture changes received during SETTLING are recorded for audit but do not alter wallet state — SETTLING is irreversible, only EXIT_COMPLETED transitions to CLOSED. [PS v2.0.1 §4.2] |
| CLOSED | Nothing. Terminal. POST_EXIT_RECOVERABLE_DUE may exist as accounting state. |

### 3.4 Deadline visibility (per state)

| State | CSP is bottleneck? | Deadline on card? | Rationale |
|---|---|---|---|
| ACTIVE | Yes (withdrawal timing) | **Yes** — next settlement date, next withdrawal day, remaining withdrawals today | CSP must know when they can act |
| HOLD | No (system investigating) | No — drilldown only: "Investigation in progress" | CSP cannot speed up FPV investigation |
| FROZEN | No (system posture) | No — drilldown: "Payout frozen — posture restoration required" | CSP has no direct action to unfreeze |
| SETTLING | No (system executing) | Drilldown: P36 absolute cap date | Exit is system-driven |
| CLOSED | N/A | N/A | Terminal |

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
| **Initiate withdrawal** | Payment OS v2.1 §4.5: atomic debit-execute-or-rollback. Emits WITHDRAWAL_COMPLETED or WITHDRAWAL_FAILED. No INITIATED state. | **Owner only** (Admin cannot withdraw per Constitution §3) | wallet_state = ACTIVE AND active bank account exists (INV-PS-23) AND today in P175 AND amount <= AVAILABLE_BALANCE AND remaining_withdrawals_today < P176 |
| **Cross-ledger transfer** (wallet → deposit) | Payment OS v2.1 §4.6: atomic NETBOX_SECURITY_DEDUCTION (wallet) + SECURITY_FROM_WALLET (deposit) | Owner + Admin (Admin can add money per Constitution §3) | wallet_state = ACTIVE AND amount > 0 AND amount <= AVAILABLE_BALANCE (INV-PS-20: must respect settlement reservation) |
| **Add/change/deactivate bank account** | Payment OS v2.1 §4.8: CSP_BANK_ACCOUNT entity. States: ACTIVE / INACTIVE. Max 1 ACTIVE per CSP (INV-PS-22). Adding new account deactivates previous. Verification required before ACTIVE. Emits BANK_ACCOUNT_ADDED or BANK_ACCOUNT_DEACTIVATED. | **Owner only** (Admin can view but cannot modify per Constitution §3 — phone number and bank account are identity) | No gate beyond Owner permission. Settlement-cycle binding: mid-cycle changes take effect next cycle (INV-PS-25). |

### 4.2 Disallowed actions

- No: **Editing or reversing any ledger entry** — all entries are immutable (E1)
- No: **Manually freezing or unfreezing wallet** — follows Compensation posture only (Payment OS §4.2)
- No: **Changing settlement schedule or cadence** — system-defined, non-configurable per CSP (Payment OS §5.1)
- No: **Computing or disputing entitlement amounts** — Compensation OS authority
- No: **Withdrawing when wallet state ≠ ACTIVE** — hard gate
- No: **Withdrawing on non-withdrawal days** — P175 gate
- No: **Admin withdrawing money** — Constitution §3: "Admin can put money IN but cannot take money OUT"
- No: **Admin modifying bank account** — Constitution §3: phone number and bank account are identity — Owner only (INV-PS-24). Admin can view bank account details but cannot add, change, or deactivate.
- No: **Transferring deposit back to wallet** — one-way transfer only (wallet→deposit per §4.6)

---

## §5. Outcome Model (Cross-OS Effects)

### 5.1 Downstream consequences

| Event | Affects which OS | What changes |
|---|---|---|
| WITHDRAWAL_COMPLETED | Payment OS (internal) | WALLET_BALANCE decreases atomically. Funds leave system to CSP bank account. |
| WITHDRAWAL_FAILED | Payment OS (internal) | Wallet unchanged. No balance mutation. CSP may retry manually. |
| Cross-ledger transfer | Payment OS (internal) | WALLET_BALANCE decreases. Deposit pool increases. No external cash movement. |
| SETTLEMENT_LOCKED (upstream) | Payment OS → wallet display | RESERVED_FOR_SETTLEMENT updates. AVAILABLE_BALANCE changes. Badge shows "locked". |
| COMP_POSTURE_CHANGED (upstream) | Compensation OS → Payment OS | Wallet state transitions per §4.1 mapping. All freeze/unfreeze signals (including Enforcement integrity) route through Compensation. |
| EXIT_TRIGGER_TRANCHE_1 (upstream) | Exit OS → Payment OS | Wallet enters SETTLING. Tranche 1 executes. No CSP action possible. |
| EXIT_TRIGGER_TRANCHE_2 (upstream) | Exit OS → Payment OS | Deposit reconciliation executes. Remainder refunded or POST_EXIT_RECOVERABLE_DUE created. |
| EXIT_COMPLETED / S6 (upstream) | Exit OS → Payment OS | Wallet enters CLOSED. Terminal. Ledger archived. |

### 5.2 What module SHOWS vs what it OWNS

| Data type | Owner | This module's role |
|---|---|---|
| Wallet balance (3 balances) | Payment OS | **Shows** (read-only) |
| Wallet state | Payment OS (follows Compensation posture) | **Shows** (read-only) |
| Withdrawal outcome | Payment OS | **Shows** COMPLETED/FAILED + **triggers** atomic withdrawal (Owner only) |
| Cross-ledger transfer | Payment OS | **Triggers** transfer action |
| Wallet ledger entries | Payment OS (credits from Compensation OS) | **Shows** (read-only) |
| Deposit ledger entries | Payment OS (events from Asset Custody OS) | **Shows** (read-only) |
| Deposit pool balance | Payment OS | **Shows** (read-only) |
| Liability balance | Payment OS | **Shows** (read-only) |
| Settlement schedule | Payment OS | **Shows** (read-only) |
| Compensation posture | Compensation OS | **Shows** (read-only, as context for wallet state) |
| ~~Enforcement posture~~ | ~~Enforcement OS~~ | **Removed (v2.0.1).** Freeze signals route through Compensation posture. walletStateReason uses Compensation OS terms. |
| Exit state (S0–S6) | Exit OS | **Shows** (read-only, as trigger for SETTLING/CLOSED) |
| Exit settlement tranches | Exit OS → Payment OS | **Shows** (read-only — tranche status during SETTLING) |

---

## §6. Failure Modes (Why Module Exists)

| Type | Failure this module prevents |
|---|---|
| **Invisible** | Carry fee silently accumulates. Liability auto-adjusts without CSP knowing. Deposit shrinks from damage claims with no visibility. |
| **Delayed** | CSP doesn't know next settlement date. Doesn't know withdrawal was rejected until ops call. Doesn't know freeze lifted and balance is now available. |
| **Incorrect** | CSP thinks WALLET_BALANCE is withdrawable (doesn't know about RESERVED_FOR_SETTLEMENT). CSP thinks deposit is unchanged (doesn't see device issuance deductions). |
| **Stuck** | Wallet in HOLD — CSP doesn't understand why or what to expect. Withdrawal failed but CSP doesn't see the result. [v2.0.1: INITIATED state removed — withdrawal is atomic, so "stuck in INITIATED" no longer possible. Remaining stuck risk is HOLD comprehension.] |
| **Blocked by timing** | CSP tries to withdraw during settlement batch processing — gets WITHDRAWAL_DELAYED_BY_SETTLEMENT. CSP doesn't understand why and gives up. [PS v2.0.1 FM-PAY-08: CSP retries after settlement completes. No queue.] |
| **Misrouted responsibility** | CSP calls ops asking "where's my money?" because system provides no self-service financial visibility. CSP blames Wiom for deductions that are deterministic carry fee or damage claims. |

### 6.2 Optimistic UI rollback (for DIRECT actions)

| DIRECT action | Optimistic UI behavior | On server rejection |
|---|---|---|
| Initiate withdrawal | **No optimistic UI (v2.0.1).** Withdrawal is atomic — wait for server response. Show loading state during execution. On COMPLETED: update balance. On FAILED: show error toast with failure_reason. No intermediate INITIATED card. [ASM-PAY-06: synchronous atomic] |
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
- [x] **Lifecycle always progresses:** Withdrawal resolves atomically — COMPLETED or FAILED, no intermediate state. Settlement executes twice-weekly. No stuck states.
- [x] **Same input → same outcome:** Withdrawal gate is deterministic. Same balance + same state + same day → same eligibility.

### User criteria (module is useful if):

For each CSP question:

| CSP Question | System criterion | User criterion |
|---|---|---|
| Q1: कितना निकाल सकता हूँ और कब? | AVAILABLE_BALANCE + P175 days + wallet state gate always computed | CSP sees withdrawable amount + next withdrawal day within 2 seconds |
| Q2: क्या-क्या जमा हुआ, क्या-क्या कटा? | Wallet ledger + deposit ledger entries with line-item detail | CSP can trace every credit and debit to a specific event |
| Q3: मेरा पैसा पक्का है या अभी बदल सकता है? | SETTLEMENT_LOCKED badge + posture verification status | CSP knows whether current cycle amount is final or still changing |
| Q4: सिक्योरिटी कितनी बची और क्यों बदली? | Deposit ledger with all entry types | CSP can see deposit balance and every change with reason |
| Q5: निकासी हुई या नहीं? | Withdrawal outcome COMPLETED/FAILED (atomic — immediate result) | CSP knows withdrawal result without calling ops |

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
| §2.2 Wallet state enum | Payment OS v2.1 §4.1 (ACTIVE/HOLD/FROZEN/SETTLING/CLOSED) | Exact match |
| §2.2 Three-balance model | Payment OS v2.1 §4.4 (WALLET_BALANCE/RESERVED_FOR_SETTLEMENT/AVAILABLE_BALANCE) | Exact match |
| §2.2 Withdrawal outcome | Payment OS v2.1 §4.5 (COMPLETED/FAILED — no INITIATED) | Exact match |
| §2.2 Wallet mutation priority | Payment OS v2.1 §4.4 (5-level priority order) | Exact match |
| §2.2 Deposit entry types | Payment OS §7.2 (7 types + SETTLEMENT_RELEASE) | Exact match |
| §2.2 Compensation posture | Compensation OS §3 (5 states) | Exact match |
| §3.1 All states | OS enum values — no invention | Verified |
| §4.1 Withdrawal action | Payment OS v2.1 §4.5 atomic debit-execute-or-rollback | Verified |
| §4.1 Cross-ledger transfer | Payment OS v2.1 §4.6 (gate: AVAILABLE_BALANCE per INV-PS-20) | Verified |
| §4.1 Permission: Owner only withdraw | Constitution §3: "Admin cannot take money OUT" | Verified |
| §4.1 Permission: Admin can transfer | Constitution §3: "Admin can add money (deposits)" | Verified |
| §7 Non-scope | Payment OS §2.2 boundary + BDN-SYSTEM-01 | Verified |
| §2.1 Exit OS tertiary | Exit OS §6.3 downstream triggers to Payment OS | Verified |
| §2.4 Exit events | EXIT_TRIGGER_TRANCHE_1/2, EXIT_COMPLETED from Exit OS §6.3 | Verified |
| §3.2 SETTLING trigger | Payment OS §4.2: "Any state → SETTLING: On exit trigger from Exit OS" | Verified |
| §3.2 CLOSED trigger | Payment OS §4.2: "SETTLING → CLOSED: On final tranche + reconciliation, OR P36 forced closure" | Verified |

| §4.1 Bank account action | Payment OS v2.1 §4.8: Owner-only, ACTIVE/INACTIVE states, settlement-cycle binding | Verified |
| §4.1 Withdrawal gate: bank account | Payment OS v2.1 §4.5 step 1 + §4.4 Withdrawal Window (INV-PS-23) | Verified |
| §4.2 Admin bank restriction | Payment OS v2.1 §4.8: "Admin can view but cannot modify" (INV-PS-24) | Verified |
| §2.2 Canonical wallet entry types | Payment OS v2.1 §4.4 Wallet Ledger Entry Types (10 types, authoritative enum) | Verified |
| §2.2 DEPOSIT_FORFEITURE entry type | Payment OS v2.1 §7.2 (ASSET_LIABILITY_SETTLED trigger) | Verified |
| §2.4 Bank account events | Payment OS v2.1 §4.8: BANK_ACCOUNT_ADDED, BANK_ACCOUNT_DEACTIVATED | Verified |
| INV-PS-22 | Single Active Bank Account — at most 1 ACTIVE per CSP | Verified |
| INV-PS-23 | Withdrawal Requires Bank Account — NO_BANK_ACCOUNT rejection | Verified |
| INV-PS-24 | Owner-Only Bank Modification — Admin view only | Verified |
| INV-PS-25 | Settlement-Cycle Bank Binding — mid-cycle changes next cycle | Verified |

**Gaps flagged:** None. All 5 CSP questions trace to OS authority.

---

*Wallet Module Design v1.2 | April 6, 2026 | Template v1.3*
*Primary OS: Payment & Settlement OS v2.1 LOCKED*
*v1.0→v1.1: Updated for Payment OS v1.8→v2.0.1. INITIATED state removed. Atomic withdrawal. Enforcement removed as direct dependency. Mutation priority added. Cross-ledger gate = AVAILABLE_BALANCE. FROZEN exit follows posture mapping.*
*v1.1→v1.2: Updated for Payment OS v2.0.1→v2.1. Bank account entity added (§4.8: Owner-only add/change/deactivate, INV-PS-22/23/24/25). Withdrawal gate includes active bank account (NO_BANK_ACCOUNT). Wallet ledger entry types now canonical authoritative enum (10 types). DEPOSIT_FORFEITURE added to deposit entries. BANK_ACCOUNT_ADDED/DEACTIVATED events added. Struck-through INITIATED row removed from §3.4.*
