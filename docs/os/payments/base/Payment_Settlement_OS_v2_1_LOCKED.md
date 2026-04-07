# WIOM CSP SYSTEM
# PAYMENT & SETTLEMENT OS
## Version 2.1 — LOCKED

---

## §1 — OBJECTIVE

The Payment & Settlement OS executes wallet mutation, settlement, and withdrawal strictly from Compensation OS entitlement records and posture state.
It enforces release gating (freeze), executes deterministic settlement cycles, and reconciles asset and enforcement impacts as finalized upstream signals.
It does not compute entitlement, interpret SLA state, or determine eligibility.
Settlement may occur in multiple deterministic tranches when upstream asset or enforcement signals are unresolved.

**One-line lock:** Payment OS moves money. It does not decide money.

---

## §2 — SCOPE & BOUNDARY

### 2.1 What This OS Does

1. Executes wallet credit from Compensation OS entitlement ledger
2. Executes wallet debit from authorized asset/carry fee signals
3. Maintains liability ledger for deductions exceeding wallet balance
4. Auto-adjusts liability against incoming wallet credits (non-negative wallet enforced)
5. Enforces settlement timing (twice-weekly, fixed days)
6. Executes withdrawal to CSP bank account with three-balance model and withdrawal gate
7. Enforces freeze/hold from Compensation posture state
8. Reconciles entitlement ledger <-> wallet ledger (zero-divergence)
9. Executes exit settlement in deterministic tranches
10. Manages deposit ledger (initial deposit, device issuance, return credits, damage/loss claims)
11. Processes asset write-off liability (ASSET_LIABILITY_SETTLED from ACS)
12. Manages POST_EXIT_RECOVERABLE_DUE for forced S6 closures
13. Maintains immutable audit trail
14. Manages CSP bank account entity (add, verify, deactivate) for withdrawal routing

### 2.2 What This OS Does NOT Do

- Compute entitlement (Compensation OS)
- Interpret SLA state (Quality OS)
- Determine bonus eligibility or tier (Compensation OS)
- Alter rate card values (Compensation OS)
- Decide routing state (Demand & Allocation OS)
- Execute collections against CSP (not a collections engine)
- Apply discretionary corrections, rounding, or adjustments
- Write back to Compensation OS

### 2.3 Boundary Invariants

- May only mutate wallet ledger, liability ledger, and deposit ledger
- May not delay entitlement computation upstream
- May freeze wallet only when posture state requires it
- Must reconcile exactly to entitlement ledger — no rounding discretion

---

## §3 — PRIMITIVES IMPLEMENTED

| Primitive | How This OS Implements It |
|---|---|
| P4 — Risk Centralization | CSP bears no payment timing risk. Settlement cadence is system-guaranteed. |
| P6 — Pattern-Based Enforcement | Freeze responds to posture state (pattern-derived), not single events. No manual wallet freeze. |
| P8 — Role-Appropriate Visibility | Wallet, liability, deposit, settlement schedule visible in real time. Non-gameable. |
| E1 — No Retroactive Changes | Settled transactions are immutable. No clawback. No retroactive recovery of withdrawn funds. |
| E2 — No Discretionary Deductions | All deductions system-defined, versioned, deterministic. |
| E3 — No Invisible Starvation | Liability auto-adjustment visible in real time. Deposit ledger visible. |
| F1 — Income Predictability | Fixed settlement days. Deterministic rules. CSP can model cash flow. |
| F4 — Transparency | Every mutation has line-item traceability. Zero divergence. Settlement is decomposable. |

---

## §4 — STATES & TRANSITIONS

### 4.1 Wallet States

| Wallet State | Compensation Posture | Wallet Behavior |
|---|---|---|
| ACTIVE | FULL or BONUS_SUSPENDED | Credits flow. Withdrawals open. Liability auto-adjusts. |
| HOLD | FINANCIAL_HOLD | Credits flow. Withdrawals blocked. Liability auto-adjusts. |
| FROZEN | PAYOUT_FROZEN | Credits flow (accrual continues). Withdrawals blocked. |
| SETTLING | SETTLED (exit triggered) | Final settlement sequence. Tranche logic applies. |
| CLOSED | SETTLED (exit complete) | All balances resolved. Ledger archived. |

### 4.2 State Transition Rules

- Wallet state exclusively follows Compensation posture state — Payment OS never independently changes wallet state. All freeze signals (including Enforcement integrity freeze) route through Compensation OS posture before reaching Payment OS.
- ACTIVE -> HOLD: Immediate on posture state change to FINANCIAL_HOLD
- HOLD -> ACTIVE: Immediate on posture state change to FULL or BONUS_SUSPENDED
- ACTIVE/HOLD -> FROZEN: Immediate on posture state change to PAYOUT_FROZEN
- FROZEN -> state per §4.1 mapping for the new posture: If posture changes to FULL or BONUS_SUSPENDED → wallet ACTIVE. If posture changes to FINANCIAL_HOLD → wallet HOLD.
- Any state -> SETTLING: On EXIT_TRIGGER_TRANCHE_1 from Exit OS. If wallet is mid-operation when EXIT_TRIGGER_TRANCHE_1 arrives, current operation completes first. Settlement completes for that CSP before Tranche 1 executes.
- SETTLING -> CLOSED: On EXIT_COMPLETED emission (final tranche completion + reconciliation verification, OR P36 forced closure)
- Posture changes received while wallet is in SETTLING are recorded for audit but do not alter wallet state or interrupt in-progress settlement or exit execution. SETTLING is irreversible — only EXIT_COMPLETED transitions to CLOSED.

### 4.3 Key Principle

Freeze blocks withdrawal, not accrual. When wallet is FROZEN: Compensation OS continues writing entitlement entries. Payment OS continues crediting wallet. Wallet balance accumulates. Withdrawal is blocked. Liability auto-adjustment continues. When freeze lifts, CSP has accumulated balance available immediately.

### 4.4 Balance Model

Payment OS maintains three computed balances per CSP wallet:

| Balance | Definition | Mutability |
|---|---|---|
| **WALLET_BALANCE** | Total ledger balance (all credits minus all debits historically) | Updated on every wallet mutation |
| **RESERVED_FOR_SETTLEMENT** | Amount earmarked for current cycle settlement | Updated on SETTLEMENT_LOCKED (atomic reservation) |
| **AVAILABLE_BALANCE** | WALLET_BALANCE - RESERVED_FOR_SETTLEMENT | Derived (computed, not stored independently) |

**Reservation rules:**
1. On SETTLEMENT_LOCKED: reserve exact locked amount immediately. Atomic with lock event. Non-withdrawable from that moment.
2. Reservation mode: P_SETTLEMENT_RESERVE_MODE (SPR, Operational).
   - PROVISIONAL (v1 default): reserve only on SETTLEMENT_LOCKED. Higher CSP liquidity.
   - STRICT (v2): continuous reservation from projected amount.
   - v1 implements PROVISIONAL only.

**Withdrawal gate:**
- withdrawal_amount <= AVAILABLE_BALANCE. If not -> REJECT.

### Withdrawal Window (v1.7)

**Rule:** Withdrawals are permitted only on days listed in P_PA_WITHDRAWAL_DAYS (P175). On all other days, the withdraw command returns WITHDRAWAL_WINDOW_CLOSED.

**Window behavior:**

| Condition | System response |
|---|---|
| Today is a withdrawal day AND wallet state = ACTIVE AND active bank account exists | Withdrawal allowed (subject to AVAILABLE_BALANCE gate) |
| Today is NOT a withdrawal day | WITHDRAWAL_WINDOW_CLOSED. Return 422 + reason. |
| Today is a withdrawal day AND wallet state = HOLD/FROZEN/SETTLING | Withdrawal blocked by wallet state (existing rules apply). |
| Today is a withdrawal day AND wallet state = ACTIVE AND no active bank account | NO_BANK_ACCOUNT. Return 422 + reason. (INV-PS-23) |

**Per-day cap:** Maximum P_PA_MAX_WITHDRAWALS_PER_DAY (P176) withdrawals per CSP per withdrawal day.

**Settlement ordering rule (MANDATORY):**

If a withdrawal day coincides with a settlement processing day:

1. SETTLEMENT_LOCKED fires first (batch start)
2. RESERVED_FOR_SETTLEMENT updates
3. AVAILABLE_BALANCE recomputes (WALLET_BALANCE - RESERVED_FOR_SETTLEMENT)
4. Withdrawal window opens with correct AVAILABLE_BALANCE

Settlement always locks before withdrawal opens. No race condition. If settlement batch has not completed by withdrawal window, withdrawal requests return WITHDRAWAL_DELAYED_BY_SETTLEMENT (422). CSP retries after settlement completes. No queue. No timing separation assumed — withdrawal is evaluated after settlement completes for that CSP per priority table. Does not consume the CSP's withdrawal count.

**CSP visibility:** CSP App must show: which days are withdrawal days, whether today is a withdrawal day, remaining withdrawals today, next withdrawal day if today is not one.
- No race condition: reservation must be atomic with SETTLEMENT_LOCKED.
- No retroactive clawback: once withdrawn, funds are gone. System prevents over-withdrawal upfront.

### Settlement Atomicity (v1.9)

Settlement is an atomic per-CSP wallet credit. It is not a lifecycle. SETTLEMENT_LOCKED arrives → reserve amount → credit wallet → auto-adjust liability → release reservation → done. If processing fails for a CSP, that CSP is skipped and retried in the next batch. No settlement state machine exists.

If EXIT_TRIGGER_TRANCHE_1 arrives during a settlement batch, settlement for that CSP completes first. Tranche 1 executes against the post-settlement balance.

### Wallet Mutation Priority Order (v1.9)

When multiple flows compete for wallet_balance, the following total order applies. Priority is enforced **per-event at execution time** — each wallet mutation checks whether a higher-priority claim exists before executing. This is not a batch-wide ordering rule.

| Priority | Flow | Rationale |
|---|---|---|
| 1 (highest) | Liability auto-adjust | System obligation. §5.2: "100% of incoming credit until liability = 0." |
| 2 | Settlement reservation | System commitment. Twice-weekly cycle. |
| 3 | Carry fee / FPV deduction | System-imposed debits. |
| 4 | Withdrawal | CSP-initiated, real-time. |
| 5 (lowest) | Cross-ledger transfer | CSP-initiated, voluntary. |

**Principle:** System obligations before CSP choices. Mandatory before voluntary.

**Transitive consistency:** This is a complete, non-cyclic total order. For any pair of flows, the higher-priority flow takes precedence.

**Scope clarification:** This priority order governs competing **debit** claims on wallet_balance. Incoming credits (including FPV_RELEASED reversals) are not subject to debit priority — they are applied to wallet_balance first, then liability auto-adjust (priority 1) consumes from the credited amount.

**Wallet state exposure (to Visibility/RMS):**
- wallet_balance — total
- reserved_for_settlement — earmarked (with Provisional / Strict badge per P_SETTLEMENT_RESERVE_MODE)
- available_balance — withdrawable

### Wallet Ledger Entry Types (v2.1)

Canonical entry type names for all wallet ledger mutations. This is the authoritative enum — downstream artifacts (PRD YAML, Surface Contract, Build Spec, ESR) must use these exact names.

| Entry Type | Trigger Event | Direction | Description |
|---|---|---|---|
| BASE_PAYOUT | SETTLEMENT_LOCKED (base component) | Credit | Per-recharge base payout from Compensation OS |
| BONUS_CREDIT | SETTLEMENT_LOCKED (bonus component) | Credit | Tier-based bonus from Compensation OS |
| CARRY_FEE | CUSTODY_CARRY_FEE_ACCRUED | Debit | Idle NetBox daily accrual. Floor ₹0, overflow to liability. |
| LIABILITY_AUTO_ADJUST | Internal (credit arrival + liability > 0) | Debit | 100% of incoming credit consumed until liability = 0. Priority 1 per §4.4. |
| NETBOX_SECURITY_DEDUCTION | Cross-ledger transfer (§4.6) | Debit | Wallet-to-deposit transfer for security top-up. |
| FPV_DEDUCTION | Compensation debit instruction (reason_code = FPV_RECOVERY) | Debit | Integrity penalty. Reason-agnostic execution per §4.6 Financial Instruction Model. |
| FPV_RELEASED | Compensation credit instruction (reason_code = FPV_EXONERATION) | Credit | Penalty reversed on exoneration. |
| INTERVENTION_CREDIT | COMP_INTERVENTION_SUPPORT_CREATED | Credit | Manual correction from Compensation OS. Subject to liability auto-adjust. |
| SETTLEMENT_CORRECTION | SETTLEMENT_CORRECTION_ISSUED | Credit or Debit | Post-settlement forward-effective correction. correction_ref links to original. |
| WITHDRAWAL | Withdrawal execution (§4.5) | Debit | Atomic debit-execute-or-rollback per ASM-PAY-06. |

### 4.5 Withdrawal Lifecycle (v1.9)

**Model:** Withdrawal is a synchronous atomic debit-execute-or-rollback operation. See ASM-PAY-06 for constitutional assumption.

**Execution:** CSP submits withdrawal request. System executes within a single atomic transaction:
1. Check active bank account exists. If not → REJECT (NO_BANK_ACCOUNT).
2. Check withdrawal_amount ≤ AVAILABLE_BALANCE. If not → REJECT.
3. Debit WALLET_BALANCE.
4. Execute bank transfer (synchronous).
5. If bank success → COMMIT. Emit WITHDRAWAL_COMPLETED.
6. If bank failure → ROLLBACK. Wallet unchanged. Emit WITHDRAWAL_FAILED.

**There is no INITIATED reservation state.** No money leaves AVAILABLE_BALANCE unless bank execution succeeds in the same atomic operation. No window exists between debit and bank result. No race condition possible.

**Outcome states:** A withdrawal has exactly two terminal outcomes:
- **COMPLETED** — bank confirmed. Funds transferred. WALLET_BALANCE reduced.
- **FAILED** — bank rejected or unavailable. Wallet unchanged. CSP may retry manually.

**Events emitted:**
- `WITHDRAWAL_COMPLETED` — on bank confirmation. Payload: csp_id, amount, withdrawal_id, wallet_balance_after, completed_at.
- `WITHDRAWAL_FAILED` — on bank failure. Payload: csp_id, amount, withdrawal_id, failure_reason, failed_at.

**No automatic retry.** Bank failure = FAILED immediately. CSP initiates a new withdrawal when ready. No queue. No retry scheduler.

**Notification routing:** Withdrawal outcomes (COMPLETED, FAILED) are CSP-visible events. RMS/projection layer must surface these in the CSP App payment view.

### 4.6 Cross-Ledger Transfer (v1.8)

**Purpose:** Enables transfer from wallet balance to security deposit pool. Used when CSP needs to top up deposit (e.g., for additional device issuance beyond initial allocation).

**Gate:** Wallet state must be ACTIVE. Transfer blocked in HOLD, FROZEN, SETTLING, CLOSED states.

**Execution:** Atomic. Wallet debit + deposit credit in a single transaction. No intermediate state where funds exist in neither ledger.

**Entry types produced:**
- Wallet ledger: `NETBOX_SECURITY_DEDUCTION` (debit)
- Deposit ledger: `SECURITY_FROM_WALLET` (credit)

Additionally, the deposit ledger gains entry type `SECURITY_PAID` for direct security deposit payments (not from wallet).

**FPV-related entries:**
- Wallet ledger: `FPV_DEDUCTION` (debit — penalty applied to wallet)
- Wallet ledger: `FPV_RELEASED` (credit — penalty reversed on exoneration)

**Invariant:** Transfer amount must be positive. Transfer amount must not exceed AVAILABLE_BALANCE (not merely WALLET_BALANCE — transfer must respect settlement reservation). Both ledger entries carry the same correlation_id for audit linkage.

### Financial Instruction Model (v2.0)

Payment OS is **reason-agnostic** for all debit instructions. It does not contain FPV-specific, carry-fee-specific, or any violation-type-specific processing logic. All financial deductions follow one generic pattern:

1. Compensation OS computes the financial instruction (amount, target_ledger, reason_code, correlation_id).
2. Payment OS receives a canonical debit instruction.
3. Payment OS executes: debit target_ledger by amount. If target = WALLET, floor ₹0, overflow to liability. If target = DEPOSIT, deduct from deposit, overflow to wallet, then liability.
4. reason_code (e.g., FPV_RECOVERY, CARRY_FEE) is recorded for audit only — it does not alter execution logic.

**Boundary:** Enforcement OS determines violation truth. Compensation OS converts that into a financial instruction. Payment OS executes the instruction. Payment OS never reads directly from Enforcement OS (INV-PAY-11).

### 4.7 Exit Settlement Logic

**Write-off satisfies custody gate:** Exit OS Tranche 2 (deposit settlement) does NOT require RETURNED status if ASSET_LIABILITY_SETTLED exists for the device. Write-off is an alternative terminal resolution. Payment OS processes ASSET_LIABILITY_SETTLED as the Tranche 2 input in lieu of normal custody confirmation.

**POST_EXIT_RECOVERABLE_DUE:** When Exit OS forces S6 (P36 cap reached) and settlement is not fully complete:
- Settled amount = whatever completed within P36 window.
- Unpaid amount = POST_EXIT_RECOVERABLE_DUE.
- Residual is always recorded immediately as POST_EXIT_RECOVERABLE_DUE, even if later written off. No silent leakage.
- This is an accounting state, not a wallet state. CSP has exited. Wallet is closed.
- Resolution options: offset against re-entry deposit, write-off per policy, or external recovery.
- EXIT_COMPLETED event carries exit_financial_status in {CLEAN, RESIDUAL_DUE, WRITTEN_OFF}.

### 4.8 Bank Account Entity (v2.1)

**Entity:** CSP_BANK_ACCOUNT. Governs the bank account to which withdrawal proceeds are transferred.

**Cardinality:** Exactly 0 or 1 ACTIVE bank account per CSP at any time. CSP with zero bank accounts cannot withdraw (withdrawal gate: NO_BANK_ACCOUNT).

**States:**

| State | Meaning |
|---|---|
| ACTIVE | Verified. Withdrawal proceeds route here. |
| INACTIVE | Deactivated by Owner, or verification failed. Cannot receive withdrawals. |

**Transition Rules:**

- NONE → ACTIVE: CSP Owner adds bank account during onboarding or post-onboarding. Verification must pass before ACTIVE.
- ACTIVE → INACTIVE: Owner deactivates. Or system deactivates on verification failure.
- INACTIVE → ACTIVE: Owner adds new account (replaces old). Verification must pass.

**Only Owner can add, change, or deactivate bank accounts.** Admin can view bank account details but cannot modify. (Constitution §3: phone number and bank account are identity — Owner only.)

**Settlement-cycle binding:** If bank account changes during an active settlement cycle (between SETTLEMENT_LOCKED and settlement execution), settlement uses the bank account that was ACTIVE at the time of SETTLEMENT_LOCKED. New bank account takes effect from the next settlement cycle. This prevents settlement proceeds from being redirected mid-cycle.

**Fields (stored):**

| Field | Type | Description |
|---|---|---|
| bank_account_id | UUID | Unique identifier |
| csp_id | UUID | Owning CSP |
| bank_name | string | Bank name (e.g., "HDFC Bank") |
| account_number_last_four | string | Last 4 digits (masked display) |
| ifsc_code | string | IFSC code for branch |
| account_holder_name | string | Must match CSP legal name |
| state | enum | ACTIVE / INACTIVE |
| verified | boolean | Verification status |
| created_at | timestamp | When added |
| updated_at | timestamp | Last state change |

**Events emitted:**

- `BANK_ACCOUNT_ADDED` — Payload: csp_id, bank_account_id, bank_name, state. Emitted when new bank account is added and verified.
- `BANK_ACCOUNT_DEACTIVATED` — Payload: csp_id, bank_account_id, reason (OWNER_DEACTIVATED / VERIFICATION_FAILED). Emitted when bank account is deactivated.

**Invariants:** See §8 — INV-PS-22 (single active), INV-PS-23 (withdrawal gate), INV-PS-24 (Owner-only), INV-PS-25 (settlement-cycle binding).

**Parameters:** None. Bank account is a stored entity, not a tunable parameter. No configurable thresholds.

---

## §5 — PARAMETERS & THRESHOLDS

### 5.1 Settlement Parameters

| Parameter | Value | Rationale |
|---|---|---|
| Settlement cadence | Twice-weekly, fixed days (P_PA_SETTLEMENT_DAYS / P197) | Builds trust. #1 friction is payment delay. |
| Execution model | Auto-credit to wallet. Manual-trigger withdrawal. | CSP agency preserved. |
| Batch time | System-defined (P_PA_BATCH_TIME / P198, default 23:00 Asia/Kolkata) | Deterministic. Non-configurable per CSP. |
| Withdrawal minimum | Rs.0 (no minimum) | Any positive balance is withdrawable. |
| Withdrawal execution | **Superseded by §4.5 (v1.9).** Withdrawal is synchronous atomic debit-execute-or-rollback. No batch evaluation. | See ASM-PAY-06. |
| Request persistence | **Superseded by §4.5 (v1.9).** Bank failure = FAILED immediately. No queued intent. No reservation at click. | Atomic: execute or fail. |
| Processing | Synchronous banking (ASM-PAY-06) | See §4.5. |
| Liability auto-adjust | 100% of incoming credit until liability = 0 | Drains liability fully before wallet available. |
| P_SETTLEMENT_RESERVE_MODE | PROVISIONAL (v1 default) | Reserve on SETTLEMENT_LOCKED only. STRICT mode for v2. |

### 5.2 Liability Parameters

| Parameter | Value | Rationale |
|---|---|---|
| Negative wallet | Disallowed. Floor = Rs.0. | Wiom is not a lender. |
| Liability ledger | Separate from wallet. Visible to CSP. | Clean separation. |
| Interest | None. Zero. | Not a lending relationship. |
| Penalty multiplier | None. 1:1 only. | No compounding. |
| Liability types | Carry fee overflow, NetBox damage/loss excess, FPV debit overflow | Exhaustive. New types = version increment. |
| Adjustment sequence | Credit -> auto-adjust -> balance -> withdrawal eligibility | Prevents race conditions. |
| Exit settlement | Deducted from deposit. If liability > deposit, write-off or POST_EXIT_RECOVERABLE_DUE. | Write-off is Wiom risk decision. |
| Ledger isolation | Cannot influence routing, bonus, or posture state. | No stacking. Pure accounting. |

### 5.3 Exit Settlement Parameters

| Parameter | Value | Rationale |
|---|---|---|
| Tranche 1 | Wallet balance (post final liability auto-adjust) | Immediate on exit. No double-netting. |
| Exit snapshot rule | After final liability auto-adjust cycle | Prevents double-deduction. |
| Tranche 2 | Deposit refund minus asset recovery liabilities. Write-off satisfies custody gate. | After custody confirmation or write-off. |
| Reconciliation | System-verified. No manual sign-off. | Deterministic. Auditable. |
| Max settlement window | P36 (absolute cap). Forced S6 at expiry. | Exit closes. Unresolved = POST_EXIT_RECOVERABLE_DUE. |

---

## §6 — WAVE ASSIGNMENT & DEPENDENCIES

### 6.2 Upstream Dependencies

| Dependency | OS | Status |
|---|---|---|
| Entitlement ledger writes | Compensation OS v1.9 | Locked |
| Posture state signals (including freeze) | Compensation OS v1.9 | Locked |
| Exit settlement trigger | Exit OS v1.7 | Locked |
| Custody confirmation / write-off | Asset Custody OS v1.3 | Locked |
| ASSET_LIABILITY_SETTLED | Asset Custody OS | On write-off |

**Note (v1.9):** All freeze signals (including Enforcement integrity freeze) route through Compensation OS posture. Payment OS does not receive any direct signal from Enforcement OS. See INV-PAY-11.

### 6.5 Upstream Obligation

Asset Custody OS must guarantee finalized custody confirmation (or write-off per BDN-ACS-01) before Payment OS can execute Tranche 2. This is a hard interface contract. Payment OS will not estimate, impute, or assume liability in absence of this signal.

---

## §7 — INTERFACE CONTRACT

### 7.1 Reads-From

| Source OS | Event (canonical) | Frequency |
|---|---|---|
| Compensation OS v1.9 | SETTLEMENT_LOCKED | Per settlement cycle |
| Compensation OS v1.9 | SETTLEMENT_CORRECTION_ISSUED | On correction |
| Compensation OS v1.9 | COMP_POSTURE_CHANGED | On posture change (includes freeze/unfreeze from Enforcement routed through Compensation) |
| Compensation OS v1.9 | COMP_INTERVENTION_SUPPORT_CREATED | On intervention |
| Asset Custody OS | CUSTODY_STATE_CHANGED | On device state change |
| Asset Custody OS | CUSTODY_CARRY_FEE_ACCRUED | Daily accrual |
| Asset Custody OS | CUSTODY_CONDITION_CLASSIFIED | On event |
| Asset Custody OS | ASSET_LIABILITY_SETTLED | On write-off |
| Exit OS v1.7 | EXIT_TRIGGER_TRANCHE_1 | On S5 entry |
| Exit OS v1.7 | EXIT_TRIGGER_TRANCHE_2 | On custody confirmation or write-off |

**Consumed event handler summary:**
- SETTLEMENT_LOCKED → reserve amount, credit wallet, auto-adjust liability (§4.4 Settlement Atomicity)
- SETTLEMENT_CORRECTION_ISSUED → forward-effective correction entry in wallet ledger. correction_ref links to original. Subject to liability auto-adjust.
- COMP_POSTURE_CHANGED → wallet state transition per §4.1 mapping table (§4.2)
- COMP_INTERVENTION_SUPPORT_CREATED → wallet credit. Treated as standard Compensation credit. Subject to liability auto-adjust.
- CUSTODY_STATE_CHANGED → deposit ledger entry per §7.2 entry types
- CUSTODY_CARRY_FEE_ACCRUED → wallet debit (floor ₹0), overflow to liability
- CUSTODY_CONDITION_CLASSIFIED → deposit ledger debit (damage/loss claim)
- ASSET_LIABILITY_SETTLED → deposit forfeiture + residual to liability (§7.2)
- EXIT_TRIGGER_TRANCHE_1 → wallet state → SETTLING, Tranche 1 payout (§4.2, §4.7)
- EXIT_TRIGGER_TRANCHE_2 → deposit reconciliation (§4.7)

### 7.2 Writes-To

**WITHDRAWAL_COMPLETED:**
- Authoritative emitter: Payment Service (PS). Event class: FACT. Entity scope: csp. Partition key: csp_id.
- Payload: csp_id, amount, withdrawal_id, wallet_balance_after, completed_at.

**WITHDRAWAL_FAILED:**
- Authoritative emitter: Payment Service (PS). Event class: FACT. Entity scope: csp. Partition key: csp_id.
- Payload: csp_id, amount, withdrawal_id, failure_reason, failed_at.

**EXIT_COMPLETED:**
- Authoritative emitter: Payment Service (PS). Event class: FACT. Entity scope: csp. Partition key: csp_id.
- Payload: csp_id, exit_financial_status (Enum: CLEAN, RESIDUAL_DUE, WRITTEN_OFF), settled_amount, residual_amount, completed_at.

**DEPOSIT_BALANCE_UPDATED:**
- Authoritative emitter: Payment Service (PS). Event class: FACT. Entity scope: csp. Partition key: csp_id.
- Emitted for every deposit ledger entry — credit or debit — within the same event-handling transaction.

| entry_type | Trigger | Amount Direction | Cash Moves? |
|---|---|---|---|
| INITIAL_DEPOSIT | CSP onboarding (Rs.20,000) | Establishes pool | Already collected |
| DEVICE_ISSUED | NetBox issued beyond initial 75 | +Rs.200 added | Already collected |
| DEVICE_RETURN_CREDIT | CUSTODY_STATE_CHANGED -> RETURNED + FUNCTIONAL | +Rs.200 credit | PENDING_SETTLEMENT — paid in next settlement cycle. During exit: Final Settlement. |
| DAMAGE_CLAIM | CUSTODY_CONDITION_CLASSIFIED -> DAMAGED | -claim amount | PENDING_SETTLEMENT — deducted in Final Settlement |
| LOSS_RECOVERY | CUSTODY_CONDITION_CLASSIFIED -> LOST | -full recovery | PENDING_SETTLEMENT — deducted in Final Settlement |
| SECURITY_PAID | Direct security deposit payment (not from wallet) | +deposit amount added | Already collected |
| SECURITY_FROM_WALLET | Cross-ledger transfer from wallet (§4.6) | +deposit amount added | Internal transfer — no external cash |
| DEPOSIT_FORFEITURE | ASSET_LIABILITY_SETTLED (device written off) | -forfeited amount | Deposit applied toward write-off liability. Remainder = residual liability or write-off. |
| SETTLEMENT_RELEASE | EXIT_TRIGGER_TRANCHE_2 | Net balance released | Cash moves — F&F only |

**Payload fields:** csp_id, entry_type, amount (paise), netbox_id (conditional), condition_ref (conditional), current_ledger_balance, credited_balance, claimed_balance, cash_status (PENDING_SETTLEMENT / SETTLED), devices_issued, devices_returned, devices_pending, entry_sequence (monotonic), correction_ref (conditional), updated_at.

**ASSET_LIABILITY_SETTLED consumption:**
- Consumed when device is written off. Payload: device_id, csp_id, total_liability, deposit_applied, residual.
- Deposit forfeiture: reduce deposit balance. Emit DEPOSIT_BALANCE_UPDATED.
- If residual > 0: record as recoverable liability or write-off per policy.
- Carry fee accrual stops — ACS already stopped at write-off.

**Architectural principle (three-layer separation):**
- Asset Custody OS: device state (RETURNED, DAMAGED, LOST, WRITTEN_OFF)
- Compensation OS: earning credits ledger
- Payment OS: deposit ledger + cash movement at settlement

NetBox settlement is never triggered by Asset Custody OS. ACS informs PS of device state. PS decides when and how cash moves.

**BANK_ACCOUNT_ADDED:**
- Authoritative emitter: Payment Service (PS). Event class: FACT. Entity scope: csp. Partition key: csp_id.
- Payload: csp_id, bank_account_id, bank_name, state.

**BANK_ACCOUNT_DEACTIVATED:**
- Authoritative emitter: Payment Service (PS). Event class: FACT. Entity scope: csp. Partition key: csp_id.
- Payload: csp_id, bank_account_id, reason (OWNER_DEACTIVATED / VERIFICATION_FAILED).

### 7.3 Write-Back Prohibition

Payment OS never writes to:
- Compensation OS (no entitlement modification)
- Quality OS (no SLA state influence)
- Enforcement OS (no enforcement trigger)
- Demand & Allocation OS (no routing influence)

---

## §8 — INVARIANTS

| Code | Name | Rule |
|---|---|---|
| **INV-PAY-01** | Ledger Reconciliation | Entitlement total - wallet total - liability total = zero. Verified by daily reconciliation task (P_PA_RECONCILIATION_SCHEDULE / P199, default daily 02:00 Asia/Kolkata). Violations logged to reconciliation_violations table (csp_id, expected_value, actual_value, delta, detected_at). Non-zero delta = system bug, triggers investigation. |
| **INV-PAY-02** | Non-Negative Wallet | Wallet balance >= 0 at all times. |
| **INV-PAY-03** | Freeze Blocks Withdrawal Only | Does not block credit accrual or liability auto-adjustment. |
| **INV-PAY-04** | Settlement Immutability | Completed settlements cannot be reversed, modified, or clawed back. |
| **INV-PAY-05** | No Discretionary Mutation | Every mutation references a source signal. No manual entries. |
| **INV-PAY-06** | Liability Transparency | CSP sees liability balance, type breakdown, and auto-adjustment in real time. |
| **INV-PAY-07** | No Interest or Penalty Multiplier | Liability at face value only. |
| **INV-PAY-08** | No Routing Dependency | Wallet state, settlement, withdrawal have zero routing dependency. |
| **INV-PAY-09** | Forward-Effective Only | All parameter changes apply to future periods only. |
| **INV-PAY-10** | Exit Settlement Atomicity | Per-CSP atomicity. Each CSP independent. |
| **INV-PAY-11** | Posture State Authority | Wallet state exclusively follows Compensation posture via COMP_POSTURE_CHANGED. No other OS writes wallet state directly. All freeze signals (including Enforcement integrity freeze) route through Compensation OS posture before reaching Payment OS. Payment OS does not consume any event from Enforcement OS. |
| **INV-PS-08** | Deposit Event Completeness | PS must emit DEPOSIT_BALANCE_UPDATED for every deposit ledger entry within the same event-handling transaction. No deposit mutation without canonical event. |
| **INV-PS-09** | Deposit Cash Status | cash_status = PENDING_SETTLEMENT on DEVICE_RETURN_CREDIT during active tenure. SETTLED only when payout executed. PS must not release deposit cash outside settlement cycle mechanism. |
| **INV-PS-10** | Initial Deposit Recording | Initial deposit (Rs.20,000) recorded as INITIAL_DEPOSIT. Subsequent devices as DEVICE_ISSUED. These establish the pool — no cash movement triggered. |
| **INV-PS-11** | No Combined Wallet State | CS earnings ledger and PS deposit ledger are two distinct ledgers. Engineering must not create any aggregated store merging them. RMS renders both independently. |
| **INV-PS-12** | Settlement Reservation Atomicity | Reservation of settlement amount must be atomic with SETTLEMENT_LOCKED consumption. No window between lock and reservation where withdrawal could drain reserved funds. |
| **INV-PS-13** | No Retroactive Clawback | Payment OS never recovers previously withdrawn funds. Adjustments apply as forward-effective liability. |
| **INV-PS-14** | Settlement Decomposability | Every settlement amount must be fully explainable as sum of immutable, event-linked line items. SETTLEMENT_LOCKED must carry structured line-item array. Post-lock changes produce new adjustment line items. Settlement is reconstructible from Event Log. |
| **INV-PS-15** | Exit Does Not Block On Accounting | S6 fires at P36 regardless of settlement completion. Unresolved amounts become POST_EXIT_RECOVERABLE_DUE. |
| **INV-PS-16** | Fixed Withdrawal Days | Withdrawals are allowed only on system-defined fixed days per week (P_PA_WITHDRAWAL_DAYS / P175). Outside these days, withdrawal requests are rejected. No exceptions. No override path. Aligns with cycle-bound system philosophy. Predictable payout cycles. Clean reconciliation. |
| **INV-PS-17** | Withdrawal Atomic Execution | Every withdrawal is an atomic debit-execute-or-rollback operation. No intermediate INITIATED state. Bank success → COMPLETED (wallet debited). Bank failure → FAILED (wallet unchanged). See ASM-PAY-06. |
| **INV-PS-19** | Cross-Ledger Transfer Atomicity | Wallet-to-deposit transfer (§4.6) must execute as a single atomic transaction. No intermediate state where funds exist in neither ledger or both ledgers simultaneously. Both entries share correlation_id. |
| **INV-PS-20** | Cross-Ledger Transfer Gate | Cross-ledger transfer is permitted only when wallet state = ACTIVE AND transfer amount ≤ AVAILABLE_BALANCE. Blocked in HOLD, FROZEN, SETTLING, CLOSED. No override path. Transfer must respect settlement reservation. |
| **INV-PS-21** | Withdrawal Event Completeness | Every withdrawal outcome must emit its corresponding canonical event (WITHDRAWAL_COMPLETED or WITHDRAWAL_FAILED). No silent outcomes. Event emission is atomic with the transaction. |
| **INV-PS-22** | Single Active Bank Account | At most 1 ACTIVE bank account per CSP at any time. Adding a new account deactivates the previous one. |
| **INV-PS-23** | Withdrawal Requires Bank Account | Withdrawal gate requires exactly 1 ACTIVE bank account. No bank account = NO_BANK_ACCOUNT rejection. |
| **INV-PS-24** | Owner-Only Bank Modification | Only CSP Owner can add, change, or deactivate bank accounts. Admin can view only. Server-enforced, not app-side. |
| **INV-PS-25** | Settlement-Cycle Bank Binding | Settlement uses the bank account that was ACTIVE at SETTLEMENT_LOCKED time. Mid-cycle changes take effect next cycle. |

---

## §9 — TRADE-OFFS

| Code | Trade-Off | Chosen | Why Acceptable |
|---|---|---|---|
| TRD-PAY-01 | Twice-Weekly vs Real-Time Settlement | Twice-weekly fixed days | Predictability > speed. Transformative vs industry 30-45 day standard. |
| TRD-PAY-02 | Non-Negative Wallet vs Payable Ledger | Non-negative wallet + liability ledger | No credit risk. Not a lender. |
| TRD-PAY-03 | Full Visibility vs Summarized View | Full real-time line-item visibility | Anxiety comes from surprise, not truth. |
| TRD-PAY-04 | Auto-Adjust vs Terminal-Only Liability | Auto-adjust against incoming credits | Transparent drain is trust. Surprise dump is betrayal. |
| TRD-PAY-05 | Freeze Withdrawal Only vs Freeze All | Freeze blocks withdrawal, not accrual | Entitlement is earned. Freezing accrual = keeping earned money. |
| TRD-PAY-06 | Auto-Credit + Manual-Withdraw vs Full Auto | Auto-credit wallet, manual bank withdrawal | CSP agency. Familiar UX. |
| TRD-PAY-07 | Fixed withdrawal days vs anytime withdrawal | Fixed days (P_PA_WITHDRAWAL_DAYS / P175) | System predictability > CSP flexibility. Aligns with cycle-bound philosophy. Reduces reconciliation complexity, prevents race conditions with settlement, enables batch payout processing. Days configurable — can add more later via parameter change. |
| TRD-PAY-08 | Per-day cap vs unlimited on open days | Per-day cap (P_PA_MAX_WITHDRAWALS_PER_DAY / P176 = 1) | Reduces transaction volume. Simplifies reconciliation. Forces CSP to decide withdrawal amount upfront. Can be relaxed later (increase cap) — loosening is a gift. |

---

## §10 — STRUCTURAL ASSUMPTIONS

| Code | Assumption | Detail |
|---|---|---|
| ASM-PAY-01 | Banking Infrastructure | UPI/NEFT/IMPS available for synchronous execution (ASM-PAY-06). Bank failure = withdrawal FAILED. No queue. No automatic retry. |
| ASM-PAY-02 | Entitlement Completeness | Compensation OS writes all entries before batch. Delayed entries roll to next cycle. |
| ASM-PAY-03 | Single Wallet Per CSP | One wallet per entity. No sub-wallets. |
| ASM-PAY-04 | INR Only | All transactions in Indian Rupees. |
| ASM-PAY-05 | Deposit Is Collateral | Outside wallet. Not withdrawable. Used only for exit settlement or asset recovery. |
| ASM-PAY-06 | Synchronous Atomic Withdrawal | **(Constitutional — hard model constraint.)** (1) PS owns withdrawal transaction atomically. (2) No external async wait exists inside withdrawal lifecycle. (3) If bank call cannot complete within transaction boundary, withdrawal FAILS — not queues. (4) No money leaves AVAILABLE_BALANCE unless bank execution succeeds in same atomic operation. (5) Any move to async banking invalidates this model and requires OS amendment before implementation. Withdrawal has no reservation state under this model — execute and debit together, or fail with no balance mutation. |

---

## §11 — FEEDBACK LOOPS

### Payment OS Participates In

| Loop | Payment OS Role |
|---|---|
| LOOP-SYS-03 | Executes cash consequence of posture changes. Blocks/releases withdrawal. |
| LOOP-SYS-04 | Executes exit settlement tranches. Signals financial closure to Exit OS. Forced closure at P36 with POST_EXIT_RECOVERABLE_DUE. |
| LOOP-FPV-01 | Executes financial consequence of integrity violations via Compensation-issued debit instructions. Reason-agnostic execution. |

### Does NOT Participate In

| Loop | Why Not |
|---|---|
| LOOP-SYS-01 | No quality signal interface. |
| LOOP-SYS-02 | No routing interface. |

---

## §12 — FAILURE MODES & ROLLBACK

| Code | Failure | Response |
|---|---|---|
| FM-PAY-01 | Settlement Batch Failure | Idempotent retry. Unique reference IDs. Failed CSPs queue. |
| FM-PAY-02 | Entitlement Desync | Halt settlements for affected CSP. Diagnostic reconciliation. Forward-effective correction. |
| FM-PAY-03 | Banking Rail Failure | Withdrawal FAILED immediately. CSP may initiate new withdrawal. No automatic retry. No queue. |
| FM-PAY-04 | Incorrect Freeze | On unfreeze, withdrawal immediate. Priority settlement if window missed. |
| FM-PAY-05 | Exit — Asset Unresolved | Tranche 1 executes. Tranche 2 waits for custody or write-off. No estimation. At P36: forced S6, unresolved = POST_EXIT_RECOVERABLE_DUE. |
| FM-PAY-06 | Withdrawal on non-withdrawal day | WITHDRAWAL_WINDOW_CLOSED. Return 422 with next_withdrawal_day in response payload. No state change. CSP waits for next withdrawal day. |
| FM-PAY-07 | Withdrawal daily limit exceeded | WITHDRAWAL_DAILY_LIMIT_REACHED. Return 422 with remaining_count = 0. No state change. CSP waits for next withdrawal day. |
| FM-PAY-08 | Settlement batch not completed when withdrawal window opens | WITHDRAWAL_DELAYED_BY_SETTLEMENT. Return 422 with reason. CSP retries after settlement completes. No queue. No persistent wait. Does not consume daily withdrawal count. LOG_WITHDRAWAL_DELAYED_BY_SETTLEMENT. |

### Rollback Protocol

- No settlement transaction is ever reversed
- Errors corrected via forward-effective entries
- Rollback = new forward entry, not deletion
- All corrections carry audit trail referencing the error
- Correction entries must include correction_ref referencing original entry_sequence

---

## §13 — VERSION HISTORY & CHANGE LOG

| Version | Date | Key Changes |
|---|---|---|
| v1.0 | Feb 2026 | Initial draft. Twice-weekly, non-negative wallet, liability auto-adjust, full visibility. |
| v1.1 | Feb 2026 | Removed estimation in FM-PAY-05. Settlement execution model. Asset Recovery upstream obligation. |
| v1.2 | Feb 2026 | Withdrawal at batch time. Liability sequence locked. Exit snapshot order. Freeze re-validation. Atomicity clarified. |
| v1.3 | Feb 2026 | Request persistence: invalidated on freeze. Liability ledger isolation. |
| v1.4 | Feb 2026 | No balance reservation at click. LOCKED. |
| v1.5 | March 2026 | DEPOSIT_BALANCE_UPDATED event added. INV-PS-08/09/10 (deposit lifecycle). INV-PS-11 (no combined wallet). correction_ref field. PENDING_SETTLEMENT replaces LEDGER_ONLY. Settlement cycle pays DEVICE_RETURN_CREDIT. Three-layer separation confirmed (ACS/CS/PS). |
| v1.6 | March 19, 2026 | Amendment: (1) Three-balance model per BDN-PA-01 — WALLET_BALANCE, RESERVED_FOR_SETTLEMENT, AVAILABLE_BALANCE. Withdrawal gate. P_SETTLEMENT_RESERVE_MODE. INV-PS-12/13. (2) Line-item ledger invariant per BDN-PA-02 — INV-PS-14. (3) ASSET_LIABILITY_SETTLED consumption per BDN-ACS-01 — write-off satisfies custody gate. (4) POST_EXIT_RECOVERABLE_DUE per BDN-EX-05 — forced S6 at P36, exit does not block on accounting. INV-PS-15. |
| v1.7 | March 21, 2026 | Amendment: Fixed withdrawal days (INV-PS-16). Withdrawal window rules + settlement ordering. 2 new parameters (P175 P_PA_WITHDRAWAL_DAYS, P176 P_PA_MAX_WITHDRAWALS_PER_DAY). 3 new failure modes (FM-PAY-06/07/08). 2 new trade-offs (TRD-PAY-07/08). |
| v1.8 | March 23, 2026 | Amendment: (1) Withdrawal lifecycle §4.5 — three-state model (INITIATED/COMPLETED/FAILED), amount reservation, P192 timeout, 3 new events (WITHDRAWAL_INITIATED, WITHDRAWAL_COMPLETED, WITHDRAWAL_FAILED). (2) Cross-ledger transfer §4.6 — wallet-to-deposit atomic transfer, ACTIVE gate, new entry types (deposit: SECURITY_PAID, SECURITY_FROM_WALLET; wallet: NETBOX_SECURITY_DEDUCTION, FPV_DEDUCTION, FPV_RELEASED). (3) INV-PS-17 through INV-PS-21. +1 parameter (P192 PA_WITHDRAWAL_TIMEOUT). |
| v1.9 | April 5, 2026 | **Reconciliation amendment (30 findings resolved).** (1) Withdrawal model: atomic debit-execute-or-rollback replacing three-state lifecycle. ASM-PAY-06 constitutional assumption (synchronous banking). WITHDRAWAL_INITIATED event and P192 timeout removed. INV-PS-17 rewritten. INV-PS-18 superseded. (2) Wallet mutation priority order: liability > settlement > carry fee/FPV > withdrawal > transfer. Per-event at execution time. (3) Freeze ownership: single writer (Compensation posture). Enforcement removed as direct dependency. INV-PAY-11 strengthened. §7.1 uses canonical event names. §6.2 Enforcement dependency removed. (4) State machine: EXIT_FNF replaced with SETTLING (§4.4). FROZEN exit rule rewritten — follows §4.1 posture mapping. SETTLING→CLOSED trigger = EXIT_COMPLETED. (5) Settlement: documented as atomic per-CSP credit, no state machine. (6) Exit OS: updated to Locked v1.7 with explicit tranche triggers. Settlement completes before Tranche 1. P36 owns custody timeout. (7) Queue/retry: removed. FM-PAY-03 and FM-PAY-08 rewritten — no queue, no automatic retry, CSP retries manually. (8) INV-PAY-01: daily reconciliation task, violations logged to DB. (9) Cross-ledger transfer gate: AVAILABLE_BALANCE (not WALLET_BALANCE). INV-PS-20 updated. (10) FPV handling: follows recovery_source from Enforcement payload. (11) Event naming: DEVICE_WRITE_OFF_CONFIRMED standardized to ASSET_LIABILITY_SETTLED. (12) §7.2 Writes-To: WITHDRAWAL_COMPLETED, WITHDRAWAL_FAILED, EXIT_COMPLETED added. (13) Appendix B: integrity freeze corrected (Hold→Freeze), FPV rows added. (14) Parameters: P193 (settlement days), P194 (batch time) assigned. §5.1 stale rows annotated. |
| v2.0 | April 5, 2026 | **Agent re-run amendment (16 findings resolved).** (1) FPV phantom contract resolved: Payment OS is reason-agnostic. FPV recovery instructions route through Compensation OS as canonical debit instructions. Payment OS executes generic debit pattern with reason_code for audit only — no FPV-specific logic. §4.6 Financial Instruction Model added. (2) Consumed event handlers: COMP_INTERVENTION_SUPPORT_CREATED → wallet credit with auto-adjust. SETTLEMENT_CORRECTION_ISSUED → forward-effective correction entry. Handler summary added to §7.1. (3) EXIT_TRIGGER_OFFBOARD_EXTEND removed from §7.1 — Payment OS does not need timer extension signal. (4) SETTLING trigger named: EXIT_TRIGGER_TRANCHE_1 in §4.2 with precedence rule (current operation completes first, settlement completes before Tranche 1). (5) Posture during SETTLING: received and recorded for audit, does not alter wallet state or interrupt exit. (6) Settlement-withdrawal ordering: no timing separation assumed, withdrawal evaluated after settlement completes per priority table. (7) §2.1 item 7 corrected: removed Enforcement reference. (8) IST → Asia/Kolkata. (9) INV-PAY-01: P195 parameter for reconciliation schedule. (10) Priority table: credit vs debit scope clarification. (11) Appendix B: FPV sources corrected to Compensation OS. (12) LOOP-FPV-01 updated for reason-agnostic execution. (13) Bank call timeout deferred to build spec per ASM-PAY-06. |
| v2.0.1 | April 5, 2026 | **Consolidated reconciliation cleanup (6 mechanical fixes from dual-run audit).** (1) CF-02: §5.2 liability types updated — added FPV debit overflow. List now exhaustive. (2) CF-04: INV-PS-18 superseded placeholder removed. (3) CF-05: §4.4 "Committed" badge replaced with "Strict" to match P_SETTLEMENT_RESERVE_MODE. (4) CF-06: §6.2 and §7.1 Compensation OS version updated to v1.9. (5) CF-07: §7.2 SETTLEMENT_RELEASE trigger corrected to EXIT_TRIGGER_TRANCHE_2 (was EXIT_TRIGGER_SETTLEMENT). (6) CF-08: INV-PS-08 "processing cycle" replaced with "same event-handling transaction." Two S2 findings remain deferred to Cross-OS audit: CF-01 (FPV debit event contract) and CF-03 (ESR WITHDRAWAL_INITIATED/P192 cleanup). |
| v2.1 | April 6, 2026 | **Merge + Bank Account + Entry Type Canonicalization.** Merges v2.0.1 + Amendment v2.0.2 + new §4.8. (1) §4.4 Wallet Ledger Entry Types table: 10 canonical entry types. Authoritative enum for all downstream artifacts. (2) §7.2 DEPOSIT_FORFEITURE: new deposit entry type for device write-off forfeiture (ASSET_LIABILITY_SETTLED). Not mapped to LOSS_RECOVERY. (3) Parameter ID collision fix: P193→P197, P194→P198, P195→P199 (DAS owns P193-P196 per SPR §13e). (4) §4.8 Bank Account Entity: CSP_BANK_ACCOUNT with ACTIVE/INACTIVE states, Owner-only modification, settlement-cycle binding (INV-PS-25), withdrawal gate (INV-PS-23). Events: BANK_ACCOUNT_ADDED, BANK_ACCOUNT_DEACTIVATED. 4 new invariants (INV-PS-22 through INV-PS-25). (5) §4.4 Withdrawal Window table: added bank account gate condition + NO_BANK_ACCOUNT row. (6) §4.5 Execution steps: bank account check added as step 1. (7) Cross-OS dependencies: v2.1 row added. |

### Cross-OS Version Dependencies

| This OS Version | Requires |
|---|---|
| Payment & Settlement OS v2.0 | Compensation OS >= v1.9 (FPV financial instruction routing) |
| Payment & Settlement OS v2.0 | Exit OS >= v1.7 |
| Payment & Settlement OS v2.0 | Asset Custody OS >= v1.3 (custody signal, ASSET_LIABILITY_SETTLED for write-off) |
| Payment & Settlement OS v2.1 | Same as v2.0. No new cross-OS dependencies. §4.8 Bank Account is internal to Payment OS. |

**Note (v1.9):** Enforcement & FPV OS is no longer a direct dependency. All enforcement signals route through Compensation OS posture (INV-PAY-11).

---

## APPENDIX A — CSP Dashboard: Payment View

### Level 1 — Overview (Always Visible)

| Field | Display |
|---|---|
| Wallet Balance | Current total balance |
| Available Balance | Withdrawable amount |
| Reserved for Settlement | Earmarked amount (with badge) |
| Pending Liability | Total outstanding liability |
| Deposit Pool Balance | Current deposit ledger balance |
| Next Settlement Date | Day + time |
| Last Settlement Amount | Amount with date |

### Level 2 — Drill-Down (On Tap)

| Field | Detail |
|---|---|
| Liability Line Items | Carry fee, NetBox damage, etc. with dates |
| Auto-Adjustment History | Per-cycle adjustments |
| Settlement History | Last N settlements with amounts and bank status |
| Entitlement Credits | Per-recharge and bonus credits with timestamps |
| Deposit Ledger | Initial deposit, device issuances, return credits, claims, running balance |

---

## APPENDIX B — Economic Application Matrix

| Event | Source | Wallet | Liability | Deposit |
|---|---|---|---|---|
| Recharge base payout | Compensation OS | Credit | — | — |
| Bonus credit | Compensation OS | Credit | — | — |
| Carry fee (idle NetBox) | Asset Custody OS | Debit (floor Rs.0) | Overflow -> Liability | — |
| NetBox loss | Asset Custody OS | — | — | Deposit first; excess -> Liability |
| NetBox damage | Asset Custody OS | — | — | Deposit first; excess -> Liability |
| Device write-off | Asset Custody OS (ASSET_LIABILITY_SETTLED) | — | Residual -> Liability | Deposit forfeited toward liability |
| Integrity freeze | Compensation OS (posture = PAYOUT_FROZEN) | Freeze (withdrawal blocked) | — | — |
| FPV penalty (non-device) | Compensation OS (debit instruction, target = WALLET) | Debit (floor Rs.0) | Overflow -> Liability | — |
| FPV penalty (device) | Compensation OS (debit instruction, target = DEPOSIT) | — | Overflow -> Liability | Deposit first; excess -> Wallet -> Liability |
| FPV exoneration | Compensation OS | Credit (FPV_RELEASED) | — | — |
| Exit — Tranche 1 | Exit OS | Full withdrawal (post auto-adjust) | — | — |
| Exit — Tranche 2 | Exit OS + Asset Custody | — | Deducted from deposit | Refund remainder |
| Forced S6 — unresolved | Exit OS (P36 cap) | — | POST_EXIT_RECOVERABLE_DUE | — |
| Liability auto-adjust | Payment OS (internal) | Debit (from credits) | Reduce | — |

---

*End of Payment & Settlement OS v2.1 — LOCKED*
*Money is structural, not motivational.*
