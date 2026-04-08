# WIOM CSP SYSTEM
# PAYMENT & SETTLEMENT OS
## Version 3.4 — LOCKED

---

## §1 — OBJECTIVE

The Payment & Settlement OS executes immediate wallet mutations from upstream credit/debit events and manages withdrawal to CSP bank accounts.
It enforces release gating (freeze), executes deterministic exit settlement in tranches, and reconciles asset and enforcement impacts as finalized upstream signals.
It does not compute entitlement, interpret SLA state, or determine eligibility.

**One-line lock:** Payment OS moves money. It does not decide money.

---

## §2 — SCOPE & BOUNDARY

### 2.1 What This OS Does

1. Executes immediate wallet credit from Compensation OS per-event signals (COMP_CONNECTION_CREDIT_ISSUED — sole canonical credit ingress)
2. Executes wallet debit from authorized asset/carry fee signals
3. Maintains liability ledger for deductions exceeding wallet balance
4. Auto-adjusts liability against incoming wallet credits (non-negative wallet enforced)
5. Executes withdrawal to CSP bank account with single-balance model and withdrawal gate
6. Enforces freeze/hold from Compensation posture state
7. Reconciles entitlement ledger <-> wallet ledger (zero-divergence)
8. Executes exit settlement in deterministic tranches
9. Manages deposit ledger (initial deposit, device issuance, return credits, damage/loss claims)
10. Processes asset write-off liability (ASSET_LIABILITY_SETTLED from ACS)
11. Manages POST_EXIT_RECOVERABLE_DUE for forced S6 closures
12. Maintains immutable audit trail
13. Manages CSP bank account entity (add, verify, deactivate) for withdrawal routing

### 2.2 What This OS Does NOT Do

- Compute entitlement (Compensation OS)
- Interpret SLA state (Quality OS)
- Determine bonus eligibility or tier (Compensation OS)
- Alter rate card values (Compensation OS)
- Decide routing state (Demand & Allocation OS)
- Execute collections against CSP (not a collections engine)
- Apply discretionary corrections, rounding, or adjustments
- Write back to Compensation OS
- Accumulate credits into batches — every credit is processed immediately on receipt

### 2.3 Boundary Invariants

- May only mutate wallet ledger, liability ledger, and deposit ledger
- May not delay entitlement computation upstream
- May freeze wallet only when posture state requires it
- Must reconcile exactly to entitlement ledger — no rounding discretion

---

## §3 — PRIMITIVES IMPLEMENTED

| Primitive | How This OS Implements It |
|---|---|
| P4 — Risk Centralization | CSP bears no payment timing risk. Credits are immediate. No CSP waits for a batch. |
| P6 — Pattern-Based Enforcement | Freeze responds to posture state (pattern-derived), not single events. No manual wallet freeze. |
| P8 — Role-Appropriate Visibility | Wallet, liability, deposit visible in real time. Non-gameable. |
| E1 — No Retroactive Changes | Credited transactions are immutable. No clawback. No retroactive recovery of withdrawn funds. |
| E2 — No Discretionary Deductions | All deductions system-defined, versioned, deterministic. |
| E3 — No Invisible Starvation | Liability auto-adjustment visible in real time. Deposit ledger visible. |
| F1 — Income Predictability | Immediate credits. Fixed withdrawal days. Deterministic rules. CSP can model cash flow. |
| F4 — Transparency | Every mutation has line-item traceability. Zero divergence. Every credit is event-linked. |

---

## §4 — STATES & TRANSITIONS

### 4.1 Wallet States

**Compensation-posture-driven states** (wallet follows Compensation posture exclusively):

| Wallet State | Compensation Posture | Wallet Behavior |
|---|---|---|
| ACTIVE | FULL or BONUS_SUSPENDED | Credits flow. Withdrawals open. Liability auto-adjusts. |
| HOLD | FINANCIAL_HOLD | Credits flow. Withdrawals blocked. Liability auto-adjusts. |
| FROZEN | PAYOUT_FROZEN | Credits flow (accrual continues). Withdrawals blocked. |

**Exit-driven states** (entered by Exit OS events, not Compensation posture):

| Wallet State | Trigger | Wallet Behavior |
|---|---|---|
| SETTLING | EXIT_TRIGGER_TRANCHE_1 from Exit OS | Final settlement sequence. Tranche logic applies. Posture changes recorded for audit but do not alter wallet state. |
| CLOSED | EXIT_COMPLETED emission | All balances resolved. Ledger archived. Terminal. |

Compensation OS does emit COMP_STATE_SETTLED on exit, but SETTLING and CLOSED are entered by Exit OS events, not by posture change. The distinction: normal wallet states mirror Compensation posture. Exit states override that mechanism entirely.

### 4.2 State Transition Rules

- Wallet state exclusively follows Compensation posture state — Payment OS never independently changes wallet state. All freeze signals (including Enforcement integrity freeze) route through Compensation OS posture before reaching Payment OS.
- ACTIVE -> HOLD: Immediate on posture state change to FINANCIAL_HOLD
- HOLD -> ACTIVE: Immediate on posture state change to FULL or BONUS_SUSPENDED
- ACTIVE/HOLD -> FROZEN: Immediate on posture state change to PAYOUT_FROZEN
- FROZEN -> state per §4.1 mapping for the new posture: If posture changes to FULL or BONUS_SUSPENDED → wallet ACTIVE. If posture changes to FINANCIAL_HOLD → wallet HOLD.
- Any state -> SETTLING: On EXIT_TRIGGER_TRANCHE_1 from Exit OS. If wallet is mid-operation when EXIT_TRIGGER_TRANCHE_1 arrives, current operation completes first.
- SETTLING -> CLOSED: On EXIT_COMPLETED emission (final tranche completion + reconciliation verification, OR P36 forced closure)
- Posture changes received while wallet is in SETTLING are recorded for audit but do not alter wallet state or interrupt in-progress exit execution. SETTLING is irreversible — only EXIT_COMPLETED transitions to CLOSED.

### 4.3 Key Principle

Freeze blocks withdrawal, not accrual. When wallet is FROZEN: Compensation OS continues emitting per-event credits via COMP_CONNECTION_CREDIT_ISSUED. Payment OS continues crediting wallet immediately. Wallet balance accumulates. Withdrawal is blocked. Liability auto-adjustment continues. When freeze lifts, CSP has accumulated balance available immediately.

### 4.4 Balance Model

Payment OS maintains one balance per CSP wallet:

| Balance | Definition | Mutability |
|---|---|---|
| **WALLET_BALANCE** | Total ledger balance (all credits minus all debits historically) | Updated on every wallet mutation |

**Withdrawal gate:**
- withdrawal_amount <= WALLET_BALANCE. If not -> REJECT.

### Withdrawal Window (v1.7)

**Rule:** Withdrawals are permitted only on days listed in P_PA_WITHDRAWAL_DAYS (P175). On all other days, the withdraw command returns WITHDRAWAL_WINDOW_CLOSED.

**Window behavior:**

| Condition | System response |
|---|---|
| Today is a withdrawal day AND wallet state = ACTIVE AND active bank account exists | Withdrawal allowed (subject to WALLET_BALANCE gate) |
| Today is NOT a withdrawal day | WITHDRAWAL_WINDOW_CLOSED. Return 422 + reason. |
| Today is a withdrawal day AND wallet state = HOLD/FROZEN/SETTLING | Withdrawal blocked by wallet state (existing rules apply). |
| Today is a withdrawal day AND wallet state = ACTIVE AND no active bank account | NO_BANK_ACCOUNT. Return 422 + reason. (INV-PS-23) |

**Per-day cap:** Maximum P_PA_MAX_WITHDRAWALS_PER_DAY (P176) withdrawals per CSP per withdrawal day.

**Withdrawal gate timing (v3.0 — mandatory):** Withdrawal eligibility is evaluated after all higher-priority debits (liability auto-adjust, carry fee, FPV) are applied. CSP's withdrawable amount is WALLET_BALANCE after priority resolution, not before.

**CSP visibility:** CSP App must show: which days are withdrawal days, whether today is a withdrawal day, remaining withdrawals today, next withdrawal day if today is not one.

### Wallet Mutation Priority Order (v3.0)

When multiple flows compete for WALLET_BALANCE, the following total order applies. Priority is enforced **per-event at execution time** — each wallet mutation checks whether a higher-priority claim exists before executing. This is not a batch-wide ordering rule.

| Priority | Flow | Rationale |
|---|---|---|
| 1 (highest) | Liability auto-adjust | System obligation. §5.2: "100% of incoming credit until liability = 0." |
| 2 | Carry fee / FPV deduction | System-imposed debits. |
| 3 | Withdrawal | CSP-initiated, real-time. |
| 4 (lowest) | Cross-ledger transfer | CSP-initiated, voluntary. |

**Principle:** System obligations before CSP choices. Mandatory before voluntary.

**Transitive consistency:** This is a complete, non-cyclic total order. For any pair of flows, the higher-priority flow takes precedence.

**Scope clarification:** This priority order governs competing **debit** claims on WALLET_BALANCE. Incoming credits (including FPV_RELEASED reversals) are not subject to debit priority — they are applied to WALLET_BALANCE first, then liability auto-adjust (priority 1) consumes from the credited amount.

**Execution window definition:** An execution window is one atomic event-handling transaction for a single CSP. Every inbound event (credit, debit, posture change) is processed within its own execution window. No two execution windows for the same CSP overlap — they are serialized.

**Credit-before-debit rule (v3.0 — mandatory):** Within the same execution window, all credits are applied to WALLET_BALANCE before debits are evaluated. This prevents false liability creation where a debit runs before the credit that would have covered it.

**Wallet state exposure (to Visibility/RMS):**
- wallet_balance — total (= withdrawable amount)

### Wallet Ledger Entry Types (v3.0)

Canonical entry type names for all wallet ledger mutations. This is the authoritative enum — downstream artifacts (PRD YAML, Surface Contract, Build Spec, ESR) must use these exact names.

| Entry Type | Trigger Event | Direction | Description |
|---|---|---|---|
| BASE_PAYOUT | COMP_CONNECTION_CREDIT_ISSUED (credit_type = CONNECTION_ENTITLEMENT) | Credit | Per-recharge base payout from Compensation OS. Immediate on receipt. |
| BONUS_CREDIT | COMP_CONNECTION_CREDIT_ISSUED (credit_type = BONUS_CREDIT) | Credit | Monthly bonus from Compensation OS at C02 cycle close. Immediate on receipt. |
| CARRY_FEE | CUSTODY_CARRY_FEE_ACCRUED | Debit | Idle NetBox daily accrual. Floor ₹0, overflow to liability. |
| LIABILITY_AUTO_ADJUST | Internal (credit arrival + liability > 0) | Debit | 100% of incoming credit consumed until liability = 0. Priority 1 per §4.4. |
| NETBOX_SECURITY_DEDUCTION | Cross-ledger transfer (§4.6) | Debit | Wallet-to-deposit transfer for security top-up. |
| FPV_DEDUCTION | Compensation debit instruction (reason_code = FPV_RECOVERY) | Debit | Integrity penalty. Reason-agnostic execution per §4.6 Financial Instruction Model. |
| FPV_RELEASED | Compensation credit instruction (reason_code = FPV_EXONERATION) | Credit | Penalty reversed on exoneration. |
| INTERVENTION_CREDIT | COMP_CONNECTION_CREDIT_ISSUED (credit_type = PROGRAM_CREDIT, program_ref = INTERVENTION_SUPPORT) | Credit | Intervention support or manual correction from Compensation OS. Subject to liability auto-adjust. |
| WITHDRAWAL | Withdrawal execution (§4.5) | Debit | Atomic debit-execute-or-rollback per ASM-PAY-06. |

### 4.5 Withdrawal Lifecycle (v1.9)

**Model:** Withdrawal is a synchronous atomic debit-execute-or-rollback operation. See ASM-PAY-06 for constitutional assumption.

**Execution:** CSP submits withdrawal request. System executes within a single atomic transaction:
1. Check active bank account exists. If not → REJECT (NO_BANK_ACCOUNT).
2. Check withdrawal_amount ≤ WALLET_BALANCE. If not → REJECT.
3. Debit WALLET_BALANCE.
4. Execute bank transfer (synchronous).
5. If bank success → COMMIT. Emit WITHDRAWAL_COMPLETED.
6. If bank failure → ROLLBACK. Wallet unchanged. Emit WITHDRAWAL_FAILED.

**There is no INITIATED reservation state.** No money leaves WALLET_BALANCE unless bank execution succeeds in the same atomic operation. No window exists between debit and bank result. No race condition possible.

**Outcome states:** A withdrawal has exactly two terminal outcomes:
- **COMPLETED** — bank confirmed. Funds transferred. WALLET_BALANCE reduced.
- **FAILED** — bank rejected or unavailable. Wallet unchanged. CSP may retry manually.

**Events emitted:**
- `WITHDRAWAL_COMPLETED` — on bank confirmation. Payload: csp_id, amount, withdrawal_id, wallet_balance_after, completed_at.
- `WITHDRAWAL_FAILED` — on bank failure. Payload: csp_id, amount, withdrawal_id, failure_reason, failed_at.

**Bank account at withdrawal time (v3.0):** Withdrawal uses the bank account that is ACTIVE at the time of the withdrawal request. No cycle binding — each withdrawal is atomic and independent.

**No automatic retry.** Bank failure = FAILED immediately. CSP initiates a new withdrawal when ready. No queue. No retry scheduler.

**Notification routing:** Withdrawal outcomes (COMPLETED, FAILED) are CSP-visible events. RMS/projection layer must surface these in the CSP App payment view.

### 4.6 Cross-Ledger Transfer (v1.8)

**Purpose:** Enables transfer from wallet balance to security deposit pool. Used when CSP needs to top up deposit (e.g., for additional device issuance beyond initial allocation).

**Gate:** Wallet state must be ACTIVE. Transfer blocked in HOLD, FROZEN, SETTLING, CLOSED states.

**Transfer gate (v3.0):** Transfer amount ≤ WALLET_BALANCE. No reservation to respect — single balance model.

**Execution:** Atomic. Wallet debit + deposit credit in a single transaction. No intermediate state where funds exist in neither ledger.

**Entry types produced:**
- Wallet ledger: `NETBOX_SECURITY_DEDUCTION` (debit)
- Deposit ledger: `SECURITY_FROM_WALLET` (credit)

Additionally, the deposit ledger gains entry type `SECURITY_PAID` for direct security deposit payments (not from wallet).

**FPV-related entries:**
- Wallet ledger: `FPV_DEDUCTION` (debit — penalty applied to wallet)
- Wallet ledger: `FPV_RELEASED` (credit — penalty reversed on exoneration)

**Invariant:** Transfer amount must be positive. Transfer amount must not exceed WALLET_BALANCE. Both ledger entries carry the same correlation_id for audit linkage.

### Financial Instruction Model (v2.0)

Payment OS is **reason-agnostic** for all debit instructions. It does not contain FPV-specific, carry-fee-specific, or any violation-type-specific processing logic. All financial deductions follow one generic pattern:

1. Compensation OS computes the financial instruction (amount, target_ledger, reason_code, correlation_id).
2. Payment OS receives a canonical debit instruction.
3. Payment OS executes: debit target_ledger by amount. If target = WALLET, floor ₹0, overflow to liability. If target = DEPOSIT, deduct from deposit, overflow to wallet, then liability.
4. reason_code (e.g., FPV_RECOVERY, CARRY_FEE) is recorded for audit only — it does not alter execution logic.

**Boundary:** Enforcement OS determines violation truth. Compensation OS converts that into a financial instruction. Payment OS executes the instruction. Payment OS never reads directly from Enforcement OS (INV-PAY-11).

### 4.7 Exit Settlement Logic

If EXIT_TRIGGER_TRANCHE_1 arrives while a wallet operation is in progress, current operation completes first. Tranche 1 executes against the resulting balance.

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

**Withdrawal binding (v3.0):** Withdrawal uses the bank account that is ACTIVE at withdrawal time. No cycle binding — each withdrawal is atomic and independent.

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
- `BANK_ACCOUNT_DEACTIVATED` — Payload: csp_id, bank_account_id, reason (OWNER_DEACTIVATED / VERIFICATION_FAILED / SUPERSEDED). Emitted when bank account is deactivated. SUPERSEDED = auto-deactivation of previous account when new account is added per INV-PS-22.

**Invariants:** See §8 — INV-PS-22 (single active), INV-PS-23 (withdrawal gate), INV-PS-24 (Owner-only).

**Parameters:** None. Bank account is a stored entity, not a tunable parameter. No configurable thresholds.

---

## §5 — PARAMETERS & THRESHOLDS

### 5.1 Credit & Withdrawal Parameters

| Parameter | Value | Rationale |
|---|---|---|
| Credit delivery | Immediate per-event via COMP_CONNECTION_CREDIT_ISSUED | No batch. No cadence. Each credit processed on receipt. |
| Execution model | Auto-credit to wallet on event receipt. Manual-trigger withdrawal. | CSP agency preserved. |
| Withdrawal minimum | Rs.0 (no minimum) | Any positive balance is withdrawable. |
| Withdrawal execution | **Per §4.5 (v1.9).** Withdrawal is synchronous atomic debit-execute-or-rollback. No batch evaluation. | See ASM-PAY-06. |
| Request persistence | **Per §4.5 (v1.9).** Bank failure = FAILED immediately. No queued intent. | Atomic: execute or fail. |
| Processing | Synchronous banking (ASM-PAY-06) | See §4.5. |
| Liability auto-adjust | 100% of incoming credit until liability = 0 | Drains liability fully before wallet available. |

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
| Per-event credit delivery (COMP_CONNECTION_CREDIT_ISSUED — sole credit ingress) | Compensation OS v2.3 | Locked |
| Posture state signals (COMP_POSTURE_CHANGED) | Compensation OS v2.3 | Locked |
| Exit settlement trigger (EXIT_TRIGGER_TRANCHE_1, EXIT_TRIGGER_TRANCHE_2) | Exit OS v1.10 | Locked |
| Custody confirmation / write-off (CUSTODY_STATE_CHANGED, CUSTODY_CARRY_FEE_ACCRUED, CUSTODY_CONDITION_CLASSIFIED) | Asset Custody OS v1.8 | Locked |
| Asset write-off liability (ASSET_LIABILITY_SETTLED) | Asset Custody OS v1.8 | Locked |

**Note (v1.9):** All freeze signals (including Enforcement integrity freeze) route through Compensation OS posture. Payment OS does not receive any direct signal from Enforcement OS. See INV-PAY-11.

### 6.5 Upstream Obligation

Asset Custody OS must guarantee finalized custody confirmation (or write-off per BDN-ACS-01) before Payment OS can execute Tranche 2. This is a hard interface contract. Payment OS will not estimate, impute, or assume liability in absence of this signal.

---

## §7 — INTERFACE CONTRACT

### 7.1 Reads-From

| Source OS | Event (canonical) | Frequency |
|---|---|---|
| Compensation OS v2.3 | COMP_CONNECTION_CREDIT_ISSUED (credit_type = CONNECTION_ENTITLEMENT) | Per recharge event (immediate) |
| Compensation OS v2.3 | COMP_CONNECTION_CREDIT_ISSUED (credit_type = BONUS_CREDIT) | Per C02 cycle close (monthly) |
| Compensation OS v2.3 | COMP_CONNECTION_CREDIT_ISSUED (credit_type = PROGRAM_CREDIT) | On correction, intervention support, or program credit |
| Compensation OS v2.3 | COMP_POSTURE_CHANGED | On posture change (includes freeze/unfreeze from Enforcement routed through Compensation) |
| Asset Custody OS | CUSTODY_STATE_CHANGED | On device state change |
| Asset Custody OS | CUSTODY_CARRY_FEE_ACCRUED | Daily accrual |
| Asset Custody OS | CUSTODY_CONDITION_CLASSIFIED | On event |
| Asset Custody OS | ASSET_LIABILITY_SETTLED | On write-off |
| Exit OS v1.10 | EXIT_TRIGGER_SETTLEMENT (settlement_type = TRANCHE_1) | On S5 entry |
| Exit OS v1.10 | EXIT_TRIGGER_SETTLEMENT (settlement_type = TRANCHE_2) | On custody confirmation or write-off |

> **Note (v3.3 → ESR amendment):** EXIT_TRIGGER_SETTLEMENT is the ESR canonical event name. The settlement_type discriminator (TRANCHE_1 / TRANCHE_2) identifies tranche. Prior references to EXIT_TRIGGER_TRANCHE_1 and EXIT_TRIGGER_TRANCHE_2 elsewhere in this document are shorthand for the discriminated canonical form.

**Consumed event handler summary:**
- COMP_CONNECTION_CREDIT_ISSUED (credit_type = CONNECTION_ENTITLEMENT) → wallet credit (BASE_PAYOUT). Subject to liability auto-adjust (priority 1). Immediate on receipt.
- COMP_CONNECTION_CREDIT_ISSUED (credit_type = BONUS_CREDIT) → wallet credit (BONUS_CREDIT). Subject to liability auto-adjust. Immediate on receipt.
- COMP_CONNECTION_CREDIT_ISSUED (credit_type = PROGRAM_CREDIT) → wallet credit (INTERVENTION_CREDIT). Subject to liability auto-adjust. program_ref discriminates: INTERVENTION_SUPPORT for CI support, CORRECTION for forward-effective corrections, other values for program credits.

**Signed Amount Processing Rule (CO-J1, Compensation OS v2.3):**
- COMP_CONNECTION_CREDIT_ISSUED now carries signed amounts: amount > 0 = credit, amount < 0 = correction/debit.
- credit_type = PROGRAM_CREDIT with correction_ref present indicates a correction.
- **Ordering rule:** Within an execution window, apply all credits (amount > 0) first, then apply debits by priority table. Negative PROGRAM_CREDIT is treated as a debit and follows the debit priority table.
- **Idempotency rule:** Every COMP_CONNECTION_CREDIT_ISSUED carries a unique idempotency key (recharge_event_ref for credits, correction_ref for corrections). Payment OS must enforce exactly-once application. Duplicate idempotency keys are rejected and logged.
- **Credit sequence ordering (S2-6):** Payment OS processes COMP_CONNECTION_CREDIT_ISSUED events in credit_sequence order per csp_id. Per-partition FIFO ordering on partition_key = csp_id guarantees delivery order matches emission order. Out-of-sequence events are rejected and logged.

- COMP_POSTURE_CHANGED → wallet state transition per §4.1 mapping table (§4.2)
- CUSTODY_STATE_CHANGED → deposit ledger entry per §7.2 entry types
- CUSTODY_CARRY_FEE_ACCRUED → wallet debit (floor ₹0), overflow to liability. **This is the one direct ACS → Payment debit path.** It does not route through Compensation OS because carry fee has no posture impact and requires no economic decision. Compensation OS records carry fee in the entitlement ledger for reconciliation only.
- CUSTODY_CONDITION_CLASSIFIED → deposit ledger debit (damage/loss claim)
- ASSET_LIABILITY_SETTLED → deposit forfeiture + residual to liability (§7.2)
- EXIT_TRIGGER_SETTLEMENT (settlement_type = TRANCHE_1) → wallet state → SETTLING, Tranche 1 payout (§4.2, §4.7). settlement_type discriminator (TRANCHE_1/TRANCHE_2) identifies tranche.
- EXIT_TRIGGER_SETTLEMENT (settlement_type = TRANCHE_2) → deposit reconciliation (§4.7)

### 7.2 Writes-To

**WITHDRAWAL_COMPLETED:**
- Authoritative emitter: Payment Service (PS). Event class: FACT. Entity scope: csp. Partition key: csp_id.
- Payload: csp_id, amount, withdrawal_id, wallet_balance_after, completed_at.

**WITHDRAWAL_FAILED:**
- Authoritative emitter: Payment Service (PS). Event class: FACT. Entity scope: csp. Partition key: csp_id.
- Payload: csp_id, amount, withdrawal_id, failure_reason, failed_at.

**EXIT_COMPLETED:** *(Clarification: EXIT_COMPLETED is consumed from Exit OS — XS is the authoritative emitter per ESR. Payment OS processes it to execute final settlement and close wallet. Payment OS does not emit this event. See §7.1 Reads-From for consumption.)*

**DEPOSIT_BALANCE_UPDATED:**
- Authoritative emitter: Payment Service (PS). Event class: FACT. Entity scope: csp. Partition key: csp_id.
- Emitted for every deposit ledger entry — credit or debit — within the same event-handling transaction.

| entry_type | Trigger | Amount Direction | Cash Moves? |
|---|---|---|---|
| INITIAL_DEPOSIT | CSP onboarding (Rs.20,000) | Establishes pool | Already collected |
| DEVICE_ISSUED | NetBox issued beyond initial 75 | +Rs.200 added | Already collected |
| DEVICE_RETURN_CREDIT | CUSTODY_STATE_CHANGED -> RETURNED + FUNCTIONAL | +Rs.200 credit | PENDING_SETTLEMENT — paid in exit Final Settlement. |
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

> **Note (v3.3):** v2 payload: total_liability only. Payment OS computes deposit offset from own truth. deposit_applied and residual in the payload above are Payment OS computed values, not ACS-provided.

**Architectural principle (three-layer separation):**
- Asset Custody OS: device state (RETURNED, DAMAGED, LOST, WRITTEN_OFF)
- Compensation OS: earning credits ledger
- Payment OS: deposit ledger + cash movement

NetBox settlement is never triggered by Asset Custody OS. ACS informs PS of device state. PS decides when and how cash moves.

**BANK_ACCOUNT_ADDED:**
- Authoritative emitter: Payment Service (PS). Event class: FACT. Entity scope: csp. Partition key: csp_id.
- Payload: csp_id, bank_account_id, bank_name, state.

**BANK_ACCOUNT_DEACTIVATED:**
- Authoritative emitter: Payment Service (PS). Event class: FACT. Entity scope: csp. Partition key: csp_id.
- Payload: csp_id, bank_account_id, reason (OWNER_DEACTIVATED / VERIFICATION_FAILED / SUPERSEDED). SUPERSEDED = auto-deactivation per INV-PS-22.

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
| **INV-PAY-01** | Ledger Reconciliation | Entitlement total - wallet total - liability total = zero. Verified by daily reconciliation task (P_PA_RECONCILIATION_SCHEDULE / P202, default daily 02:00 Asia/Kolkata). Violations logged to reconciliation_violations table (csp_id, expected_value, actual_value, delta, detected_at). Non-zero delta = system bug, triggers investigation. |
| **INV-PAY-02** | Non-Negative Wallet | Wallet balance >= 0 at all times. |
| **INV-PAY-03** | Freeze Blocks Withdrawal Only | Does not block credit accrual or liability auto-adjustment. |
| **INV-PAY-04** | Credit Immutability | Credited wallet entries cannot be reversed, modified, or clawed back. Corrections produce new forward-effective entries. |
| **INV-PAY-05** | No Discretionary Mutation | Every mutation references a source signal. No manual entries. |
| **INV-PAY-06** | Liability Transparency | CSP sees liability balance, type breakdown, and auto-adjustment in real time. |
| **INV-PAY-07** | No Interest or Penalty Multiplier | Liability at face value only. |
| **INV-PAY-08** | No Routing Dependency | Wallet state, withdrawal have zero routing dependency. |
| **INV-PAY-09** | Forward-Effective Only | All parameter changes apply to future periods only. |
| **INV-PAY-10** | Exit Settlement Atomicity | Per-CSP atomicity. Each CSP independent. |
| **INV-PAY-11** | Posture State Authority | Wallet state exclusively follows Compensation posture via COMP_POSTURE_CHANGED. No other OS writes wallet state directly. All freeze signals (including Enforcement integrity freeze) route through Compensation OS posture before reaching Payment OS. Payment OS does not consume any event from Enforcement OS. |
| **INV-PAY-12** | Immediate Credit Processing | Every COMP_CONNECTION_CREDIT_ISSUED received by PS must result in an immediate wallet credit (subject to liability auto-adjust). PS must not batch, delay, or accumulate credits. Each credit is independently processed. |
| **INV-PS-08** | Deposit Event Completeness | PS must emit DEPOSIT_BALANCE_UPDATED for every deposit ledger entry within the same event-handling transaction. No deposit mutation without canonical event. |
| **INV-PS-09** | Deposit Cash Status | cash_status = PENDING_SETTLEMENT on DEVICE_RETURN_CREDIT during active tenure. SETTLED only when payout executed during exit. |
| **INV-PS-10** | Initial Deposit Recording | Initial deposit (Rs.20,000) recorded as INITIAL_DEPOSIT. Subsequent devices as DEVICE_ISSUED. These establish the pool — no cash movement triggered. |
| **INV-PS-11** | No Combined Wallet State | CS earnings ledger and PS deposit ledger are two distinct ledgers. Engineering must not create any aggregated store merging them. RMS renders both independently. |
| **INV-PS-13** | No Retroactive Clawback | Payment OS never recovers previously withdrawn funds. Adjustments apply as forward-effective liability. |
| **INV-PS-15** | Exit Does Not Block On Accounting | S6 fires at P36 regardless of settlement completion. Unresolved amounts become POST_EXIT_RECOVERABLE_DUE. |
| **INV-PS-16** | Fixed Withdrawal Days | Withdrawals are allowed only on system-defined fixed days per week (P_PA_WITHDRAWAL_DAYS / P175). Outside these days, withdrawal requests are rejected. No exceptions. No override path. |
| **INV-PS-17** | Withdrawal Atomic Execution | Every withdrawal is an atomic debit-execute-or-rollback operation. No intermediate INITIATED state. Bank success → COMPLETED (wallet debited). Bank failure → FAILED (wallet unchanged). See ASM-PAY-06. |
| **INV-PS-19** | Cross-Ledger Transfer Atomicity | Wallet-to-deposit transfer (§4.6) must execute as a single atomic transaction. No intermediate state where funds exist in neither ledger or both ledgers simultaneously. Both entries share correlation_id. |
| **INV-PS-20** | Cross-Ledger Transfer Gate | Cross-ledger transfer is permitted only when wallet state = ACTIVE AND transfer amount ≤ WALLET_BALANCE. Blocked in HOLD, FROZEN, SETTLING, CLOSED. No override path. |
| **INV-PS-21** | Withdrawal Event Completeness | Every withdrawal outcome must emit its corresponding canonical event (WITHDRAWAL_COMPLETED or WITHDRAWAL_FAILED). No silent outcomes. Event emission is atomic with the transaction. |
| **INV-PS-22** | Single Active Bank Account | At most 1 ACTIVE bank account per CSP at any time. Adding a new account deactivates the previous one. |
| **INV-PS-23** | Withdrawal Requires Bank Account | Withdrawal gate requires exactly 1 ACTIVE bank account. No bank account = NO_BANK_ACCOUNT rejection. |
| **INV-PS-24** | Owner-Only Bank Modification | Only CSP Owner can add, change, or deactivate bank accounts. Admin can view only. Server-enforced, not app-side. |

---

## §9 — TRADE-OFFS

| Code | Trade-Off | Chosen | Why Acceptable |
|---|---|---|---|
| TRD-PAY-02 | Non-Negative Wallet vs Payable Ledger | Non-negative wallet + liability ledger | No credit risk. Not a lender. |
| TRD-PAY-03 | Full Visibility vs Summarized View | Full real-time line-item visibility | Anxiety comes from surprise, not truth. |
| TRD-PAY-04 | Auto-Adjust vs Terminal-Only Liability | Auto-adjust against incoming credits | Transparent drain is trust. Surprise dump is betrayal. |
| TRD-PAY-05 | Freeze Withdrawal Only vs Freeze All | Freeze blocks withdrawal, not accrual | Entitlement is earned. Freezing accrual = keeping earned money. |
| TRD-PAY-06 | Auto-Credit + Manual-Withdraw vs Full Auto | Auto-credit wallet on event receipt, manual bank withdrawal | CSP agency. Familiar UX. |
| TRD-PAY-07 | Fixed withdrawal days vs anytime withdrawal | Fixed days (P_PA_WITHDRAWAL_DAYS / P175) | System predictability > CSP flexibility. Aligns with cycle-bound philosophy. Reduces reconciliation complexity. Days configurable — can add more later via parameter change. |
| TRD-PAY-08 | Per-day cap vs unlimited on open days | Per-day cap (P_PA_MAX_WITHDRAWALS_PER_DAY / P176 = 1) | Reduces transaction volume. Simplifies reconciliation. Forces CSP to decide withdrawal amount upfront. Can be relaxed later. |

---

## §10 — STRUCTURAL ASSUMPTIONS

| Code | Assumption | Detail |
|---|---|---|
| ASM-PAY-01 | Banking Infrastructure | UPI/NEFT/IMPS available for synchronous execution (ASM-PAY-06). Bank failure = withdrawal FAILED. No queue. No automatic retry. |
| ASM-PAY-03 | Single Wallet Per CSP | One wallet per entity. No sub-wallets. |
| ASM-PAY-04 | INR Only | All transactions in Indian Rupees. |
| ASM-PAY-05 | Deposit Is Collateral | Outside wallet. Not withdrawable. Used only for exit settlement or asset recovery. |
| ASM-PAY-06 | Synchronous Atomic Withdrawal | **(Constitutional — hard model constraint.)** (1) PS owns withdrawal transaction atomically. (2) No external async wait exists inside withdrawal lifecycle. (3) If bank call cannot complete within transaction boundary, withdrawal FAILS — not queues. (4) No money leaves WALLET_BALANCE unless bank execution succeeds in same atomic operation. (5) Any move to async banking invalidates this model and requires OS amendment before implementation. Withdrawal has no reservation state under this model — execute and debit together, or fail with no balance mutation. |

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
| FM-PAY-02 | Entitlement Desync | Halt credit processing for affected CSP. Diagnostic reconciliation. Forward-effective correction via COMP_CONNECTION_CREDIT_ISSUED (credit_type = PROGRAM_CREDIT, program_ref = CORRECTION). |
| FM-PAY-03 | Banking Rail Failure | Withdrawal FAILED immediately. CSP may initiate new withdrawal. No automatic retry. No queue. |
| FM-PAY-04 | Incorrect Freeze | On unfreeze, withdrawal immediate. |
| FM-PAY-05 | Exit — Asset Unresolved | Tranche 1 executes. Tranche 2 waits for custody or write-off. No estimation. At P36: forced S6, unresolved = POST_EXIT_RECOVERABLE_DUE. |
| FM-PAY-06 | Withdrawal on non-withdrawal day | WITHDRAWAL_WINDOW_CLOSED. Return 422 with next_withdrawal_day in response payload. No state change. CSP waits for next withdrawal day. |
| FM-PAY-07 | Withdrawal daily limit exceeded | WITHDRAWAL_DAILY_LIMIT_REACHED. Return 422 with remaining_count = 0. No state change. CSP waits for next withdrawal day. |

### Rollback Protocol

- No credited wallet entry is ever reversed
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
| v1.5 | March 2026 | DEPOSIT_BALANCE_UPDATED event added. INV-PS-08/09/10 (deposit lifecycle). INV-PS-11 (no combined wallet). correction_ref field. PENDING_SETTLEMENT replaces LEDGER_ONLY. Three-layer separation confirmed (ACS/CS/PS). |
| v1.6 | March 19, 2026 | Three-balance model. Withdrawal gate. P_SETTLEMENT_RESERVE_MODE. INV-PS-12/13. Line-item ledger invariant INV-PS-14. ASSET_LIABILITY_SETTLED consumption. POST_EXIT_RECOVERABLE_DUE. INV-PS-15. |
| v1.7 | March 21, 2026 | Fixed withdrawal days (INV-PS-16). Withdrawal window rules + settlement ordering. P175, P176. FM-PAY-06/07/08. TRD-PAY-07/08. |
| v1.8 | March 23, 2026 | Withdrawal lifecycle §4.5. Cross-ledger transfer §4.6. INV-PS-17 through INV-PS-21. |
| v1.9 | April 5, 2026 | Reconciliation amendment (30 findings). Atomic withdrawal. Priority order. Freeze single-writer. State machine cleanup. |
| v2.0 | April 5, 2026 | FPV reason-agnostic. Financial Instruction Model. Consumed event handlers. IST→Asia/Kolkata. |
| v2.0.1 | April 5, 2026 | Consolidated reconciliation cleanup (6 mechanical fixes). |
| v2.1 | April 6, 2026 | Merge + Bank Account + Entry Type Canonicalization. §4.8 CSP_BANK_ACCOUNT. 4 new invariants. Parameter ID collision fix (P193→P197, P194→P198, P195→P199). |
| v3.0 | April 6, 2026 | **Regular settlement removal + per-event credit model.** (1) SETTLEMENT_LOCKED and SETTLEMENT_CORRECTION_ISSUED removed — regular settlement batch was fictional. Credits are per-event via COMP_CONNECTION_CREDIT_ISSUED (PS is required consumer per ESR v2.20). (2) Three-balance model → single WALLET_BALANCE. RESERVED_FOR_SETTLEMENT and AVAILABLE_BALANCE removed. (3) Withdrawal gate: amount ≤ WALLET_BALANCE (was AVAILABLE_BALANCE). (4) Cross-ledger transfer gate: amount ≤ WALLET_BALANCE. (5) Priority table: 4 rows (was 5). Settlement reservation row removed. (6) Credit-before-debit rule added. Withdrawal gate timing rule added. Execution window defined as one atomic event-handling transaction per CSP. (7) Wallet entry types: BASE_PAYOUT trigger = COMP_CONNECTION_CREDIT_ISSUED (was SETTLEMENT_LOCKED). BONUS_CREDIT trigger = COMP_CONNECTION_CREDIT_ISSUED. SETTLEMENT_CORRECTION entry type removed — corrections via PROGRAM_CREDIT. (8) Single canonical credit ingress: COMP_CONNECTION_CREDIT_ISSUED is the sole event that credits wallet. COMP_INTERVENTION_SUPPORT_CREATED removed from direct consumption — intervention support routes through COMP_CONNECTION_CREDIT_ISSUED (credit_type = PROGRAM_CREDIT, program_ref = INTERVENTION_SUPPORT). (9) INV-PAY-12 added (immediate credit processing). INV-PS-12 (settlement reservation atomicity), INV-PS-14 (settlement decomposability), INV-PS-25 (settlement-cycle bank binding) removed. (10) FM-PAY-01 (batch failure), FM-PAY-08 (settlement delay) removed. TRD-PAY-01 (twice-weekly vs real-time) removed. ASM-PAY-02 (entitlement completeness before batch) removed. (11) P197, P198, P_SETTLEMENT_RESERVE_MODE deprecated. P202 (PA_RECONCILIATION_SCHEDULE) retained for daily reconciliation. (12) Dashboard: Wallet Balance (single number) + Transaction History + Monthly Earnings Summary. (13) Bank account binding: withdrawal-time (was settlement-cycle). (14) §4.1 state table separated: Compensation-posture-driven states (ACTIVE/HOLD/FROZEN) vs Exit-driven states (SETTLING/CLOSED). (15) Appendix B: settlement source descriptions updated to per-event model. Depends on: Compensation OS v2.0, ESR v2.20. |
| v3.1 | April 6, 2026 | Round 3 reconciliation amendments. (1) Signed amount processing rules added for COMP_CONNECTION_CREDIT_ISSUED (CO-J1): negative amounts = corrections/debits, ordering rule (credits first, then debits by priority), idempotency keyed on recharge_event_ref/correction_ref. (2) Upstream dependency versions updated: ACS v1.3→v1.7, Compensation v2.0→v2.2, Exit v1.7→v1.9, Enforcement→v1.8. |
| v3.2 | April 6, 2026 | Cross-OS audit fix S2-6: explicit credit_sequence ordering statement added to §7.1 COMP_CONNECTION_CREDIT_ISSUED consumption rules. Per-partition FIFO on csp_id guarantees delivery order; out-of-sequence events rejected. |
| v3.3 | April 7, 2026 | P199 reference corrected to P202 (PA_RECONCILIATION_SCHEDULE). P199 is DA_OVERRIDE_WATCHDOG_EXPIRY owned by D&A OS — collision resolved. P158 deprecated annotation added. §7.1 ESR canonical name note for EXIT_TRIGGER_SETTLEMENT. §7.2 ASSET_LIABILITY_SETTLED payload clarification (v2: total_liability only). No behavioral changes. S1-PA-29 fix: SUPERSEDED added to BANK_ACCOUNT_DEACTIVATED reason enum in §4.8 and §7.2 — implied by INV-PS-22 auto-deactivation when new account added but previously missing from enum. |
| v3.4 | April 8, 2026 | §7.1 canonicalized: EXIT_TRIGGER_TRANCHE_1/2 → EXIT_TRIGGER_SETTLEMENT with settlement_type discriminator. RC-08/RC-09 pass. |

### Cross-OS Version Dependencies

| This OS Version | Requires |
|---|---|
| Payment & Settlement OS v2.0 | Compensation OS >= v1.9 (FPV financial instruction routing) |
| Payment & Settlement OS v2.0 | Exit OS >= v1.7 |
| Payment & Settlement OS v2.0 | Asset Custody OS >= v1.3 (custody signal, ASSET_LIABILITY_SETTLED for write-off) |
| Payment & Settlement OS v2.1 | Same as v2.0. §4.8 Bank Account is internal to Payment OS. |
| Payment & Settlement OS v3.0 | Compensation OS >= v2.0 (per-event credit delivery via COMP_CONNECTION_CREDIT_ISSUED) |
| Payment & Settlement OS v3.0 | ESR >= v2.20 (SETTLEMENT_LOCKED deprecated, PS as required consumer of COMP_CONNECTION_CREDIT_ISSUED) |
| Payment & Settlement OS v3.1 | Compensation OS >= v2.2 (signed amounts on COMP_CONNECTION_CREDIT_ISSUED, CO-J1) |
| Payment & Settlement OS v3.1 | Asset Custody OS >= v1.7 |
| Payment & Settlement OS v3.1 | Exit OS >= v1.9 |
| Payment & Settlement OS v3.1 | Enforcement OS >= v1.8 (routed through Compensation posture) |
| Payment & Settlement OS v3.3 | Same as v3.2. SPR >= v1.19 (P202 registered). No new upstream dependencies. |

**Note (v1.9):** Enforcement & FPV OS is no longer a direct dependency. All enforcement signals route through Compensation OS posture (INV-PAY-11).

---

## APPENDIX A — CSP Dashboard: Payment View

### Level 1 — Overview (Always Visible)

| Field | Display |
|---|---|
| Wallet Balance | Current total balance (= withdrawable amount) |
| Pending Liability | Total outstanding liability |
| Deposit Pool Balance | Current deposit ledger balance |

### Level 2 — Drill-Down (On Tap)

| Field | Detail |
|---|---|
| Transaction History | Every credit and debit as it happens — event-linked, timestamped |
| Monthly Earnings Summary | Base payout + bonus for current and past months |
| Liability Line Items | Carry fee, NetBox damage, etc. with dates |
| Auto-Adjustment History | Per-credit adjustments |
| Withdrawal History | Withdrawals with amounts and bank status |
| Deposit Ledger | Initial deposit, device issuances, return credits, claims, running balance |

---

## APPENDIX B — Economic Application Matrix

| Event | Source | Wallet | Liability | Deposit |
|---|---|---|---|---|
| Recharge base payout | Compensation OS (per COMP_CONNECTION_CREDIT_ISSUED, credit_type = CONNECTION_ENTITLEMENT) | Credit (immediate) | — | — |
| Bonus credit | Compensation OS (per COMP_CONNECTION_CREDIT_ISSUED, credit_type = BONUS_CREDIT) | Credit (immediate, monthly) | — | — |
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

*End of Payment & Settlement OS v3.3 — LOCKED*
*Money is structural, not motivational.*
