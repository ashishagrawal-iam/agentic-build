# Service OS Spec — Payment Service (PS)
**Version:** v1.5
**Status:** DRAFT
**Template Version:** v2.6

---

## Cover — Version Traceability

| Field | Value |
|---|---|
| Service name | Payment Service (PS) |
| OS document + version | Payment & Settlement OS v1.8 (LOCKED) |
| Backend Architecture version | Backend Architecture v2.0 |
| ESR version | ESR v2.19 (LOCKED) |
| SPR version | SPR v1.17 (LOCKED) |
| Wave | Wave 1 (Writing Tier 4) |
| System designer | Adit (SD2) |
| Open issue IDs referenced | ~~OI-PS-01~~ (RESOLVED), ~~OI-PS-02~~ (RESOLVED), ~~OI-PS-03~~ (RESOLVED), OI-PS-04, ~~OI-PS-05~~ (RESOLVED — v2 scope) |
| Approved by (architecture gate) | Satyam — pending |

> **BUILD SEQUENCING:** PS is Tier 4. Consumes events from CS (SETTLEMENT_LOCKED, COMP_POSTURE_CHANGED, SETTLEMENT_CORRECTION_ISSUED, COMP_INTERVENTION_SUPPORT_CREATED), ACS (CUSTODY_CARRY_FEE_ACCRUED, CUSTODY_CONDITION_CLASSIFIED, CUSTODY_STATE_CHANGED, CUSTODY_CONFIRMED), and XS (EXIT_TRIGGER_SETTLEMENT). All emitter OS + ESR contracts are locked. PS can begin build once CS, ACS, and XS build specs are approved or ESR contracts locked (all currently locked).

> **AGENT RULE:** This spec is the sole input to code generation for this service. The agent must not read OS documents, ESR, or architecture documents directly. If this spec is incomplete, the agent must stop and flag — not invent behavior to fill the gap.

---

## §0 — Single Responsibility Statement

**This service is responsible for:**
The Payment Service owns the wallet ledger, liability ledger, deposit ledger, and withdrawal lifecycle for every CSP. It executes wallet credits and debits strictly from signals originating in Compensation OS (entitlement records, posture state) and Asset Custody OS (carry fee, device condition, custody resolution). It maintains three computed balances per CSP (WALLET_BALANCE, RESERVED_FOR_SETTLEMENT, AVAILABLE_BALANCE), enforces wallet state (ACTIVE / HOLD / FROZEN / SETTLING / CLOSED) solely from Compensation posture signals, executes settlement against each SETTLEMENT_LOCKED signal, processes withdrawal requests through a three-state lifecycle (INITIATED / COMPLETED / FAILED) with amount reservation and P192 timeout enforcement, manages the deposit ledger from asset custody events, and executes exit settlement in deterministic tranches. It emits DEPOSIT_BALANCE_UPDATED, SETTLEMENT_EXECUTION_COMPLETE, LIABILITY_AUTO_ADJUSTED, WITHDRAWAL_INITIATED, WITHDRAWAL_COMPLETED, WITHDRAWAL_FAILED, and ASSET_LIABILITY_SETTLED.

**This service is NOT responsible for:**
- Computing entitlement (Compensation Service)
- Interpreting SLA state (Quality Service)
- Determining bonus eligibility or tier (Compensation Service)
- Altering rate card values (Compensation Service)
- Deciding routing state (Demand & Allocation Service)
- Executing collections against CSPs
- Applying discretionary corrections, rounding, or adjustments
- Writing back to Compensation OS, Quality OS, Enforcement OS, or Demand & Allocation OS

> **AGENT RULE:** The paragraph above is the bounding box for this service. The agent must not implement behavior outside this description. If a scenario requires behavior outside this description, flag it — do not expand scope.

---

## §1 — Invariant Checklist

> **AGENT RULE:** Every invariant below must be implemented as a named guard function. Invariants are not comments — each one is a runtime check. Violation handling is not uniform — follow the exact pattern per row.

| Invariant ID | Rule (exact from OS) | Guard function name | Enforcement mechanism | Violation handling |
|---|---|---|---|---|
| INV-PAY-01 | Entitlement total - wallet total - liability total = zero at every checkpoint. | `guardLedgerReconciliation()` | Called at end of every settlement execution batch; computed as assertion over ledger sums. | (C) Ops alert + reject settlement. LOG_LEDGER_RECONCILIATION_FAILURE. Halt settlement for affected CSP. |
| INV-PAY-02 | Wallet balance >= 0 at all times. | `guardNonNegativeWallet()` | Called before every wallet debit write. Throws if result would go below zero. | (A) Reject locally — no event emitted. Return 422 + ERR_WALLET_FLOOR_VIOLATION. Route overflow to liability ledger. |
| INV-PAY-03 | Freeze blocks withdrawal only. Does not block credit accrual or liability auto-adjustment. | `guardFreezeWithdrawalOnly()` | Called in withdrawal command handler — checks wallet state before allowing withdrawal. Credit and liability paths do not consult wallet state as a block. | (A) Reject withdrawal locally. Return 422 + ERR_WALLET_FROZEN_WITHDRAWAL_BLOCKED. No event emitted. |
| INV-PAY-04 | Completed settlements cannot be reversed, modified, or clawed back. | `guardSettlementImmutability()` | Called before any settlement record write — asserts existing record is not in SETTLED status if modification attempted. | (A) Reject locally. Return 422 + ERR_SETTLEMENT_IMMUTABLE. LOG_SETTLEMENT_MODIFICATION_ATTEMPT. |
| INV-PAY-05 | Every mutation references a source signal. No manual entries. | `guardMutationHasSource()` | All write paths require source_event_id and source_event_type from inbound event context. Rejected at request parsing level if absent. | (A) Reject locally. Return 400 + ERR_MUTATION_SOURCE_MISSING. |
| INV-PAY-06 | CSP sees liability balance, type breakdown, and auto-adjustment in real time. | `guardLiabilityTransparency()` | Enforced by LIABILITY_AUTO_ADJUSTED emission on every auto-adjust operation. INTERNAL event published transactionally. | (B) Publish LIABILITY_AUTO_ADJUSTED event + proceed. If event publication fails → transaction rolls back (atomicity guarantee). |
| INV-PAY-07 | Liability at face value only. No interest or penalty multiplier. | `guardNoLiabilityMultiplier()` | All liability write paths enforce 1:1 deduction. No multiplier field exists in the schema. | (A) Reject if any multiplier detected in computation path. ERR_INVARIANT_LIABILITY_MULTIPLIER. |
| INV-PAY-08 | Wallet state, settlement, withdrawal have zero routing dependency. | `guardNoRoutingDependency()` | Schema-level enforcement: no routing-state field in wallet schema. No routing event consumed. | Structural — enforced by §2 boundary prohibitions and §5 consumption list. Violation during code gen = SPEC_NOT_TRACEABLE. |
| INV-PAY-09 | All parameter changes apply to future periods only. | `guardForwardEffectiveParameters()` | Parameters loaded at service startup or via config refresh. Already-running settlement cycles use snapshot at cycle start. | (A) Reject retroactive parameter application. ERR_RETROACTIVE_PARAMETER_CHANGE. |
| INV-PAY-10 | Per-CSP atomicity for exit settlement. Each CSP independent. | `guardExitSettlementAtomicity()` | Each EXIT_TRIGGER_SETTLEMENT dispatch is scoped to csp_id. No cross-CSP batch transaction. | (A) If multi-CSP batch attempted, reject. ERR_CROSS_CSP_SETTLEMENT_FORBIDDEN. |
| INV-PAY-11 | Wallet state follows Compensation posture. Never independently overridden. | `guardPostureAuthority()` | Wallet state write only permitted inside COMP_POSTURE_CHANGED handler. No other code path may write wallet_state directly. | (A) Reject locally. ERR_WALLET_STATE_OVERRIDE_FORBIDDEN. LOG_UNAUTHORIZED_WALLET_STATE_WRITE. |
| INV-PS-08 | PS must emit DEPOSIT_BALANCE_UPDATED for every deposit ledger entry within one processing cycle. No deposit mutation without canonical event. | `guardDepositEventCompleteness()` | Deposit ledger write and DEPOSIT_BALANCE_UPDATED publication are in same transaction. No deposit write path exists without event publication. | (B) If event publication fails → transaction rolls back. No silent deposit mutations. |
| INV-PS-09 | cash_status = PENDING_SETTLEMENT on DEVICE_RETURN_CREDIT during active tenure. SETTLED only when payout executed. | `guardDepositCashStatus()` | cash_status field validated on every deposit entry write. DEVICE_RETURN_CREDIT outside exit context always writes PENDING_SETTLEMENT. | (A) Reject. ERR_INVALID_CASH_STATUS. Return 422. |
| INV-PS-10 | Initial deposit (Rs.20,000) recorded as INITIAL_DEPOSIT. Subsequent devices as DEVICE_ISSUED. These establish the pool — no cash movement triggered. | `guardInitialDepositRecording()` | Entry type enforced on INITIAL_DEPOSIT write. No cash movement event permitted for these entry types. | (A) Reject incorrect entry type. ERR_DEPOSIT_ENTRY_TYPE_MISMATCH. |
| INV-PS-11 | CS earnings ledger and PS deposit ledger are two distinct ledgers. Engineering must not create any aggregated store merging them. | `guardLedgerIsolation()` | Structural — enforced by schema (separate tables). Build-time schema invention test S-01 catches merges. | Structural. Violation during code gen = SPEC_NOT_TRACEABLE. |
| INV-PS-12 | Reservation of settlement amount must be atomic with SETTLEMENT_LOCKED consumption. No window between lock and reservation where withdrawal could drain reserved funds. | `guardSettlementReservationAtomicity()` | reserved_for_settlement write and SETTLEMENT_LOCKED idempotency record write are in same transaction. | (B) If atomicity fails → transaction rolls back. LOG_SETTLEMENT_RESERVATION_FAILURE. |
| INV-PS-13 | Payment OS never recovers previously withdrawn funds. Adjustments apply as forward-effective liability. | `guardNoRetroactiveClawback()` | No code path exists that reduces wallet balance for a completed withdrawal. Corrections always produce new forward-effective entries. | (A) Reject any clawback attempt. ERR_RETROACTIVE_CLAWBACK_FORBIDDEN. |
| INV-PS-14 | Every settlement amount must be fully explainable as sum of immutable, event-linked line items. SETTLEMENT_LOCKED must carry structured line-item array. | `guardSettlementDecomposability()` | SETTLEMENT_LOCKED handler validates entitlement_breakdown completeness before executing. Rejects if breakdown fields sum ≠ locked_amount. | (A) Reject SETTLEMENT_LOCKED processing. ERR_SETTLEMENT_NOT_DECOMPOSABLE. Return 422. |
| INV-PS-15 | S6 fires at P36 regardless of settlement completion. Unresolved amounts become POST_EXIT_RECOVERABLE_DUE. **v2 scope — not enforced in v1.** v1 implements normal TRANCHE_2 path only (custody_resolved = true). P36 forced closure path requires ESR amendment deferred to v2 (OI-PS-05 RESOLVED). | `guardExitDoesNotBlockOnAccounting()` — **v2 only.** | v2 implementation: EXIT_TRIGGER_SETTLEMENT TRANCHE_2 handler records POST_EXIT_RECOVERABLE_DUE for any unresolved amount and transitions wallet to CLOSED without blocking. Not implemented in v1. | v2 only — not a live runtime check in v1 build. |
| INV-PS-16 | Withdrawals are allowed only on system-defined fixed days per week (PA_WITHDRAWAL_DAYS / P175). Outside these days, withdrawal requests are rejected. No exceptions. No override path. | `guardWithdrawalWindow()` | Called at top of withdrawal command handler. Checks current date against P175 list. | (A) Reject. Return 422 + ERR_WITHDRAWAL_WINDOW_CLOSED + next_withdrawal_day in response body. No state change. |
| INV-PS-17 | Every withdrawal passes through exactly three states: INITIATED → COMPLETED or FAILED. No other terminal states. No state skipping. Amount reserved on INITIATED, released on FAILED, settled on COMPLETED. | `guardWithdrawalThreeStateLifecycle()` | State machine in withdrawal handler enforces this sequence. No direct write to COMPLETED/FAILED without prior INITIATED record. | (A) Reject invalid transition. ERR_WITHDRAWAL_STATE_SKIP. Return 422. |
| INV-PS-18 | Any withdrawal remaining in INITIATED state beyond P192 (PA_WITHDRAWAL_TIMEOUT) must be forced to FAILED. System emits WITHDRAWAL_FAILED with failure_reason=TIMEOUT. Reserved amount released. No indefinite INITIATED state permitted. | `guardWithdrawalTimeoutEnforcement()` | withdrawal_timeout_check timer fires every 30 minutes. Scans all INITIATED withdrawals. Forces FAILED + emits WITHDRAWAL_FAILED for any beyond P192. | (B) Publish WITHDRAWAL_FAILED (failure_reason=TIMEOUT) + release reserved amount. State → FAILED. |
| INV-PS-19 | Wallet-to-deposit transfer must execute as a single atomic transaction. No intermediate state where funds exist in neither ledger or both ledgers simultaneously. Both entries share correlation_id. | `guardCrossLedgerAtomicity()` | Wallet debit (NETBOX_SECURITY_DEDUCTION) and deposit credit (SECURITY_FROM_WALLET) write in same transaction. Correlation_id set before write. | (B) If transaction fails → both entries rolled back. LOG_CROSS_LEDGER_ATOMICITY_FAILURE. |
| INV-PS-20 | Cross-ledger transfer is permitted only when wallet state = ACTIVE. Blocked in HOLD, FROZEN, SETTLING, CLOSED. No override path. | `guardCrossLedgerWalletState()` | Called at top of cross-ledger transfer command handler. | (A) Reject. Return 422 + ERR_CROSS_LEDGER_BLOCKED + current wallet_state. |
| INV-PS-21 | Every withdrawal state transition must emit its corresponding canonical event (WITHDRAWAL_INITIATED, WITHDRAWAL_COMPLETED, WITHDRAWAL_FAILED). No silent state changes. Event emission is atomic with state transition. | `guardWithdrawalEventCompleteness()` | Each withdrawal state write and corresponding event publication are in same transaction. | (B) If event publication fails → transaction rolls back. No silent withdrawal state changes. |

---

## §2 — Boundary Prohibitions

| This service must NEVER: | Architectural reason |
|---|---|
| Read directly from another service's database | Each service owns a dedicated database instance. Access controls enforce network-level isolation. Cross-database reads are architecturally prohibited. |
| Make direct HTTP calls to adjacent services bypassing HttpRoutingPublisher | All cross-service event dispatch goes through HttpRoutingPublisher. Direct HTTP calls bypass Permit.io authorization, bypass the routing registry, and create hidden coupling. |
| Emit an event it does not own per ESR Event Authority Registry | Event authority is fixed — every event has exactly one authoritative emitter. |
| Publish a domain event outside an atomic transaction boundary | Event publication MUST be atomic with state write — both commit or both roll back. Publishing outside this boundary breaks the outbox guarantee. |
| Write to another service's state store | Domain ownership is absolute. Each service's database is exclusively accessible to that service. |
| Write back to Compensation OS (no entitlement modification) | Payment OS is downstream of Compensation. INV-PAY-11 + OS §7.3. |
| Write back to Quality OS, Enforcement OS, or Demand & Allocation OS | OS §7.3 write-back prohibition — Payment OS never influences upstream posture or routing. |
| Apply discretionary corrections, rounding, or adjustments | INV-PAY-05. Every mutation references a locked source signal. |
| Recover previously withdrawn funds retroactively | INV-PS-13. No clawback path exists. Corrections are forward-effective only. |
| Estimate custody value or impute missing asset signals | OS §6.5. PS waits for CUSTODY_CONFIRMED or ASSET_LIABILITY_SETTLED. Never estimates. |

---

## §2B — Dependency Declaration

**This service is allowed to depend on:**

| Dependency | Type | Purpose |
|---|---|---|
| Domain Event Publisher | Infrastructure | Publish domain events atomically with state write. Both the event record and state write commit or roll back together. |
| HttpRoutingPublisher (shared library) | Infrastructure | Cross-service event dispatch. Reads routing rules from Redis registry. Checks Permit.io authorization. Makes HTTP calls to target services after transaction commits. Business code does not call this directly. |
| ServiceAuthorizationFilter (shared library) | Infrastructure | Inbound request authorization. Every incoming HTTP request verified against Permit.io before the controller handles it. |
| Own database instance (own only) | Infrastructure | Read/write own state store, event publication table, idempotency store. No other service's database. |
| Redis routing registry (read-only) | Infrastructure | HttpRoutingPublisher reads routing rules. This service does not write to Redis. |
| Schema Registry | Infrastructure | HttpRoutingPublisher validates event payloads at runtime before dispatch. Automatic — business code does not call directly. |
| Permit.io PDP | Infrastructure | ServiceAuthorizationFilter makes authorization checks. |
| Clock / scheduler | Infrastructure | Required for withdrawal_timeout_check timer (P192 enforcement) and for validating PA_WITHDRAWAL_DAYS (P175) day-of-week check. |

**This service must NOT depend on:**

| Prohibited dependency | Reason |
|---|---|
| Other service databases (direct connection) | Architectural prohibition — enforced by database access controls |
| Direct HTTP client called outside HttpRoutingPublisher | Must go via HttpRoutingPublisher for routing registry + Permit.io enforcement |
| Kafka / EventBridge / any message bus | Architecture uses event outbox + HTTP. No message bus. |
| External banking gateway (direct connection) | Banking confirmation handled by withdrawal_batch_processor internally. PS never calls a banking gateway directly. All banking-rail interaction is encapsulated in the batch processor scheduled job. |

---

## §2C — Approved Inputs

| Input type | Specific input | Source | Notes |
|---|---|---|---|
| HTTP command (external) | POST /withdrawals | CSP via API Gateway | Authenticated via JWT/OAuth. Creates a withdrawal_request (internal orchestration state REQUESTED). No wallet mutation at this point. |
| HTTP command (external) | POST /cross-ledger-transfer | CSP via API Gateway | Authenticated via JWT/OAuth. Wallet-to-deposit transfer (§4.6). |
| HTTP event dispatch (internal) | SETTLEMENT_LOCKED | CS via HttpRoutingPublisher | Primary settlement execution trigger. |
| HTTP event dispatch (internal) | COMP_POSTURE_CHANGED | CS via HttpRoutingPublisher | Drives wallet state transitions. |
| HTTP event dispatch (internal) | SETTLEMENT_CORRECTION_ISSUED | CS via HttpRoutingPublisher | Forward-effective correction entry. |
| HTTP event dispatch (internal) | COMP_INTERVENTION_SUPPORT_CREATED | CS via HttpRoutingPublisher | Intervention support credit to wallet. |
| HTTP event dispatch (internal) | CUSTODY_CARRY_FEE_ACCRUED | ACS via HttpRoutingPublisher | Carry fee debit input. Formula: `amount_paise = total_accrual_units × RC-03` (SPR v1.17 RC_CARRY_FEE_RATE_PER_DAY). |
| HTTP event dispatch (internal) | CUSTODY_CONDITION_CLASSIFIED | ACS via HttpRoutingPublisher | DAMAGED / LOST → deposit ledger DAMAGE_CLAIM / LOSS_RECOVERY entry. |
| HTTP event dispatch (internal) | CUSTODY_STATE_CHANGED | ACS via HttpRoutingPublisher | RETURNED → deposit DEVICE_RETURN_CREDIT. WRITTEN_OFF → write-off liability processing. |
| HTTP event dispatch (internal) | CUSTODY_CONFIRMED | ACS via HttpRoutingPublisher | All devices resolved — gates Tranche 2 execution. |
| HTTP event dispatch (internal) | DEVICE_WRITE_OFF_CONFIRMED | ACS via HttpRoutingPublisher | Write-off liability settlement. Carries total_liability, deposit_forfeited, residual (in units — PS converts to paise via Rate Card). Sets custody_resolved if satisfies_custody_gate=true. |
| HTTP event dispatch (internal) | EXIT_TRIGGER_SETTLEMENT | XS via HttpRoutingPublisher | Exit settlement trigger — TRANCHE_1 or TRANCHE_2. |
| Scheduled job | withdrawal_batch_processor | Internal scheduler | Runs on each withdrawal day (PA_WITHDRAWAL_DAYS, P175). Picks up QUEUED withdrawal_requests, creates withdrawal_executions (INITIATED), submits to banking rail, handles COMPLETED/FAILED callbacks. |
| Scheduled timer | withdrawal_timeout_check | Internal scheduler | Every 30 minutes. Scans INITIATED withdrawal_executions. Forces FAILED for any beyond P192 (PA_WITHDRAWAL_TIMEOUT). |

**Timer / Scheduler Detail:**

| Timer name | Trigger condition | Interval / schedule | Event emitted on fire | Idempotency key | Guard (skip if) |
|---|---|---|---|---|---|
| withdrawal_batch_processor | Withdrawal day (today in PA_WITHDRAWAL_DAYS). Any withdrawal_request in QUEUED state. | Runs once per withdrawal day at batch time. Scans QUEUED requests for current day. | WITHDRAWAL_INITIATED (on execution creation) | withdrawal_request_id + batch_date | Skip if request no longer QUEUED (already processed or rejected). Settlement must complete before batch opens (settlement ordering rule per OS §4.4). |
| withdrawal_timeout_check | Any withdrawal_execution in state=INITIATED with initiated_at older than PA_WITHDRAWAL_TIMEOUT (P192, default 24 hours) from current time | Every 30 minutes — scans all eligible rows | WITHDRAWAL_FAILED (failure_reason=TIMEOUT) | withdrawal_id + TIMEOUT_CHECK + date_hour | Skip if execution no longer in INITIATED state (state already changed). Log TIMER_STALE_SKIP. |

---

## §3 — State Model

> **AGENT RULE:** Implement exactly these states with exactly these names. No states may be added, merged, renamed, or implied.

This service has two distinct state machines: **Wallet State** (per CSP) and **Withdrawal State** (per withdrawal request).

---

### 3.1 — States

**Wallet States (csp_wallet aggregate):**

| State name (exact) | Meaning | Terminal state? |
|---|---|---|
| ACTIVE | Credits flow. Withdrawals open (subject to withdrawal window and balance gate). Liability auto-adjusts. | No |
| HOLD | Credits flow. Withdrawals blocked. Liability auto-adjusts. Maps to FINANCIAL_HOLD posture. | No |
| FROZEN | Credits accrue (accrual continues). Withdrawals blocked. Liability auto-adjusts. Maps to PAYOUT_FROZEN posture. | No |
| SETTLING | Final settlement sequence in progress. Tranche logic applies. Exit triggered. | No |
| CLOSED | All balances resolved. Ledger archived. Terminal. | Yes |

**Withdrawal States — two-entity model:**

`withdrawal_requests` (internal orchestration — no canonical events, no wallet mutations):

| State name (exact) | Meaning | Terminal state? |
|---|---|---|
| REQUESTED | CSP submitted withdrawal command. Intent recorded. No wallet mutation yet. | No |
| QUEUED | Request validated and queued for batch processing on next withdrawal day. | No |
| REJECTED | Request rejected at command time (invalid day, limit exceeded, insufficient balance, wrong wallet state). | Yes |
| DELAYED | Request delayed — settlement batch in progress at time of submission. Will be processed after settlement completes. Does not consume daily withdrawal count. | No |

`withdrawal_executions` (OS-governed money state — canonical events, wallet mutations):

| State name (exact) | Meaning | Terminal state? |
|---|---|---|
| INITIATED | Batch processor created execution. Amount reserved from AVAILABLE_BALANCE. Clock started (P192 timeout). | No |
| COMPLETED | Banking rail confirmed. Funds transferred. Reserved amount settled. | Yes |
| FAILED | Banking failure, timeout (P192), or freeze intervened. Reserved amount released back to AVAILABLE_BALANCE. | Yes |

---

### 3.2 — Allowed Transitions

**Wallet State Transitions:**

| From state | To state | Trigger event / command | Guard condition | Guard failure behavior |
|---|---|---|---|---|
| ACTIVE | HOLD | COMP_POSTURE_CHANGED (newPosture=FINANCIAL_HOLD) | csp_wallet exists for csp_id. Current state = ACTIVE. | Return 422 + LOG_UNEXPECTED_WALLET_STATE. No state change. |
| HOLD | ACTIVE | COMP_POSTURE_CHANGED (newPosture=FULL or BONUS_SUSPENDED) | csp_wallet exists. Current state = HOLD. | Return 422 + LOG_UNEXPECTED_WALLET_STATE. No state change. |
| ACTIVE | FROZEN | COMP_POSTURE_CHANGED (newPosture=PAYOUT_FROZEN) | csp_wallet exists. Current state = ACTIVE. | Return 422 + LOG_UNEXPECTED_WALLET_STATE. |
| HOLD | FROZEN | COMP_POSTURE_CHANGED (newPosture=PAYOUT_FROZEN) | csp_wallet exists. Current state = HOLD. | Return 422 + LOG_UNEXPECTED_WALLET_STATE. |
| FROZEN | ACTIVE | COMP_POSTURE_CHANGED (newPosture=FULL) | csp_wallet exists. Current state = FROZEN. | Return 422 + LOG_UNEXPECTED_WALLET_STATE. |
| ACTIVE | SETTLING | EXIT_TRIGGER_SETTLEMENT (settlement_type=TRANCHE_1) | csp_wallet exists. Current state not already SETTLING or CLOSED. | Return 422 + LOG_UNEXPECTED_EXIT_STATE. |
| HOLD | SETTLING | EXIT_TRIGGER_SETTLEMENT (settlement_type=TRANCHE_1) | csp_wallet exists. Current state not already SETTLING or CLOSED. | Return 422 + LOG_UNEXPECTED_EXIT_STATE. |
| FROZEN | SETTLING | EXIT_TRIGGER_SETTLEMENT (settlement_type=TRANCHE_1) | csp_wallet exists. Current state not already SETTLING or CLOSED. | Return 422 + LOG_UNEXPECTED_EXIT_STATE. |
| SETTLING | CLOSED | EXIT_TRIGGER_SETTLEMENT (settlement_type=TRANCHE_2) — after Tranche 2 execution completes. XS guarantees ordering: XS only sends TRANCHE_2 after CUSTODY_CONFIRMED from ACS. PS 422 is a guardrail for out-of-order arrivals, not the normal path. **P36 forced closure — v2 scope. Not implemented in v1.** OS §4.2 and INV-PS-15 require P36 to bypass custody gate; deferred to v2 per architecture decision (OI-PS-05 RESOLVED). | csp_wallet exists. Current state = SETTLING. custody_resolved = true. | If custody_resolved = false: return 422 + LOG_CUSTODY_NOT_RESOLVED. XS is responsible for not sending TRANCHE_2 until custody resolves. |

**Withdrawal State Transitions (withdrawal_requests — internal orchestration):**

| From state | To state | Trigger event / command | Guard condition | Guard failure behavior |
|---|---|---|---|---|
| — (new) | REQUESTED | POST /withdrawals command | csp_wallet exists. amount > 0. | Return 400 + LOG_PAYLOAD_INVALID on missing fields. |
| REQUESTED | QUEUED | Validation pass at command time | Wallet state = ACTIVE. amount <= AVAILABLE_BALANCE. withdrawals_today < PA_MAX_WITHDRAWALS_PER_DAY (P176). Settlement batch not in progress. | → REJECTED if wallet not ACTIVE or balance insufficient. → DELAYED if settlement in progress. |
| REQUESTED | REJECTED | Validation fail at command time | Any guard fails (wrong day handled at batch time, not command time) | Return 422 with specific error: ERR_WALLET_NOT_ACTIVE / ERR_INSUFFICIENT_BALANCE / ERR_WITHDRAWAL_DAILY_LIMIT. |
| REQUESTED | DELAYED | Settlement batch in progress at command time | reserved_for_settlement updating | Return 202 + {status: DELAYED}. Does not consume daily count. Processed after settlement. |
| QUEUED | INITIATED | withdrawal_batch_processor runs on withdrawal day | withdrawal_execution created by batch. Today in PA_WITHDRAWAL_DAYS (P175). Wallet state = ACTIVE at batch evaluation time (no FREEZE check at REQUESTED time — only at batch time). **Implementation note:** If wallet is FROZEN at batch evaluation time, QUEUED request is moved to REJECTED (failure_reason=WALLET_NOT_ACTIVE_AT_BATCH_TIME). Per OS §5.1: "no queued intent survives freeze." No WITHDRAWAL_INITIATED emitted for rejected batch requests. | Skip if today not a withdrawal day: LOG_BATCH_SKIP_NOT_WITHDRAWAL_DAY. If wallet FROZEN at batch time: move to REJECTED, LOG_BATCH_SKIP_WALLET_FROZEN. |

**Withdrawal State Transitions (withdrawal_executions — OS-governed):**

| From state | To state | Trigger event / command | Guard condition | Guard failure behavior |
|---|---|---|---|---|
| — (new) | INITIATED | withdrawal_batch_processor creates execution | Linked withdrawal_request in QUEUED state. Amount <= AVAILABLE_BALANCE at batch time. | Skip request if balance insufficient at batch time — move request to REJECTED. |
| INITIATED | COMPLETED | Banking rail callback (handled by batch processor) | withdrawal_execution exists in INITIATED state. | LOG_WITHDRAWAL_NOT_INITIATED. |
| INITIATED | FAILED | Banking rail failure OR withdrawal_timeout_check timer (failure_reason=TIMEOUT) OR COMP_POSTURE_CHANGED to FROZEN (failure_reason=FREEZE_INTERVENED) | withdrawal_execution exists in INITIATED state. | LOG_WITHDRAWAL_NOT_INITIATED. |

---

### 3.3 — State Store Schema

**Table: csp_wallet**

| Field name | Type | Required | Mutable? | Description |
|---|---|---|---|---|
| csp_id | UUID | Yes | No | CSP identifier. Primary key. |
| wallet_state | Enum: ACTIVE/HOLD/FROZEN/SETTLING/CLOSED | Yes | Yes | Current wallet state. Driven by COMP_POSTURE_CHANGED and EXIT_TRIGGER_SETTLEMENT only. |
| previous_wallet_state | Enum: ACTIVE/HOLD/FROZEN/SETTLING/CLOSED | No | Yes | State before last transition. Audit trail. |
| wallet_balance_paise | Long | Yes | Yes | Total ledger balance — all credits minus all debits. Must be >= 0 at all times (INV-PAY-02). |
| reserved_for_settlement_paise | Long | Yes | Yes | Amount reserved for current settlement cycle. Set atomically on SETTLEMENT_LOCKED. Zero outside settlement cycle. |
| liability_balance_paise | Long | Yes | Yes | Outstanding liability balance. Separate ledger. Must be >= 0. |
| withdrawals_today | Integer | Yes | Yes | Count of completed + initiated withdrawals on current calendar day. Reset to 0 at start of each new calendar day. |
| last_withdrawal_day | Date | No | Yes | Calendar date of last withdrawal attempt (used for daily counter reset logic). |
| custody_resolved | Boolean | Yes | Yes | Set to true when CUSTODY_CONFIRMED or all devices WRITTEN_OFF. Gates Tranche 2 execution. |
| created_at | ISO-8601 UTC | Yes | No | Wallet creation timestamp. |
| updated_at | ISO-8601 UTC | Yes | Yes | Last state/balance update timestamp. |

**Table: withdrawal_requests** (internal orchestration — no canonical events, no wallet mutations)

| Field name | Type | Required | Mutable? | Description |
|---|---|---|---|---|
| withdrawal_request_id | UUID | Yes | No | Primary key. System-generated. |
| csp_id | UUID | Yes | No | CSP who submitted. Foreign reference to csp_wallet. |
| amount_paise | Long | Yes | No | Requested withdrawal amount. |
| request_status | Enum: REQUESTED/QUEUED/REJECTED/DELAYED | Yes | Yes | Internal orchestration state. No canonical events emitted on transitions here. |
| previous_request_status | Enum | No | Yes | Status before last change. |
| idempotency_token | UUID | Yes | No | Client-supplied dedup key from POST /withdrawals. UNIQUE constraint. |
| withdrawal_id | UUID | No | Yes | Set when batch processor creates a withdrawal_execution. Null until then. |
| requested_at | ISO-8601 UTC | Yes | No | When CSP submitted command. |
| updated_at | ISO-8601 UTC | Yes | Yes | Last update timestamp. |

**Table: withdrawal_executions** (OS-governed money state — canonical events, wallet mutations)

| Field name | Type | Required | Mutable? | Description |
|---|---|---|---|---|
| withdrawal_id | UUID | Yes | No | Primary key. Generated by batch processor. |
| withdrawal_request_id | UUID | Yes | No | FK to withdrawal_requests. |
| csp_id | UUID | Yes | No | CSP. Foreign reference to csp_wallet. |
| amount_paise | Long | Yes | No | Execution amount. Always positive. Immutable after INITIATED. |
| execution_status | Enum: INITIATED/COMPLETED/FAILED | Yes | Yes | OS-governed money state. |
| previous_execution_status | Enum | No | Yes | Status before last transition. |
| failure_reason | Enum: BANKING_FAILURE/TIMEOUT/FREEZE_INTERVENED | No | Yes | Set on FAILED. Null otherwise. |
| bank_reference | String | No | Yes | Banking rail transaction reference. Set at COMPLETED. |
| initiated_at | ISO-8601 UTC | Yes | No | When batch created this execution and reserved amount. |
| completed_at | ISO-8601 UTC | No | Yes | Set when COMPLETED. |
| failed_at | ISO-8601 UTC | No | Yes | Set when FAILED. |
| version | Integer | Yes | Yes | Optimistic lock version. Default 0. Prevents concurrent mutation. |
| updated_at | ISO-8601 UTC | Yes | Yes | Last update timestamp. |

**Table: wallet_ledger_entry**

| Field name | Type | Required | Mutable? | Description |
|---|---|---|---|---|
| entry_id | UUID | Yes | No | Primary key. |
| csp_id | UUID | Yes | No | CSP this entry belongs to. |
| entry_type | String | Yes | No | Type of mutation. Valid values: SETTLEMENT_CREDIT, CARRY_FEE_DEBIT, LIABILITY_AUTO_ADJUST, CROSS_LEDGER_DEBIT, CORRECTION. No other entry types permitted in v1 — all trigger sources are declared in §2C. |
| amount_paise | Long | Yes | No | Always positive. Direction encoded by entry_type. |
| direction | Enum: CREDIT/DEBIT | Yes | No | Explicit direction. |
| wallet_balance_after_paise | Long | Yes | No | Wallet balance snapshot after this entry. |
| source_event_id | UUID | Yes | No | event_id of the inbound event that caused this mutation. |
| source_event_type | String | Yes | No | Event type of source event. |
| cycle_id | String | No | No | Settlement cycle reference if this entry is cycle-bound. |
| correction_ref | UUID | No | No | References original entry_id if this is a correction. |
| entry_sequence | Long | Yes | No | Monotonically increasing per csp_id. |
| created_at | ISO-8601 UTC | Yes | No | Immutable. |

**Table: deposit_ledger_entry**

| Field name | Type | Required | Mutable? | Description |
|---|---|---|---|---|
| entry_id | UUID | Yes | No | Primary key. |
| csp_id | UUID | Yes | No | CSP this entry belongs to. |
| entry_type | Enum: INITIAL_DEPOSIT/DEVICE_ISSUED/DEVICE_RETURN_CREDIT/DAMAGE_CLAIM/LOSS_RECOVERY/SETTLEMENT_RELEASE/SECURITY_PAID/SECURITY_FROM_WALLET | Yes | No | Deposit ledger entry type per OS §7.2. |
| amount_paise | Long | Yes | No | Always positive. Direction encoded by entry_type. |
| netbox_id | UUID | No | No | Required for DEVICE_ISSUED, DEVICE_RETURN_CREDIT, DAMAGE_CLAIM, LOSS_RECOVERY. |
| condition_ref | String | No | No | Required for DAMAGE_CLAIM and LOSS_RECOVERY. References CUSTODY_CONDITION_CLASSIFIED event_id. |
| current_ledger_balance_paise | Long | Yes | No | Running deposit pool balance after this entry. |
| credited_balance_paise | Long | Yes | No | Total DEVICE_RETURN_CREDIT entries accrued — locked until F&F. |
| claimed_balance_paise | Long | Yes | No | Total DAMAGE_CLAIM + LOSS_RECOVERY entries. |
| cash_status | Enum: PENDING_SETTLEMENT/SETTLED | Yes | No | Cash movement status per INV-PS-09. |
| devices_issued | Integer | Yes | No | Cumulative devices issued at time of entry. |
| devices_returned | Integer | Yes | No | Cumulative devices returned at time of entry. |
| devices_pending | Integer | Yes | No | Devices not yet returned at time of entry. |
| entry_sequence | Long | Yes | No | Monotonically increasing per csp_id. |
| correction_ref | Long | No | No | References entry_sequence of original if correction. |
| cross_ledger_ref | UUID | No | No | Required for SECURITY_FROM_WALLET. References correlation_id linking deposit credit to wallet debit. |
| source_event_id | UUID | Yes | No | event_id of inbound event that caused this entry. |
| created_at | ISO-8601 UTC | Yes | No | Immutable. |

**Table: settlement_record**

| Field name | Type | Required | Mutable? | Description |
|---|---|---|---|---|
| settlement_id | UUID | Yes | No | Primary key. |
| csp_id | UUID | Yes | No | CSP for this settlement. |
| cycle_id | String | Yes | No | Canonical cycle identifier from SETTLEMENT_LOCKED. |
| locked_amount_paise | Long | Yes | No | Immutable locked amount from SETTLEMENT_LOCKED. |
| entitlement_breakdown | JSON | Yes | No | Breakdown object: {connection_credit, excellence_bonus, intervention_support, carry_fee_debit, net_amount}. |
| status | Enum: PENDING/EXECUTING/SETTLED/FAILED | Yes | Yes | Settlement execution status. |
| executed_amount_paise | Long | No | Yes | Set when SETTLED. |
| settlement_type | Enum: REGULAR/EXIT_TRANCHE_1/EXIT_TRANCHE_2 | Yes | No | Type of settlement. |
| exit_financial_status | Enum: CLEAN/RESIDUAL_DUE/WRITTEN_OFF | No | Yes | Set for EXIT_TRANCHE_2 settlements only. |
| residual_amount_paise | Long | No | Yes | POST_EXIT_RECOVERABLE_DUE amount. Set when exitFinancialStatus=RESIDUAL_DUE. |
| locked_at | ISO-8601 UTC | Yes | No | Timestamp from SETTLEMENT_LOCKED payload. |
| executed_at | ISO-8601 UTC | No | Yes | Set when execution completes. |
| previous_status | Enum: PENDING/EXECUTING/SETTLED/FAILED | No | Yes | Status before last change. |
| updated_at | ISO-8601 UTC | Yes | Yes | Last update timestamp. |

**Row-level audit trigger:** Yes — csp_wallet and withdrawal_request require audit triggers per Backend Architecture v2.0 §4.2. Ledger tables (wallet_ledger_entry, deposit_ledger_entry) are immutable — no update/delete, append-only, no audit trigger required.

---

### 3.4 — Parameter Bindings

**Owned parameters (defined in Payment & Settlement OS v1.8):**

| P-number | Name | Type | Default | Owner OS | Used in | Description |
|---|---|---|---|---|---|---|
| P158 | `PA_SETTLEMENT_RESERVE_MODE` | Enum: PROVISIONAL/STRICT | PROVISIONAL | Payment OS v1.8 | §3.2 SETTLEMENT_LOCKED handler — reservation mode logic | v1 implements PROVISIONAL only (reserve on SETTLEMENT_LOCKED). STRICT mode deferred to v2. |
| P175 | `PA_WITHDRAWAL_DAYS` | List of Enum: MON/TUE/WED/THU/FRI/SAT/SUN | [TUESDAY, FRIDAY] | Payment OS v1.8 | §3.2 withdrawal guard, §6 withdrawal command | Fixed days of the week when withdrawals are permitted. Checked against current calendar date. |
| P176 | `PA_MAX_WITHDRAWALS_PER_DAY` | Integer | 1 | Payment OS v1.8 | §3.2 withdrawal guard, §6 withdrawal command | Maximum withdrawal transactions per CSP per withdrawal day. Checked against withdrawals_today. |
| P192 | `PA_WITHDRAWAL_TIMEOUT` | Integer (hours) | 24 | Payment OS v1.8 | §2C timer, §3.2 INITIATED→FAILED transition, §1 INV-PS-18 | Max hours a withdrawal can remain INITIATED before forced to FAILED by timer. |

**External reads (Rate Card parameters — owned by Commercial Governance, consumed by PS for monetary computation):**

| P-number | Name | Owner | Used in | How consumed |
|---|---|---|---|---|
| RC-03 | `RC_CARRY_FEE_RATE_PER_DAY` | Commercial Governance | §5 CUSTODY_CARRY_FEE_ACCRUED — amount computation | Loaded from config. `amount_paise = total_accrual_units × RC-03`. |
| RC-04 | `RC_DEPOSIT_CLAIM_FACTOR_FUNCTIONAL` | Commercial Governance | §5 CUSTODY_STATE_CHANGED (RETURNED) — DEVICE_RETURN_CREDIT amount | `credit_amount = RC-07 × RC-04`. Default 1.0 = full deposit per device. |
| RC-05 | `RC_DEPOSIT_CLAIM_FACTOR_DAMAGED` | Commercial Governance | §5 CUSTODY_CONDITION_CLASSIFIED (DAMAGED) — DAMAGE_CLAIM amount | `claim_amount = RC-07 × RC-05`. |
| RC-06 | `RC_DEPOSIT_CLAIM_FACTOR_LOST` | Commercial Governance | §5 CUSTODY_CONDITION_CLASSIFIED (LOST) — LOSS_RECOVERY amount | `recovery_amount = RC-07 × RC-06`. Default 0.0 = full deposit forfeited. |
| RC-07 | `RC_DEPOSIT_AMOUNT_PER_NETBOX` | Commercial Governance | §5 deposit entry amount computation for all device-level entries | Security deposit amount per NetBox device. Loaded from config. |

All RC parameters are Tier 1 (Constitutional). Changes require founder decision. PS must not hardcode any RC value. Parameter version ID must be stored in all deposit ledger entries for deterministic replay (SPR governance rule 8).

---

## §4 — Event Emission Rules

> **BASE ENVELOPE NOTE:** All events below include the standard CEF base envelope (eventId, aggregateType, correlationId, causationId, actor, occurredAt) per CEF v1.0 Section 1. These fields are **not repeated in the payload tables below** — they apply uniformly to every event. Payload tables list only ESR-registered payload fields. Any field not in ESR's payload table for that event must not be added.

### Event: DEPOSIT_BALANCE_UPDATED

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **REPLAY-SAFE** — re-processing produces same deposit ledger state. No external side effects. |
| Authorised emitter | This service — Payment Service (PS). Confirmed ESR v2.19 §3.10. |
| Domain event name | DepositBalanceUpdated |
| Trigger condition | Any deposit ledger mutation: INITIAL_DEPOSIT, DEVICE_ISSUED, DEVICE_RETURN_CREDIT, DAMAGE_CLAIM, LOSS_RECOVERY, SETTLEMENT_RELEASE, SECURITY_PAID, SECURITY_FROM_WALLET. One event per deposit ledger entry. INV-PS-08. |
| Idempotency key | csp_id + entry_sequence |
| Emit timing | **TRANSACTIONAL** — published atomically with deposit_ledger_entry insert. Both commit or roll back together. |
| Routing targets (assertion) | projection layer (CSP_EARNINGS_VIEW deposit ledger display). No other services are required consumers per ESR v2.19. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | Must match csp_wallet.csp_id |
| entry_type | Enum: INITIAL_DEPOSIT/DEVICE_ISSUED/DEVICE_RETURN_CREDIT/DAMAGE_CLAIM/LOSS_RECOVERY/SETTLEMENT_RELEASE/SECURITY_PAID/SECURITY_FROM_WALLET | Yes | Must be one of the 8 ESR-registered entry types. No other values permitted. |
| amount | Integer (paise) | Yes | Must be > 0 |
| netbox_id | UUID | Conditional | Required for DEVICE_ISSUED, DEVICE_RETURN_CREDIT, DAMAGE_CLAIM, LOSS_RECOVERY |
| condition_ref | String | Conditional | Required for DAMAGE_CLAIM and LOSS_RECOVERY. References CUSTODY_CONDITION_CLASSIFIED event_id. |
| current_ledger_balance | Integer (paise) | Yes | Running balance after entry. Must be >= 0 after debit. |
| credited_balance | Integer (paise) | Yes | Cumulative DEVICE_RETURN_CREDIT total |
| claimed_balance | Integer (paise) | Yes | Cumulative DAMAGE_CLAIM + LOSS_RECOVERY total |
| cash_status | Enum: PENDING_SETTLEMENT/SETTLED | Yes | SETTLED only on SETTLEMENT_RELEASE per INV-PS-09 |
| devices_issued | Integer | Yes | Cumulative |
| devices_returned | Integer | Yes | Cumulative |
| devices_pending | Integer | Yes | Cumulative |
| entry_sequence | Integer | Yes | Monotonically increasing per csp_id |
| correction_ref | Integer | Conditional | Required when correcting a prior entry. References entry_sequence of original. |
| cross_ledger_ref | UUID | Conditional | Required for SECURITY_FROM_WALLET. References correlation_id linking deposit credit to wallet debit. |
| updated_at | ISO-8601 UTC | Yes | Timestamp of ledger entry |

---

### Event: SETTLEMENT_EXECUTION_COMPLETE

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **REPLAY-SAFE** — settlement record already committed. Re-processing produces same outcome. |
| Authorised emitter | This service — Payment Service (PS). Confirmed ESR v2.19 §3.10. |
| Domain event name | SettlementExecutionComplete |
| Trigger condition | Settlement execution completes: (1) After SETTLEMENT_LOCKED processed and wallet credited. (2) After EXIT_TRIGGER_SETTLEMENT TRANCHE_1 processed. (3) After EXIT_TRIGGER_SETTLEMENT TRANCHE_2 processed (wallet → CLOSED). |
| Idempotency key | csp_id + settlement_id |
| Emit timing | **TRANSACTIONAL** — published atomically with settlement_record status → SETTLED write. |
| Routing targets (assertion) | XS (req), CS (req), projection layer (non-required). Per ESR v2.19 §3.10. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| cspId | UUID | Yes | Must match csp_wallet.csp_id |
| settlementId | UUID | Yes | settlement_record.settlement_id |
| exitFinancialStatus | Enum: CLEAN/RESIDUAL_DUE/WRITTEN_OFF | Yes | CLEAN for regular settlements. RESIDUAL_DUE or WRITTEN_OFF for exit settlements with unresolved amounts. |
| settledAmount | Integer (paise) | Yes | Actual amount settled |
| residualAmount | Integer (paise) | Yes | POST_EXIT_RECOVERABLE_DUE amount. Zero for regular settlements. |
| completedAt | ISO-8601 UTC | Yes | Timestamp of execution completion |

---

### Event: LIABILITY_AUTO_ADJUSTED

| Field | Value |
|---|---|
| Classification | **INTERNAL** — service-only. Must NOT be dispatched via HttpRoutingPublisher. Does not appear in routing registry. |
| Replay safety | **REPLAY-SAFE** — liability ledger state reconstructible from ordered replay per csp_id. |
| Authorised emitter | This service — Payment Service (PS). Confirmed ESR v2.19 §3.10. |
| Domain event name | LiabilityAutoAdjusted |
| Trigger condition | Any incoming credit that is fully or partially applied to reduce outstanding liability_balance before flowing to wallet_balance. Emitted per adjustment operation. |
| Idempotency key | source_credit_event_id + csp_id |
| Emit timing | **TRANSACTIONAL** — published atomically with liability_balance update and wallet_ledger_entry insert. |
| Routing targets (assertion) | None — INTERNAL. No external routing. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | CSP whose liability was auto-adjusted |
| source_credit_event_id | UUID | Yes | event_id of incoming credit that triggered this adjustment |
| adjusted_amount | Integer (paise) | Yes | Amount drained from incoming credit to liability. > 0. |
| liability_before | Integer (paise) | Yes | Liability balance before adjustment. |
| liability_after | Integer (paise) | Yes | Liability balance after adjustment. >= 0. |
| adjusted_at | ISO-8601 UTC | Yes | Timestamp of adjustment |

---

### Event: WITHDRAWAL_INITIATED

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **SIDE-EFFECT-SENSITIVE** — amount reservation is an external-visible state change. Idempotency key (withdrawal_id) must be checked before any reservation. |
| Authorised emitter | This service — Payment Service (PS). Confirmed ESR v2.19 §3.10. |
| Domain event name | WithdrawalInitiated |
| Trigger condition | withdrawal_batch_processor creates withdrawal_execution for a QUEUED withdrawal_request on a withdrawal day (PA_WITHDRAWAL_DAYS). Execution enters INITIATED state. Amount reserved from AVAILABLE_BALANCE. Atomic with withdrawal_execution insert and reservation write. INV-PS-21. |
| Idempotency key | withdrawal_id |
| Emit timing | **TRANSACTIONAL** — published atomically with withdrawal_execution insert and wallet_balance reservation update. |
| Routing targets (assertion) | projection layer (non-required — CSP App withdrawal status display). Per ESR v2.19 §3.10. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | CSP who initiated |
| withdrawal_id | UUID | Yes | Unique per withdrawal execution. Primary idempotency anchor. |
| amount | Integer (paise) | Yes | Must be > 0 and <= AVAILABLE_BALANCE at time of initiation |
| wallet_balance_before | Integer (paise) | Yes | wallet_balance_paise before reservation |
| available_balance_after | Integer (paise) | Yes | AVAILABLE_BALANCE after reservation (wallet_balance - reserved_for_settlement - amount) |
| initiated_at | ISO-8601 UTC | Yes | Timestamp of initiation |

---

### Event: WITHDRAWAL_COMPLETED

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **SIDE-EFFECT-SENSITIVE** — banking transfer is external. Idempotency guard on batch processor completion path: withdrawal_id checked against withdrawal_executions before any COMPLETED transition. |
| Authorised emitter | This service — Payment Service (PS). Confirmed ESR v2.19 §3.10. |
| Domain event name | WithdrawalCompleted |
| Trigger condition | withdrawal_batch_processor receives banking rail confirmation. withdrawal_execution transitions INITIATED → COMPLETED. INV-PS-21. |
| Idempotency key | withdrawal_id |
| Emit timing | **TRANSACTIONAL** — published atomically with withdrawal_execution state → COMPLETED write and wallet_balance final debit. |
| Routing targets (assertion) | projection layer (non-required), Notification Service (non-required). Per ESR v2.19 §3.10. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | CSP whose withdrawal completed |
| withdrawal_id | UUID | Yes | Must match existing INITIATED withdrawal_execution |
| amount | Integer (paise) | Yes | Must match amount from WITHDRAWAL_INITIATED |
| wallet_balance_after | Integer (paise) | Yes | wallet_balance_paise after final debit |
| completed_at | ISO-8601 UTC | Yes | Timestamp of banking confirmation |

---

### Event: WITHDRAWAL_FAILED

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **REPLAY-SAFE** — releasing reserved amount is idempotent (FAILED is terminal; duplicate fires produce 200 from idempotency check). |
| Authorised emitter | This service — Payment Service (PS). Confirmed ESR v2.19 §3.10. |
| Domain event name | WithdrawalFailed |
| Trigger condition | Banking failure (batch processor receives negative rail response) OR P192 timeout enforced by withdrawal_timeout_check timer OR COMP_POSTURE_CHANGED to FROZEN while INITIATED. withdrawal_execution → FAILED. Reserved amount released. INV-PS-21. |
| Idempotency key | withdrawal_id + failure_reason |
| Emit timing | **TRANSACTIONAL** — published atomically with withdrawal_execution state → FAILED write and wallet_balance reservation release. |
| Routing targets (assertion) | projection layer (non-required), Notification Service (non-required). Per ESR v2.19 §3.10. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | CSP whose withdrawal failed |
| withdrawal_id | UUID | Yes | Must match existing INITIATED withdrawal_execution |
| amount | Integer (paise) | Yes | Must match amount from WITHDRAWAL_INITIATED |
| failure_reason | Enum: BANKING_FAILURE/TIMEOUT/FREEZE_INTERVENED | Yes | TIMEOUT = P192 exceeded. FREEZE_INTERVENED = posture changed to FROZEN while INITIATED. |
| wallet_balance_after | Integer (paise) | Yes | wallet_balance_paise after reserved amount released |
| failed_at | ISO-8601 UTC | Yes | Timestamp of failure |

---

### Event: ASSET_LIABILITY_SETTLED

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **REPLAY-SAFE** — write-off settlement is idempotent per netbox_id. |
| Authorised emitter | This service — Payment Service (PS). Confirmed ESR v2.19 §3.9 (listed in ACS section — PS is the authoritative emitter). |
| Domain event name | AssetLiabilitySettled |
| Trigger condition | DEVICE_WRITE_OFF_CONFIRMED received from ACS. PS computes unit-to-paise conversion (RC-07), applies deposit forfeiture toward liability, records residual. Emits ASSET_LIABILITY_SETTLED. Note: CUSTODY_STATE_CHANGED with new_state=WRITTEN_OFF is a no-op — it carries no liability amounts. DEVICE_WRITE_OFF_CONFIRMED is the authoritative write-off signal. |
| Idempotency key | netbox_id + csp_id |
| Emit timing | **TRANSACTIONAL** — published atomically with deposit_ledger_entry write for forfeiture. |
| Routing targets (assertion) | ACS (req — signals write-off settlement complete). Per ESR v2.19 §3.9. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| netbox_id | UUID | Yes | Device whose liability was settled |
| csp_id | UUID | Yes | CSP whose asset liability was settled |
| settlement_type | Enum: WRITE_OFF | Yes | Always WRITE_OFF for non-returned devices |
| deposit_applied | Integer (paise) | Yes | Deposit amount applied toward settlement. >= 0. |
| residual_due | Integer (paise) | Yes | Residual amount still due after deposit application. >= 0. |
| settled_at | ISO-8601 UTC | Yes | Timestamp of settlement |

---

## §5 — Event Consumption Rules

> **AGENT RULE:** Implement an HTTP endpoint for every event listed. For HTTP calls that do not map to a listed endpoint: return 404. Log UNLISTED_EVENT_RECEIVED. Endpoint paths are a CEF/routing concern — not specified here.

---

### Consumed event: SETTLEMENT_LOCKED

| Field | Value |
|---|---|
| Published by | CS (Compensation Service) |
| State derivation | **SEQUENCE-DEPENDENT** — settlement must not execute without SETTLEMENT_LOCKED. Wallet must not be CLOSED. Out-of-order (duplicate cycle_id) → idempotent 200. |
| Authorization | ServiceAuthorizationFilter verifies caller is CS via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | csp_id must exist in csp_wallet. cycle_id must not already exist in settlement_record (idempotency). locked_amount must be > 0. entitlement_breakdown must be present and sum to locked_amount (INV-PS-14). enforcement_posture_at_lock must be non-empty. |
| Action on receipt | (1) Write settlement_record (status=PENDING, settlement_type=REGULAR). (2) Atomically reserve locked_amount as reserved_for_settlement_paise in csp_wallet (INV-PS-12). (3) Execute settlement: apply carry_fee_debit to wallet — if wallet would go below 0, route overflow to liability_balance; apply liability auto-adjust from net credit; credit net_amount to wallet_balance. (4) Write wallet_ledger_entry per debit/credit. (5) Update settlement_record status=SETTLED. (6) Release reserved_for_settlement_paise (set to 0). (7) Publish SETTLEMENT_EXECUTION_COMPLETE + LIABILITY_AUTO_ADJUSTED (if auto-adjust occurred). |
| Guard condition | csp_wallet.wallet_state not CLOSED. cycle_id not already in settlement_record. |
| Guard failure behavior | wallet_state=CLOSED → return 200 (terminal entity — idempotent). Duplicate cycle_id → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Idempotency check | Idempotency store check using event_id before any state write. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. Idempotency check prevents duplicate settlement execution. |

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| csp_id | UUID | Yes |
| cycleId | String | Yes |
| locked_amount | Integer (paise) | Yes |
| locked_at | ISO-8601 UTC | Yes |
| entitlement_breakdown | Object: {connection_credit, excellence_bonus, intervention_support, carry_fee_debit, net_amount} | Yes |
| enforcement_posture_at_lock | String | Yes |

---

### Consumed event: COMP_POSTURE_CHANGED

| Field | Value |
|---|---|
| Published by | CS (Compensation Service) |
| State derivation | **SEQUENCE-DEPENDENT** — wallet state must follow posture sequentially. Unexpected current state (e.g. POSTURE_CHANGED for CLOSED wallet) → 200 idempotent. |
| Authorization | ServiceAuthorizationFilter verifies caller is CS via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | cspId must exist in csp_wallet. newPosture must be in {FULL, BONUS_SUSPENDED, FINANCIAL_HOLD, PAYOUT_FROZEN}. effectiveAt must be non-null. |
| Action on receipt | (1) Map newPosture to wallet_state per OS §4.1 table. (2) Update csp_wallet.wallet_state + previous_wallet_state. (3) If newPosture=PAYOUT_FROZEN: find any INITIATED withdrawals for this csp_id and force them to FAILED (failure_reason=FREEZE_INTERVENED) — emit WITHDRAWAL_FAILED for each. (4) Update updated_at. |
| Guard condition | csp_wallet.wallet_state not CLOSED. Posture-to-state mapping must produce a valid transition (§3.2). |
| Guard failure behavior | wallet_state=CLOSED → return 200 (terminal). Invalid mapping → return 422 + LOG_UNEXPECTED_WALLET_STATE. |
| Idempotency check | Idempotency store check using event_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. Idempotency check prevents duplicate state transitions. |

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| cspId | UUID | Yes |
| previousPosture | Enum: FULL/BONUS_SUSPENDED/FINANCIAL_HOLD/PAYOUT_FROZEN | Yes |
| newPosture | Enum: FULL/BONUS_SUSPENDED/FINANCIAL_HOLD/PAYOUT_FROZEN | Yes |
| postureReason | String | Yes |
| effectiveAt | ISO-8601 UTC | Yes |

---

### Consumed event: SETTLEMENT_CORRECTION_ISSUED

| Field | Value |
|---|---|
| Published by | CS (Compensation Service) |
| State derivation | **TRUTH-DERIVED** — correction applies as a forward-effective entry regardless of current settlement cycle state. |
| Authorization | ServiceAuthorizationFilter verifies caller is CS via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | csp_id must exist in csp_wallet. correction_event_id must be unique (idempotency anchor). original_settlement_ref must reference an existing settlement_record.settlement_id. correction_amount must be non-zero. correction_intent must be PAYABLE or RECOVERY_REQUIRED. |
| Action on receipt | (1) If correction_intent=PAYABLE and correction_amount > 0: credit wallet_balance_paise. Apply liability auto-adjust if liability_balance > 0. Write wallet_ledger_entry (entry_type=CORRECTION). (2) If correction_intent=RECOVERY_REQUIRED and correction_amount < 0: debit wallet_balance_paise (floor Rs.0 per INV-PAY-02). Route overflow to liability_balance. Write wallet_ledger_entry. (3) Emit LIABILITY_AUTO_ADJUSTED if auto-adjust occurred. |
| Guard condition | csp_wallet.wallet_state not CLOSED. correction_event_id not already in idempotency store. |
| Guard failure behavior | wallet_state=CLOSED → return 200. Semantic validation failure → return 422 + LOG_CORRECTION_INVALID. |
| Idempotency check | Idempotency store check using correction_event_id (not event_id — correction_event_id is the business dedup key per ESR). Duplicate → return 200. |
| Retry behavior | Event framework retries. correction_event_id idempotency prevents double-application. |

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| correction_event_id | UUID | Yes |
| csp_id | UUID | Yes |
| original_settlement_ref | UUID | Yes |
| correction_amount | Integer (paise) | Yes |
| correction_intent | Enum: PAYABLE/RECOVERY_REQUIRED | Yes |
| correction_source | String | Yes |
| correction_reason_code | Enum | Yes |
| approval_reference | String | Yes |
| corrected_at | ISO-8601 UTC | Yes |

---

### Consumed event: COMP_INTERVENTION_SUPPORT_CREATED

| Field | Value |
|---|---|
| Published by | CS (Compensation Service) |
| State derivation | **TRUTH-DERIVED** — support credit applies to wallet regardless of current state (except CLOSED). |
| Authorization | ServiceAuthorizationFilter verifies caller is CS via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | csp_id must exist in csp_wallet. intervention_id must be unique (idempotency anchor). amount must be > 0. type must be "INTERVENTION_SUPPORT". |
| Action on receipt | (1) Apply liability auto-adjust if liability_balance > 0. (2) Credit remaining amount to wallet_balance_paise. (3) Write wallet_ledger_entry (entry_type=SETTLEMENT_CREDIT, source_event_type=COMP_INTERVENTION_SUPPORT_CREATED). (4) Emit LIABILITY_AUTO_ADJUSTED if auto-adjust occurred. |
| Guard condition | csp_wallet.wallet_state not CLOSED. |
| Guard failure behavior | wallet_state=CLOSED → return 200. Semantic validation failure → return 422 + LOG_INTERVENTION_SUPPORT_INVALID. |
| Idempotency check | Idempotency store check using intervention_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries. intervention_id idempotency prevents double-credit. |

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| intervention_id | UUID | Yes |
| csp_id | UUID | Yes |
| amount | Integer (paise) | Yes |
| type | String (constant "INTERVENTION_SUPPORT") | Yes |
| created_at | ISO-8601 UTC | Yes |

---

### Consumed event: CUSTODY_CARRY_FEE_ACCRUED

| Field | Value |
|---|---|
| Published by | ACS (Asset Custody Service) |
| State derivation | **TRUTH-DERIVED** — carry fee liability tracks in real time regardless of wallet state. |
| Authorization | ServiceAuthorizationFilter verifies caller is ACS via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | csp_id must exist in csp_wallet. total_accrual_units must be >= 0. cycle_start and cycle_end must be present and cycle_end > cycle_start. |
| Action on receipt | (1) Compute carry fee: `amount_paise = total_accrual_units × RC-03` (RC_CARRY_FEE_RATE_PER_DAY). (2) Debit wallet_balance_paise. If debit would take wallet below Rs.0 (INV-PAY-02): debit floor to Rs.0, route overflow to liability_balance_paise. (3) Write wallet_ledger_entry (entry_type=CARRY_FEE_DEBIT). (4) Emit LIABILITY_AUTO_ADJUSTED if overflow to liability occurred. **Locked cycle guard:** If csp_id has a settlement_record with status=EXECUTING for a cycle overlapping [cycle_start, cycle_end], reject carry fee for locked portion — forward to next cycle (consistent with ASM-PAY-02 — delayed entries roll to next cycle). |
| Guard condition | csp_wallet exists for csp_id. |
| Guard failure behavior | csp_id not found → return 404 + LOG_CSP_NOT_FOUND. Validation failure → return 422 + LOG_PAYLOAD_INVALID. |
| Idempotency check | Idempotency store check using event_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries. |

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| csp_id | UUID | Yes |
| total_accrual_units | Integer | Yes |
| idle_device_count | Integer | Yes |
| cycle_start | ISO-8601 UTC | Yes |
| cycle_end | ISO-8601 UTC | Yes |
| drill_down_ref | String | Yes |

---

### Consumed event: CUSTODY_CONDITION_CLASSIFIED

| Field | Value |
|---|---|
| Published by | ACS (Asset Custody Service) |
| State derivation | **TRUTH-DERIVED** — deposit ledger entry created regardless of wallet state. |
| Authorization | ServiceAuthorizationFilter verifies caller is ACS via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | csp_id must exist in csp_wallet. netbox_id must be non-null. condition_classification must be in {FUNCTIONAL, DAMAGED, LOST}. condition_detail must be non-null. |
| Action on receipt | (1) If condition_classification=FUNCTIONAL: no action — DEVICE_RETURN_CREDIT is created on CUSTODY_STATE_CHANGED→RETURNED, not here. Return 200. (2) If DAMAGED: `claim_amount = RC-07 × RC-05`. Write deposit_ledger_entry (entry_type=DAMAGE_CLAIM, amount=claim_amount, netbox_id, condition_ref=event_id, cash_status=PENDING_SETTLEMENT). Emit DEPOSIT_BALANCE_UPDATED. (3) If LOST: `recovery_amount = RC-07 × RC-06` (RC-06 default=0.0, full deposit forfeited). Write deposit_ledger_entry (entry_type=LOSS_RECOVERY, amount=recovery_amount, netbox_id, condition_ref=event_id, cash_status=PENDING_SETTLEMENT). Emit DEPOSIT_BALANCE_UPDATED. Store RC parameter version_id in each entry for deterministic replay. |
| Guard condition | csp_wallet exists. condition_classification in valid enum. |
| Guard failure behavior | csp_id not found → return 404 + LOG_CSP_NOT_FOUND. Invalid classification → return 422 + LOG_PAYLOAD_INVALID. |
| Idempotency check | Idempotency store check using event_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries. |

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| netbox_id | UUID | Yes |
| csp_id | UUID | Yes |
| condition_classification | Enum: FUNCTIONAL/DAMAGED/LOST | Yes |
| condition_detail | String | Yes |
| classified_at | ISO-8601 UTC | Yes |

---

### Consumed event: CUSTODY_STATE_CHANGED

| Field | Value |
|---|---|
| Published by | ACS (Asset Custody Service) |
| State derivation | **TRUTH-DERIVED** — deposit/write-off actions based on new_state value, not prior PS state. |
| Authorization | ServiceAuthorizationFilter verifies caller is ACS via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | netbox_id and csp_id must be present. new_state must be in valid enum. previous_state ≠ new_state (ESR validation). transitioned_at must be present. |
| Action on receipt | Scope by new_state: (1) new_state=RETURNED: `credit_amount = RC-07 × RC-04` (RC-04 default=1.0). Write deposit_ledger_entry (entry_type=DEVICE_RETURN_CREDIT, amount=credit_amount, netbox_id, cash_status=PENDING_SETTLEMENT during active tenure; SETTLED during exit Tranche 2). Emit DEPOSIT_BALANCE_UPDATED. (2) new_state=WRITTEN_OFF: no action. Return 200. Write-off liability settlement is handled by DEVICE_WRITE_OFF_CONFIRMED (a separate dedicated event from ACS that carries total_liability, deposit_forfeited, residual). CUSTODY_STATE_CHANGED does not carry liability amounts and must not attempt write-off computation. (3) All other new_state values: no action. Return 200. |
| Guard condition | csp_wallet exists for csp_id. |
| Guard failure behavior | csp_id not found → return 404 + LOG_CSP_NOT_FOUND. |
| Idempotency check | Idempotency store check using event_id + new_state composite key. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries. |

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| netbox_id | UUID | Yes |
| csp_id | UUID | Yes |
| previous_state | Enum | Yes |
| new_state | Enum | Yes |
| transition_reason | Enum | Yes |
| idle_days | Integer | Conditional |
| transitioned_at | ISO-8601 UTC | Yes |

---

### Consumed event: CUSTODY_CONFIRMED

| Field | Value |
|---|---|
| Published by | ACS (Asset Custody Service) |
| State derivation | **SEQUENCE-DEPENDENT** — meaningful only when csp_wallet.wallet_state = SETTLING. |
| Authorization | ServiceAuthorizationFilter verifies caller is ACS via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | csp_id must exist in csp_wallet. total_devices_resolved >= 1. resolution_summary must sum to total_devices_resolved. confirmed_at must be present. |
| Action on receipt | (1) Set csp_wallet.custody_resolved = true. (2) Update updated_at. No further action. Tranche 2 execution is triggered exclusively by EXIT_TRIGGER_SETTLEMENT TRANCHE_2 from XS. XS subscribes to CUSTODY_CONFIRMED and is responsible for sending EXIT_TRIGGER_SETTLEMENT TRANCHE_2 after custody resolves. PS does not queue or auto-trigger Tranche 2. |
| Guard condition | csp_wallet exists. |
| Guard failure behavior | csp_id not found → return 404. wallet_state not SETTLING (e.g. early CUSTODY_CONFIRMED before exit) → set custody_resolved = true regardless. Return 200. |
| Idempotency check | Idempotency store check using event_id. Duplicate → return 200. |
| Retry behavior | Event framework retries. |

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| csp_id | UUID | Yes |
| total_devices_resolved | Integer | Yes |
| resolution_summary | Object: {returned, damaged, lost, written_off} | Yes |
| confirmed_at | ISO-8601 UTC | Yes |

---

### Consumed event: DEVICE_WRITE_OFF_CONFIRMED

| Field | Value |
|---|---|
| Published by | ACS (Asset Custody Service) |
| State derivation | **TRUTH-DERIVED** — write-off liability settlement is a financial fact independent of wallet state. PS applies it regardless of current wallet state (except CLOSED). |
| Authorization | ServiceAuthorizationFilter verifies caller is ACS via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | csp_id must exist in csp_wallet. netbox_id must be non-null. total_liability >= 0. deposit_forfeited >= 0 and <= total_liability. residual >= 0. confirmed_at must be present. |
| Action on receipt | (1) Convert all unit values to paise via Rate Card: `total_liability_paise = total_liability × RC-07`. `deposit_forfeited_paise = deposit_forfeited × RC-07`. `residual_paise = residual × RC-07`. (2) Write deposit_ledger_entry for forfeiture: reduce deposit pool by deposit_forfeited_paise. (3) If residual_paise > 0: record as recoverable liability in liability_balance_paise. (4) If satisfies_custody_gate = true: set csp_wallet.custody_resolved = true. Update updated_at. No Tranche 2 auto-trigger — Tranche 2 is triggered exclusively by EXIT_TRIGGER_SETTLEMENT TRANCHE_2 from XS (OI-PS-03 RESOLVED: PS does not queue). (5) Emit ASSET_LIABILITY_SETTLED (deposit_applied=deposit_forfeited_paise, residual_due=residual_paise). (6) Emit DEPOSIT_BALANCE_UPDATED. Store RC parameter version_id in deposit ledger entry for deterministic replay. |
| Guard condition | csp_wallet exists for csp_id. wallet_state not CLOSED. |
| Guard failure behavior | csp_id not found → return 404 + LOG_CSP_NOT_FOUND. wallet_state = CLOSED → return 200 (idempotent — write-off after exit). Validation failure → return 422 + LOG_PAYLOAD_INVALID. |
| Idempotency check | Idempotency store check using event_id + netbox_id composite key. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries. Idempotency check prevents duplicate liability recording. |

**Payload fields (from ESR v2.19 §3.9):**

| Field | Type | Required |
|---|---|---|
| netbox_id | UUID | Yes |
| csp_id | UUID | Yes |
| accrued_carry_fee | Integer (units) | Yes |
| carry_fee_cap | Integer (units) | Yes |
| device_value | Integer (units) | Yes |
| total_liability | Integer (units) | Yes |
| deposit_forfeited | Integer (units) | Yes |
| residual | Integer (units) | Yes |
| satisfies_custody_gate | Boolean | Yes |
| confirmed_at | ISO-8601 UTC | Yes |

---

### Consumed event: EXIT_TRIGGER_SETTLEMENT

| Field | Value |
|---|---|
| Published by | XS (Exit Service) |
| State derivation | **SEQUENCE-DEPENDENT** — TRANCHE_1 requires wallet not SETTLING/CLOSED. TRANCHE_2 requires wallet = SETTLING + custody_resolved = true. |
| Authorization | ServiceAuthorizationFilter verifies caller is XS via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | csp_id must exist in csp_wallet. exit_state must = S5 (reject if not). settlement_type must be TRANCHE_1 or TRANCHE_2. trigger_reference_id must be present. |
| Action on receipt | **TRANCHE_1:** (1) Wallet state → SETTLING. (2) Execute final liability auto-adjust cycle. (3) Transfer all remaining wallet_balance to exit settlement (wallet_balance → 0, reserved_for_settlement → 0). (4) Write settlement_record (settlement_type=EXIT_TRANCHE_1, status=SETTLED). (5) Emit SETTLEMENT_EXECUTION_COMPLETE (exitFinancialStatus=CLEAN, settled from wallet). (6) Emit LIABILITY_AUTO_ADJUSTED if applicable. **TRANCHE_2:** (1) Guard: custody_resolved = true. XS owns sequencing — XS only sends TRANCHE_2 after CUSTODY_CONFIRMED (OI-PS-03 RESOLVED). (2) Compute net deposit balance: credited_balance - claimed_balance - written_off_applied. (3) Release net positive amount as SETTLEMENT_RELEASE deposit entry (cash_status=SETTLED). (4) Record POST_EXIT_RECOVERABLE_DUE if residual > 0. (5) Wallet state → CLOSED. (6) Write settlement_record (settlement_type=EXIT_TRANCHE_2, exitFinancialStatus based on residual). (7) Emit SETTLEMENT_EXECUTION_COMPLETE + DEPOSIT_BALANCE_UPDATED. **P36 forced closure path — v2 scope. Not implemented in v1.** Deferred per architecture decision (OI-PS-05 RESOLVED). ESR amendment required before implementation. |
| Guard condition | TRANCHE_1: wallet_state not SETTLING or CLOSED. TRANCHE_2: wallet_state = SETTLING AND custody_resolved = true. |
| Guard failure behavior | Duplicate (already executed): return 200 idempotent. TRANCHE_1 on SETTLING wallet: return 422 + LOG_UNEXPECTED_EXIT_STATE. TRANCHE_2 when custody_resolved = false: return 422 + LOG_CUSTODY_NOT_RESOLVED. XS guarantees it only sends TRANCHE_2 after CUSTODY_CONFIRMED — 422 is a guardrail for out-of-order arrivals only. |
| Idempotency check | Idempotency store check using event_id + settlement_type composite key. Duplicate → return 200. |
| Retry behavior | Event framework retries. Idempotency prevents double settlement execution. |

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| csp_id | UUID | Yes |
| exit_state | Enum: S5 | Yes |
| settlement_type | Enum: TRANCHE_1/TRANCHE_2 | Yes |
| trigger_reference_id | UUID | Yes |
| triggered_at | ISO-8601 UTC | Yes |

---

## §6 — Command Interface

| Command name | HTTP method | Caller | Input fields + types | Validation rules | Output / events published |
|---|---|---|---|---|---|
| Initiate Withdrawal | POST /withdrawals | CSP via API Gateway | csp_id: UUID, amount: Long (paise), idempotency_token: UUID (client-supplied dedup key) | amount > 0. amount <= AVAILABLE_BALANCE. wallet_state = ACTIVE. Today in PA_WITHDRAWAL_DAYS (P175). withdrawals_today < PA_MAX_WITHDRAWALS_PER_DAY (P176). Settlement batch not in progress. | 202 Accepted + {withdrawal_request_id, requested_at, status: QUEUED/DELAYED/REJECTED}. Creates withdrawal_request only — no wallet mutation, no WITHDRAWAL_INITIATED at this point. WITHDRAWAL_INITIATED is published later by withdrawal_batch_processor when execution is created. On duplicate idempotency_token: return 200 + existing withdrawal_request_id + current status. |
| Cross-Ledger Transfer | POST /cross-ledger-transfer | CSP via API Gateway | csp_id: UUID, amount: Long (paise), correlation_id: UUID | amount > 0. amount <= AVAILABLE_BALANCE. wallet_state = ACTIVE (INV-PS-20). correlation_id unique. | 202 Accepted + {transfer_id, wallet_balance_after, deposit_balance_after}. Publishes DEPOSIT_BALANCE_UPDATED (SECURITY_FROM_WALLET). Wallet debit (NETBOX_SECURITY_DEDUCTION) written as wallet_ledger_entry. Atomic per INV-PS-19. |

---

## §7 — Idempotency Rules

> **AGENT RULE:** Idempotency protects all three: state writes, event publications, external side effects.

| Operation | Idempotency key | Deduplication mechanism | Behavior on duplicate |
|---|---|---|---|
| Handle SETTLEMENT_LOCKED | event_id | Idempotency store check before settlement_record write | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. No state change. No settlement re-executed. |
| Publish SETTLEMENT_EXECUTION_COMPLETE | csp_id + settlement_id | Idempotency store check before event publication | Silently skip. LOG_DUPLICATE_PUBLICATION_SUPPRESSED. |
| Handle COMP_POSTURE_CHANGED | event_id | Idempotency store check before wallet_state write | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle SETTLEMENT_CORRECTION_ISSUED | correction_event_id (business dedup key — not event_id) | Idempotency store check using correction_event_id | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. No re-application. |
| Handle COMP_INTERVENTION_SUPPORT_CREATED | intervention_id | Idempotency store check using intervention_id | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle CUSTODY_CARRY_FEE_ACCRUED | event_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle CUSTODY_CONDITION_CLASSIFIED | event_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle CUSTODY_STATE_CHANGED | event_id + new_state | Idempotency store check (composite — same event may be dispatched for different state views) | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle CUSTODY_CONFIRMED | event_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle DEVICE_WRITE_OFF_CONFIRMED | event_id + netbox_id | Idempotency store check (composite — same event must not produce duplicate liability entries) | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle EXIT_TRIGGER_SETTLEMENT | event_id + settlement_type | Idempotency store check (composite — TRANCHE_1 and TRANCHE_2 are distinct) | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Publish DEPOSIT_BALANCE_UPDATED | csp_id + entry_sequence | Idempotency store check before event publication | Silently skip. LOG_DUPLICATE_PUBLICATION_SUPPRESSED. |
| Publish WITHDRAWAL_INITIATED | withdrawal_id | Idempotency store check | Silently skip. LOG_DUPLICATE_PUBLICATION_SUPPRESSED. |
| Publish WITHDRAWAL_COMPLETED | withdrawal_id | Idempotency store check | Silently skip. LOG_DUPLICATE_PUBLICATION_SUPPRESSED. |
| Publish WITHDRAWAL_FAILED | withdrawal_id + failure_reason | Idempotency store check | Silently skip. LOG_DUPLICATE_PUBLICATION_SUPPRESSED. |
| Publish ASSET_LIABILITY_SETTLED | netbox_id + csp_id | Idempotency store check | Silently skip. LOG_DUPLICATE_PUBLICATION_SUPPRESSED. |
| POST /withdrawals command | idempotency_token (client-supplied, maps to withdrawal_requests.idempotency_token) | UNIQUE constraint on idempotency_token + idempotency store check before withdrawal_request insert | Return 200 + existing withdrawal_request_id + current status. |
| POST /cross-ledger-transfer command | correlation_id | Idempotency store check | Return 200 + existing transfer result. |
| withdrawal_batch_processor — execution creation | withdrawal_request_id + batch_date | Check withdrawal_requests.request_status — not QUEUED → skip | Log BATCH_SKIP_ALREADY_PROCESSED. No execution created. |
| withdrawal_batch_processor — banking completion | withdrawal_id | Check withdrawal_executions.execution_status — not INITIATED → skip | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Withdrawal timeout check (timer) | withdrawal_id + TIMEOUT_CHECK + date_hour | Check withdrawal_executions.execution_status before processing — not INITIATED → skip | Log TIMER_STALE_SKIP. No event emitted. |

**Idempotency store schema:**

| Field | Type | Purpose |
|---|---|---|
| event_id | UUID | Primary dedup key |
| idempotency_key | String | Business-level dedup key (composite where needed) |
| handler_name | String | Which handler processed this event |
| processed_at | ISO-8601 UTC | Audit trail |

---

## §8 — Failure Handling

| Failure scenario | Failure type | State after failure | Event published | HTTP response | Structured log code | Recovery path |
|---|---|---|---|---|---|---|
| SETTLEMENT_LOCKED received for csp_id not in state store | Validation | Unchanged | NONE | 404 | LOG_CSP_NOT_FOUND | Caller (CS) retries. Ops investigates missing wallet. |
| SETTLEMENT_LOCKED: entitlement_breakdown does not sum to locked_amount | Domain | Unchanged | NONE | 422 | LOG_SETTLEMENT_NOT_DECOMPOSABLE | CS must reissue corrected SETTLEMENT_LOCKED. |
| Settlement execution: carry_fee_debit would take wallet below 0 | Domain | Unchanged (liability overflow recorded) | LIABILITY_AUTO_ADJUSTED (INTERNAL) | N/A (internal) | LOG_CARRY_FEE_OVERFLOW_TO_LIABILITY | Auto-resolved: overflow to liability. Forward-effective. |
| Withdrawal on non-withdrawal day (P175) | Domain | Unchanged | NONE | 422 | LOG_WITHDRAWAL_WINDOW_CLOSED | Response includes next_withdrawal_day. CSP retries on next allowed day. |
| Withdrawal daily limit exceeded (P176) | Domain | Unchanged | NONE | 422 | LOG_WITHDRAWAL_DAILY_LIMIT | Response includes remaining_count=0. CSP retries next day. |
| Withdrawal: amount exceeds AVAILABLE_BALANCE | Domain | Unchanged | NONE | 422 | LOG_INSUFFICIENT_BALANCE | CSP corrects amount and retries. |
| Withdrawal: wallet not ACTIVE | Domain | Unchanged | NONE | 422 | LOG_WALLET_NOT_ACTIVE | CSP waits for wallet to return to ACTIVE. |
| Settlement batch in progress when withdrawal submitted | Domain | withdrawal_request → DELAYED | NONE | 202 | LOG_SETTLEMENT_IN_PROGRESS | Withdrawal queued (not rejected) per OS FM-PAY-08. Response: {status: DELAYED}. Does not consume daily withdrawal count. Processed after settlement completes. |
| Withdrawal timeout (P192 exceeded) | Domain | INITIATED → FAILED | WITHDRAWAL_FAILED (failure_reason=TIMEOUT) | N/A (timer-driven) | LOG_WITHDRAWAL_TIMEOUT_FORCED | Reserved amount released. WITHDRAWAL_FAILED published. Auto-resolved by timer. |
| withdrawal_batch_processor: execution creation attempted for non-QUEUED request | Validation | Unchanged | NONE | N/A (batch internal) | LOG_BATCH_SKIP_ALREADY_PROCESSED | Batch skips. No execution created. Idempotent. |
| withdrawal_batch_processor: banking rail returns failure for INITIATED execution | Domain | INITIATED → FAILED | WITHDRAWAL_FAILED (failure_reason=BANKING_FAILURE) | N/A (batch internal) | LOG_WITHDRAWAL_BANKING_FAILURE | Reserved amount released. WITHDRAWAL_FAILED published. Auto-resolved. |
| COMP_POSTURE_CHANGED for CLOSED wallet | Validation | Unchanged | NONE | 200 | LOG_DUPLICATE_EVENT_DISCARDED | Idempotent. Terminal entity. |
| EXIT_TRIGGER_SETTLEMENT TRANCHE_2 when custody_resolved = false | Domain | Unchanged | NONE | 422 | LOG_CUSTODY_NOT_RESOLVED | XS guarantees ordering — only sends TRANCHE_2 after CUSTODY_CONFIRMED. 422 is a guardrail for out-of-order arrivals. XS retries on receipt of 422. |
| Cross-ledger transfer: wallet not ACTIVE | Domain | Unchanged | NONE | 422 | LOG_CROSS_LEDGER_BLOCKED | CSP waits for wallet to return to ACTIVE. INV-PS-20. |
| Cross-ledger transfer: amount > AVAILABLE_BALANCE | Domain | Unchanged | NONE | 422 | LOG_INSUFFICIENT_BALANCE | CSP corrects amount. |
| Ledger reconciliation check fails post-settlement | Domain | Settlement halted for affected CSP | NONE | N/A (internal) | LOG_LEDGER_RECONCILIATION_FAILURE | (C) Ops alert. Diagnostic reconciliation. Forward-effective correction via SETTLEMENT_CORRECTION_ISSUED from CS. |
| Unauthorized inbound call | Infrastructure | Unchanged | NONE | 403 | LOG_UNAUTHORIZED_INBOUND | Ops alert — routing registry misconfiguration. |
| Invalid payload (required field missing) | Validation | Unchanged | NONE | 400 | LOG_PAYLOAD_INVALID | Caller corrects payload and retries. |
| State write fails (DB error) | Infrastructure | Unchanged — transaction rolls back | NONE — rolled back | 500 | LOG_STATE_WRITE_FAILED | Caller retries. No orphaned events due to atomicity. |
| Outbound dispatch to downstream fails | Infrastructure | State written. Event published and persisted. Event record incomplete. | Event persisted locally. | N/A — event framework retries | LOG_DISPATCH_INCOMPLETE | Automatic: event framework retries on restart. Ops alert if stuck beyond threshold. |
| csp_id not found for any inbound event | Validation | Unchanged | NONE | 404 | LOG_CSP_NOT_FOUND | Ops investigates. |

---

## §9 — Persistence Model

### 9.1 — State Store (owned by this service)

Tables: csp_wallet, withdrawal_requests, withdrawal_executions, wallet_ledger_entry, deposit_ledger_entry, settlement_record.
Schemas defined in §3.3.

**Row-level audit trigger:**
- csp_wallet: **Yes** — mutable aggregate, requires full audit trail per Backend Architecture v2.0 §4.2.
- withdrawal_requests: **No** — internal orchestration only. No financial consequences on its own mutations.
- withdrawal_executions: **Yes** — OS-governed money state machine. Full audit trail required.
- wallet_ledger_entry: **No** — append-only immutable ledger. No updates/deletes.
- deposit_ledger_entry: **No** — append-only immutable ledger. No updates/deletes.
- settlement_record: **Yes** — status transitions require audit trail.

### 9.2 — Event Publication (event framework managed)

| Table | Purpose | Managed by |
|---|---|---|
| Event publication table | Active outbox. Records created on event publication, marked complete after HttpRoutingPublisher dispatches. Incomplete records retried on restart. | Event framework — auto-created |
| Event publication archive | Completed events preserved for downstream sync. Records purged after retention period once downstream sync confirmed. | Event framework + scheduled cleanup |

### 9.3 — Idempotency Store

Created via database migration. Schema in §7. Managed by this service. Migration tooling in CEF.

### 9.4 — Database Migration Sequence

| Migration # | Purpose |
|---|---|
| 1 | Audit trigger function (shared) |
| 2 | Domain tables: csp_wallet, settlement_record |
| 3 | Withdrawal orchestration table: withdrawal_requests (internal, no audit trigger) |
| 4 | Withdrawal execution table: withdrawal_executions (OS-governed, with audit trigger + optimistic lock version field) |
| 5 | Audit tables + triggers for csp_wallet, withdrawal_executions, settlement_record |
| 6 | Idempotency store table + indexes |
| 7 | Indexes on domain tables (csp_id FK on all tables; entry_sequence on ledger tables; execution_status + initiated_at on withdrawal_executions for timer scan; idempotency_token UNIQUE on withdrawal_requests) |
| 8 | Append-only ledger tables: wallet_ledger_entry, deposit_ledger_entry |
| 9 | Enum type definitions for wallet_state, request_status, execution_status, entry_type, cash_status, failure_reason |

**Event framework-managed tables (no manual migration — auto-created by event framework):**
- Event publication table
- Event publication archive table

---

## §10 — Recovery Behavior

### 10.1 — Automatic Recovery (No Human Intervention)

| Scenario | What happens | Agent action required |
|---|---|---|
| This service's outbound dispatch fails (downstream unreachable) | Event framework marks event record incomplete. On next restart, framework re-triggers HttpRoutingPublisher for all incomplete records. | **None.** Event framework retry configuration governed by CEF. |
| This service crashes mid-transaction | Database rolls back. Both state write and event record atomically undone. No orphaned events. | **None.** |
| This service restarts with pending dispatches | Event framework scans for incomplete records on startup and retries dispatch. | **None.** |
| This service receives a duplicate HTTP dispatch (event framework retry) | Idempotency store check prevents duplicate state write. Returns 200. | **§7 idempotency implementation required.** |

### 10.2 — State Reconstruction (Ops Runbook — Not Automated Code)

| Scenario | Recovery path |
|---|---|
| State store corruption or data loss | **Primary:** Database point-in-time recovery — restore to point before corruption. |
| Beyond point-in-time recovery window | **Secondary:** Re-dispatch events from event archive. All events ever received are preserved in publishing services' event archives. Ops script re-dispatches as HTTP calls to this service's endpoints. Idempotency checks ensure safe re-processing. |

> **AGENT RULE:** Do not build a custom replay engine. The §7 idempotency implementation is sufficient for safe re-dispatch.

### 10.3 — Partition Key

| Field | Value |
|---|---|
| Partition key | csp_id — all wallet, ledger, settlement, and deposit state for a CSP must be processed in order. |
| Ordering key within partition | occurredAt — events for same csp_id are ordered by emission timestamp in event archive. |

---

## §11 — Conformance Test Specification

### 11.1 — State machine tests

| # | Test description | Input | Expected result | Invariant tested |
|---|---|---|---|---|
| T-01 | COMP_POSTURE_CHANGED FINANCIAL_HOLD transitions ACTIVE → HOLD | COMP_POSTURE_CHANGED (newPosture=FINANCIAL_HOLD) for CSP with wallet_state=ACTIVE | wallet_state=HOLD. No event published. updated_at changes. | INV-PAY-11 |
| T-02 | COMP_POSTURE_CHANGED FULL transitions HOLD → ACTIVE | COMP_POSTURE_CHANGED (newPosture=FULL) for CSP with wallet_state=HOLD | wallet_state=ACTIVE. No event published. | INV-PAY-11 |
| T-03 | COMP_POSTURE_CHANGED PAYOUT_FROZEN transitions ACTIVE → FROZEN | COMP_POSTURE_CHANGED (newPosture=PAYOUT_FROZEN) for ACTIVE wallet | wallet_state=FROZEN. Any INITIATED withdrawals forced to FAILED with failure_reason=FREEZE_INTERVENED. WITHDRAWAL_FAILED published for each. | INV-PAY-03, INV-PS-21 |
| T-04 | COMP_POSTURE_CHANGED PAYOUT_FROZEN transitions HOLD → FROZEN | COMP_POSTURE_CHANGED (newPosture=PAYOUT_FROZEN) for HOLD wallet | wallet_state=FROZEN. | INV-PAY-03 |
| T-05 | COMP_POSTURE_CHANGED FULL transitions FROZEN → ACTIVE | COMP_POSTURE_CHANGED (newPosture=FULL) for FROZEN wallet | wallet_state=ACTIVE. | INV-PAY-11 |
| T-06 | EXIT_TRIGGER_SETTLEMENT TRANCHE_1 transitions ACTIVE → SETTLING | EXIT_TRIGGER_SETTLEMENT (settlement_type=TRANCHE_1) for ACTIVE wallet | wallet_state=SETTLING. wallet_balance=0. SETTLEMENT_EXECUTION_COMPLETE published (exitFinancialStatus=CLEAN). settlement_record written (type=EXIT_TRANCHE_1, status=SETTLED). | INV-PAY-10 |
| T-07 | EXIT_TRIGGER_SETTLEMENT TRANCHE_2 transitions SETTLING → CLOSED (custody resolved) | CUSTODY_CONFIRMED received first (custody_resolved=true), then EXIT_TRIGGER_SETTLEMENT TRANCHE_2 | wallet_state=CLOSED. SETTLEMENT_EXECUTION_COMPLETE published (exitFinancialStatus=CLEAN or RESIDUAL_DUE). DEPOSIT_BALANCE_UPDATED published (SETTLEMENT_RELEASE). | INV-PS-15 |
| T-08 | EXIT_TRIGGER_SETTLEMENT TRANCHE_2 rejected when custody not resolved | EXIT_TRIGGER_SETTLEMENT TRANCHE_2 without prior CUSTODY_CONFIRMED | Return 422 + LOG_CUSTODY_NOT_RESOLVED. wallet_state unchanged=SETTLING. XS retries after CUSTODY_CONFIRMED arrives. | §3.2 SETTLING→CLOSED guard. XS owns sequencing — 422 is guardrail only. |
| T-09 | Withdrawal queued on valid withdrawal day — batch creates execution | (1) POST /withdrawals on Tuesday (PA_WITHDRAWAL_DAYS default), ACTIVE wallet, valid amount → withdrawal_request created (QUEUED). (2) withdrawal_batch_processor runs → withdrawal_execution created (INITIATED). | (1) withdrawal_request.request_status=QUEUED. No wallet mutation. No event published. (2) withdrawal_execution created (INITIATED). AVAILABLE_BALANCE reduced. WITHDRAWAL_INITIATED published. | INV-PS-16, INV-PS-17, INV-PS-21 |
| T-10 | Withdrawal rejected on non-withdrawal day | POST /withdrawals on Wednesday (not in default PA_WITHDRAWAL_DAYS) | Return 422 + ERR_WITHDRAWAL_WINDOW_CLOSED + next_withdrawal_day. No withdrawal_request created. | INV-PS-16 |
| T-11 | Withdrawal rejected when daily limit reached | POST /withdrawals when withdrawals_today = PA_MAX_WITHDRAWALS_PER_DAY (1) | Return 422 + ERR_WITHDRAWAL_DAILY_LIMIT. | FM-PAY-07 |
| T-12 | Withdrawal execution INITIATED → COMPLETED via batch processor | withdrawal_batch_processor receives positive banking rail response for INITIATED withdrawal_execution | withdrawal_execution.execution_status=COMPLETED. wallet_balance reduced permanently. WITHDRAWAL_COMPLETED published. | INV-PS-17, INV-PS-21 |
| T-13 | Withdrawal INITIATED → FAILED on timeout | withdrawal_timeout_check timer fires, withdrawal initiated_at > P192 hours ago | withdrawal_execution.execution_status=FAILED (failure_reason=TIMEOUT). Reserved amount released. WITHDRAWAL_FAILED published. | INV-PS-18, INV-PS-21 |
| T-14 | SETTLEMENT_LOCKED executes settlement atomically with reservation | SETTLEMENT_LOCKED for ACTIVE wallet | reserved_for_settlement set and released atomically. wallet_balance credited. settlement_record SETTLED. SETTLEMENT_EXECUTION_COMPLETE published. | INV-PS-12, INV-PS-14 |
| T-15 | Wallet balance floor enforced — carry fee overflow to liability | SETTLEMENT_LOCKED with carry_fee_debit exceeding wallet_balance | wallet_balance remains 0. Overflow added to liability_balance. LIABILITY_AUTO_ADJUSTED published. | INV-PAY-02, INV-PAY-06 |
| T-16 | Cross-ledger transfer ACTIVE wallet | POST /cross-ledger-transfer for ACTIVE wallet with valid amount | wallet_balance reduced. deposit pool increased. wallet_ledger_entry + deposit_ledger_entry written. DEPOSIT_BALANCE_UPDATED published. Both in same transaction. | INV-PS-19, INV-PS-20 |
| T-17 | Cross-ledger transfer blocked on FROZEN wallet | POST /cross-ledger-transfer for FROZEN wallet | Return 422 + ERR_CROSS_LEDGER_BLOCKED. No state change. | INV-PS-20 |
| T-18 | CUSTODY_CONDITION_CLASSIFIED DAMAGED creates deposit DAMAGE_CLAIM | CUSTODY_CONDITION_CLASSIFIED (condition_classification=DAMAGED) | deposit_ledger_entry (DAMAGE_CLAIM, cash_status=PENDING_SETTLEMENT) written. DEPOSIT_BALANCE_UPDATED published. | INV-PS-08, INV-PS-09 |
| T-19 | CUSTODY_STATE_CHANGED RETURNED creates DEVICE_RETURN_CREDIT | CUSTODY_STATE_CHANGED (new_state=RETURNED) | deposit_ledger_entry (DEVICE_RETURN_CREDIT, cash_status=PENDING_SETTLEMENT) written. DEPOSIT_BALANCE_UPDATED published. | INV-PS-08, INV-PS-09 |
| T-20 | DEVICE_WRITE_OFF_CONFIRMED triggers write-off settlement | DEVICE_WRITE_OFF_CONFIRMED received from ACS | unit-to-paise conversion via RC-07 executed. deposit_ledger_entry written (forfeiture amount). ASSET_LIABILITY_SETTLED published. DEPOSIT_BALANCE_UPDATED published. If satisfies_custody_gate=true: custody_resolved set to true. CUSTODY_STATE_CHANGED(WRITTEN_OFF) produces no action (no-op). | INV-PS-08, INV-PS-21 |

### 11.2 — Event emission tests

| # | Test description | Input | Expected result | Rule tested |
|---|---|---|---|---|
| E-01 | Duplicate inbound event — same event_id sent twice | POST to any endpoint with same event payload twice | Second call: 200 returned, no state change, no event published, DUPLICATE_EVENT_DISCARDED logged | §7 idempotency |
| E-02 | Published event payload matches ESR schema exactly | Trigger any state transition | Event payload in event publication table contains exactly the fields in §4. No extra fields. No missing required fields. | §4 emission rules |
| E-03 | Domain event published atomically with state write | Trigger any state transition | Event record and state row committed in same database transaction | §4 emit timing |
| E-04 | INTERNAL event LIABILITY_AUTO_ADJUSTED not routed externally | Trigger liability auto-adjust | LIABILITY_AUTO_ADJUSTED not present in HttpRoutingPublisher dispatch configuration. Not in routing registry. | §4 INTERNAL classification, S-09 |
| E-05 | SETTLEMENT_EXECUTION_COMPLETE published on every settlement completion | Execute SETTLEMENT_LOCKED, EXIT_TRANCHE_1, EXIT_TRANCHE_2 | Event published in each case with correct exitFinancialStatus | §4 SETTLEMENT_EXECUTION_COMPLETE |

### 11.3 — Idempotency test

| Field | Value |
|---|---|
| Test | Re-dispatch the same inbound event twice to each endpoint in §5 |
| Assertion | Second dispatch: HTTP 200 returned. State unchanged from first dispatch. No additional event published. DUPLICATE_EVENT_DISCARDED logged. |
| Why | Event framework retries dispatches on restart. Every endpoint will receive duplicate calls in production. |

**Additional idempotency tests:**
- Re-submit POST /withdrawals with same idempotency_token twice → second returns 200 + existing withdrawal_request_id + current request_status.
- Re-submit POST /cross-ledger-transfer with same correlation_id twice → second returns 200 + existing result.

### 11.4 — Boundary violation tests

| # | Test description | Expected result | Prohibition tested |
|---|---|---|---|
| B-01 | Attempt direct database connection to another service's database | Fails at connection — access controls block | §2 — no cross-DB access |
| B-02 | Attempt direct HTTP call to CS bypassing HttpRoutingPublisher | ServiceAuthorizationFilter on CS returns 403 | §2 — no direct HTTP calls |
| B-03 | Attempt to emit COMP_POSTURE_CHANGED (owned by CS) | Event Authority guard in HttpRoutingPublisher rejects + EVENT_AUTHORITY_VIOLATION | §2 — event authority |
| B-04 | Attempt to publish domain event outside transaction boundary | Event framework rejects — no event record created | §2 — atomic publication |
| B-05 | Attempt to write to csp_wallet.wallet_state from outside COMP_POSTURE_CHANGED handler | Structural enforcement — no other code path exists. Build-time SPEC_NOT_TRACEABLE check. | §2, INV-PAY-11 |

### 11.5 — Schema invention tests

| # | Test description | Expected result |
|---|---|---|
| S-01 | State store contains no fields beyond those in §9.1 | Schema diff = zero unlisted fields |
| S-02 | Service publishes no events beyond those in §4 | Event registry diff = zero unlisted events (7 events: DEPOSIT_BALANCE_UPDATED, SETTLEMENT_EXECUTION_COMPLETE, LIABILITY_AUTO_ADJUSTED, WITHDRAWAL_INITIATED, WITHDRAWAL_COMPLETED, WITHDRAWAL_FAILED, ASSET_LIABILITY_SETTLED) |
| S-03 | Service exposes no endpoints beyond those in §5 and §6 | API surface diff = zero unlisted endpoints |
| S-04 | State machine contains no states beyond those in §3.1 | State enum diff = zero unlisted states (5 wallet states + 3 withdrawal states) |
| S-05 | Service handles no inbound events beyond those in §5 and §2C | Endpoint mapping diff = zero unlisted handlers |
| S-06 | Dependency graph contains no dependencies beyond §2B | Dependency diff = zero unlisted dependencies |
| S-07 | Every emitted CANONICAL event: PS is authoritative emitter per ESR v2.19 | Emitter match = 100%. Zero authority violations. |
| S-08 | Every SIDE-EFFECT-SENSITIVE event has idempotency guard on external call path | WITHDRAWAL_INITIATED: withdrawal_request_id + batch_date check before execution creation. WITHDRAWAL_COMPLETED: withdrawal_id check before INITIATED→COMPLETED transition in batch processor. Classification coverage = 100%. |
| S-09 | No INTERNAL event (LIABILITY_AUTO_ADJUSTED) appears in HttpRoutingPublisher dispatch config or routing registry | Internal event leak = zero |
| S-10 | Service reads no SPR parameters beyond P158, P175, P176, P192 | Config access diff = zero unlisted parameters |

### 11.6 — Authorization tests

| # | Test description | Expected result |
|---|---|---|
| A-01 | Inbound call from unauthorized service (not in routing registry for this event) | ServiceAuthorizationFilter returns 403. LOG_UNAUTHORIZED_INBOUND written. |
| A-02 | Inbound call with missing X-Source-Service header | ServiceAuthorizationFilter returns 403. |
| A-03 | Inbound call from authorized service for correct endpoint | ServiceAuthorizationFilter passes. Handler executes. |
| A-04 | Authorized service sends event type not mapped to this endpoint | ServiceAuthorizationFilter passes. Handler returns 404. LOG_UNLISTED_EVENT_RECEIVED written. |

### 11.7 — Cross-Service Chain Integration Tests

| Chain # | Chain Name | Test Cases | This Service's Role |
|---|---|---|---|
| Chain 4 | Compensation → Payment settlement cycle | 4.1–4.3 | Consumes SETTLEMENT_LOCKED from CS, executes settlement, emits SETTLEMENT_EXECUTION_COMPLETE to XS + CS |
| Chain 6 | CSP Wallet State + Withdrawal | TBD per Chain Integration Test Spec v2.0 | Consumes COMP_POSTURE_CHANGED, drives wallet state, processes withdrawal commands |
| Chain 7 | Asset Custody → Payment deposit lifecycle | TBD | Consumes CUSTODY_CONDITION_CLASSIFIED, CUSTODY_STATE_CHANGED, CUSTODY_CONFIRMED from ACS; emits DEPOSIT_BALANCE_UPDATED, ASSET_LIABILITY_SETTLED |
| Chain 8 | Exit Settlement | TBD | Consumes EXIT_TRIGGER_SETTLEMENT from XS; executes Tranche 1 + Tranche 2; emits SETTLEMENT_EXECUTION_COMPLETE |

**Reference document:** Chain Integration Test Spec v2.0 (Comprehensive)

**Additional timer + race tests:**
- Timer race test: withdrawal_timeout_check fires while withdrawal_batch_processor is simultaneously processing banking rail completion for same withdrawal_id. Assert: exactly one of WITHDRAWAL_COMPLETED or WITHDRAWAL_FAILED emitted — not both. Optimistic lock on withdrawal_executions.version enforces winner.

---

### 11.8 — Adversarial Scenarios

> **Required by Consultant Review Brief v2.** Three adversarial scenarios with explicit answers: what happens, which invariant prevents damage, which test verifies.

---

**Scenario 1 — Duplicate SETTLEMENT_LOCKED for same cycle_id arrives mid-execution**

*Setup:* CS emits SETTLEMENT_LOCKED for cycle_id = "2026-W14-TUE". PS begins processing — settlement_record written (status=EXECUTING), reserved_for_settlement set. Before execution completes, CS retries and the same SETTLEMENT_LOCKED event arrives again at PS.

*What happens:* Second dispatch hits idempotency store check (§7). event_id already present → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. No second settlement_record created. No second reservation. No second wallet credit. Execution of first dispatch continues unaffected.

*Which invariant prevents damage:* INV-PS-12 (settlement reservation atomicity — reservation and idempotency record write are in same transaction, so the idempotency record is present from the first dispatch's commit). INV-PS-14 (settlement decomposability — only one settlement_record per cycle_id permitted; duplicate would fail the cycle_id uniqueness check independently).

*Which test verifies:* E-01 (duplicate inbound event — same event_id sent twice → second returns 200, no state change). T-14 (SETTLEMENT_LOCKED executes settlement atomically — settlement_record uniqueness on cycle_id is part of this test's assertions).

---

**Scenario 2 — COMP_POSTURE_CHANGED to PAYOUT_FROZEN arrives while withdrawal_batch_processor is mid-execution for same CSP**

*Setup:* withdrawal_batch_processor has created withdrawal_execution (INITIATED) for csp_id X, reserved amount from AVAILABLE_BALANCE, and submitted to banking rail. Before banking rail responds, COMP_POSTURE_CHANGED (newPosture=PAYOUT_FROZEN) arrives for csp_id X.

*What happens:* COMP_POSTURE_CHANGED handler (§5) maps PAYOUT_FROZEN → wallet_state = FROZEN. Handler then scans for any INITIATED withdrawal_executions for this csp_id and forces each to FAILED (failure_reason=FREEZE_INTERVENED). WITHDRAWAL_FAILED emitted for each. Reserved amount released back to AVAILABLE_BALANCE. When banking rail subsequently responds (success or failure), batch processor checks withdrawal_executions.execution_status — already FAILED (terminal) → skip per idempotency guard (§7 "withdrawal_batch_processor — banking completion: check execution_status — not INITIATED → skip"). No double-processing. No double event emission.

*Which invariant prevents damage:* INV-PAY-03 (freeze blocks withdrawal only — accrual continues). INV-PS-21 (every withdrawal state transition emits canonical event — WITHDRAWAL_FAILED emitted atomically with state change). INV-PS-17 (three-state lifecycle — FAILED is terminal, no further mutation permitted on that withdrawal_id per INV-PS-21).

*Which test verifies:* T-03 (COMP_POSTURE_CHANGED PAYOUT_FROZEN → INITIATED withdrawals forced to FAILED, WITHDRAWAL_FAILED published for each). §7 batch processor banking completion idempotency test (execution already FAILED → skip).

---

**Scenario 3 — EXIT_TRIGGER_SETTLEMENT TRANCHE_2 arrives before CUSTODY_CONFIRMED (XS ordering guarantee under stress)**

*Setup:* CSP exits. TRANCHE_1 completes — wallet_state = SETTLING, wallet_balance = 0. ACS custody resolution is delayed. XS sends TRANCHE_2 before CUSTODY_CONFIRMED arrives (custody_resolved = false). This is an out-of-order arrival — XS should not send TRANCHE_2 until custody resolves, but the guardrail catches it.

*First arrival:* PS returns 422 + LOG_CUSTODY_NOT_RESOLVED per §5 guard. No state change. Wallet remains SETTLING. XS receives 422 and must wait for CUSTODY_CONFIRMED before retrying.

*CUSTODY_CONFIRMED arrives:* ACS publishes CUSTODY_CONFIRMED. PS handler sets custody_resolved = true. XS (which subscribes to CUSTODY_CONFIRMED or is notified via event bus) retries TRANCHE_2. This time custody_resolved = true → guard passes. PS executes TRANCHE_2: wallet_state → CLOSED, settlement executed, SETTLEMENT_EXECUTION_COMPLETE + DEPOSIT_BALANCE_UPDATED emitted.

*P36 forced closure path:* **Deferred to v2.** OS §4.2 and INV-PS-15 define a P36 cap path where exit fires regardless of custody state. This requires EXIT_TRIGGER_SETTLEMENT to carry a forced_closure signal — ESR v2.19 does not have this field. P36 path will be implemented in v2 after ESR amendment (OI-PS-05 RESOLVED as v2 scope).

*Which invariant prevents damage:* INV-PAY-10 (per-CSP atomicity — each exit settlement independent). INV-PS-12 (settlement reservation atomicity). §3.2 SETTLING→CLOSED guard (custody_resolved required, XS owns sequencing).

*Which test verifies:* T-08 (TRANCHE_2 rejected when custody_resolved=false — 422 + LOG_CUSTODY_NOT_RESOLVED). T-07 (TRANCHE_2 succeeds after CUSTODY_CONFIRMED → CLOSED). P36 forced closure test deferred to v2 spec.

---

## §12 — Open Issues

| Issue ID | Section | Description | Blocking? | Temporary assumption (if approved) | Resolution |
|---|---|---|---|---|---|
| OI-PS-01 | §2C, §6, §3.2 | **Banking confirmation pathway undefined.** OS §4.5 defines INITIATED→COMPLETED as "banking rail confirmed" but does not define how confirmation arrives. Resolved by two-entity model established in v1.3. | **RESOLVED** | Two-entity withdrawal model (withdrawal_requests + withdrawal_executions). The withdrawal_batch_processor scheduled job handles all banking-rail interaction: creates executions (INITIATED), submits to rail, handles COMPLETED/FAILED callbacks internally. No external banking confirmation command enters PS. /banking-confirmed and /banking-failed commands removed from spec. Batch processor is an internal scheduled job — not an external caller. | RESOLVED in v1.5 — source: ESR consumer list (PS primary for SETTLEMENT_LOCKED), OS §4.5 two-entity lifecycle, v1.4 §3.2 withdrawal state machine. |
| OI-PS-02 | §5 CUSTODY_CARRY_FEE_ACCRUED, §5 CUSTODY_CONDITION_CLASSIFIED | **Carry fee and damage/loss unit-to-paise conversion.** CUSTODY_CARRY_FEE_ACCRUED carries accrual_units (no currency per INV-ACO-03). CUSTODY_CONDITION_CLASSIFIED carries no claim amount — claim computation uses Rate Card. | **RESOLVED** | Rate Card parameters in SPR v1.17 §16 (all Tier 1 Constitutional) provide exact formulas: (1) Carry fee: `amount_paise = total_accrual_units × RC-03` (RC_CARRY_FEE_RATE_PER_DAY). PS directly computes and debits wallet on CUSTODY_CARRY_FEE_ACCRUED — no dependency on CS. (2) Deposit claim DAMAGED: `RC-07 × RC-05`. (3) Deposit claim LOST: `RC-07 × RC-06` (RC-06 default=0.0 = full forfeiture). (4) Device return RETURNED: `RC-07 × RC-04` (RC-04 default=1.0 = full deposit returned). All RC parameters loaded from config — no external Rate Card engine needed. Parameter version_id stored in each deposit ledger entry for deterministic replay. | RESOLVED in v1.5 — source: SPR v1.17 §16 Rate Card section (RC-03 through RC-07). |
| ~~OI-PS-03~~ | §3.2, §5 EXIT_TRIGGER_SETTLEMENT | **TRANCHE_2 guard when custody unresolved.** OS §6.5 states PS waits for CUSTODY_CONFIRMED or write-off before Tranche 2. Spec models this as: PS rejects EXIT_TRIGGER_SETTLEMENT TRANCHE_2 with 422 if custody_resolved=false. | **RESOLVED** | **Decision (Satyam, April 1, 2026):** XS owns sequencing. XS only sends TRANCHE_2 after custody is resolved. PS does not queue. PS 422 remains a guardrail for out-of-order arrivals, not the happy path. Spec is correct as written. | RESOLVED — no spec change required. 422 + LOG_CUSTODY_NOT_RESOLVED is the correct guardrail. XS is responsible for waiting for CUSTODY_CONFIRMED before sending TRANCHE_2. |
| OI-PS-04 | §3.3 csp_wallet, §6 | **withdrawals_today counter reset.** Spec assumes counter resets at start of each calendar day. Reset mechanism (timer vs. day-boundary check-on-command) not specified. Current spec: reset is checked lazily on withdrawal command receipt (if last_withdrawal_day ≠ today, reset counter). | Non-blocking | Lazy reset on command receipt: if csp_wallet.last_withdrawal_day < today, set withdrawals_today=0 and update last_withdrawal_day=today before evaluating guard. | Approved assumption — document in implementation notes. |
| ~~OI-PS-05~~ | §3.2, §5 EXIT_TRIGGER_SETTLEMENT | **P36 forced closure signal missing from ESR.** OS §4.2 and INV-PS-15 require SETTLING→CLOSED to occur at P36 cap regardless of custody_resolved state. This path requires EXIT_TRIGGER_SETTLEMENT to carry a forced_closure: Boolean field so PS can distinguish P36 closure from normal TRANCHE_2. ESR v2.19 EXIT_TRIGGER_SETTLEMENT payload has no such field. | **RESOLVED — v2 scope** | **Decision (Satyam, April 1, 2026):** P36 forced closure is v2 scope. No ESR amendment required for v1. Normal TRANCHE_2 (custody_resolved=true) path is the only path implemented in v1. P36 forced closure will be designed and ESR-amended in v2. | RESOLVED as v2 scope. §3.2 and §5 updated to state "P36 forced closure — v2 scope. Not implemented in v1." No blocker for v1 codegen. |

**Section status:**
- [x] All blocking issues resolved (OI-PS-01, OI-PS-02, OI-PS-03, OI-PS-05 all RESOLVED)
- [ ] All temporary assumptions approved by Satyam (OI-PS-04 pending — counter reset mechanism)
- [ ] Section marked CLEAR — approved for build

---

## §13 — Version History

| Version | Date | Changes |
|---|---|---|
| v1.5 | April 1, 2026 | Full rewrite on Template v2.6 (Framework-Agnostic). Governing OS: Payment & Settlement OS v1.8. ESR v2.19 event payloads sourced directly. SPR v1.17 parameter table (P158, P175, P176, P192). Two state machines (wallet + withdrawal). All 21 invariants. 7 events emitted. 9 events consumed. 2 commands. OI-PS-03 and OI-PS-04 non-blocking open. |
| v1.5 (patch 2) | April 1, 2026 | Consultant review fixes. (1) B-01: §8 settlement-in-progress row corrected from 422 to 202 + DELAYED per OS FM-PAY-08 and §3.2. (2) B-02: §11.8 adversarial scenarios added (3 scenarios: duplicate SETTLEMENT_LOCKED, freeze-during-execution race, P36 forced closure). (3) B-03 partial: P36 path noted in §3.2 and §5 — full implementation blocked pending ESR amendment (OI-PS-05). (4) SB-01: false "ESR late-arrival rule" citation removed from locked cycle guard — replaced with ASM-PAY-02 reference. OI-PS-03 remains open. |
| v1.5 (patch 3) | April 1, 2026 | Fix 1 (write-off surface): DEVICE_WRITE_OFF_CONFIRMED added as consumed event in §5 and §2C with full handler (total_liability/deposit_forfeited/residual unit-to-paise conversion via RC-07, satisfies_custody_gate sets custody_resolved). CUSTODY_STATE_CHANGED WRITTEN_OFF action removed — returns 200 no-op (WRITTEN_OFF carries no liability amounts; correct surface is DEVICE_WRITE_OFF_CONFIRMED). §7 idempotency row added. OS→Spec trace row added. Fix 3 revert: forced_closure references removed from §3.2 and §5 — ESR v2.19 EXIT_TRIGGER_SETTLEMENT has no forced_closure field; spec cannot reference non-existent ESR fields. OI-PS-05 added to §12 to track required ESR amendment. Consumed event count: 9 → 10. |
| v1.5 (patch 4) | April 1, 2026 | OI-PS-03 RESOLVED: Satyam decision — XS owns sequencing, XS only sends TRANCHE_2 after custody resolves, PS does not queue, PS 422 is a guardrail not the happy path. §3.2, §5, §8, §11 T-08, §11 Scenario 3, §12 all updated. OI-PS-05 RESOLVED as v2 scope: P36 forced closure deferred to v2 — no ESR amendment required for v1. §3.2 updated to state v2 scope explicitly. Cover page, §12 section status, gate conditions, spec status updated. 0 blocking issues. Spec ready for architecture sign-off. |
| v1.5 (patch 6) | April 1, 2026 | Consultant review round 3 fixes. (1) §4 all payload tables: base envelope fields (eventId, aggregateType, actor, correlationId, causationId, occurredAt) removed from per-event payload tables — moved to §4 section note as standard CEF base envelope per Section 1. Payload tables now contain only ESR-registered payload fields, with exact ESR types (Integer not Long). (2) §4 WITHDRAWAL_FAILED emit timing: "withdrawal_request state → FAILED" corrected to "withdrawal_execution state → FAILED" (withdrawal_request has no FAILED state). (3) §11 T-13: "withdrawal_request state=FAILED" corrected to "withdrawal_execution.execution_status=FAILED". (4) §11 T-20: corrected from CUSTODY_STATE_CHANGED WRITTEN_OFF to DEVICE_WRITE_OFF_CONFIRMED as write-off trigger — propagating OI resolution to test section. |
| v1.5 (patch 5) | April 1, 2026 | Phase 2 validation (Spec Generation Protocol v1.1). 5 transition trigger integrity failures fixed: (F1) §4 ASSET_LIABILITY_SETTLED trigger corrected from CUSTODY_STATE_CHANGED→WRITTEN_OFF to DEVICE_WRITE_OFF_CONFIRMED; causationId corrected. (F2) §5 CUSTODY_CONFIRMED auto-TRANCHE_2 removed — contradicted OI-PS-03 resolution; custody_resolved set only, XS sends TRANCHE_2. (F3) §5 DEVICE_WRITE_OFF_CONFIRMED auto-TRANCHE_2 removed — same. (F4) FPV_DEDUCTION/FPV_RELEASED removed from wallet_ledger_entry entry_type examples — no declared trigger source in §2C. (F5) INV-PS-15 annotated as v2 scope only. Additional: §5 EXIT_TRIGGER_SETTLEMENT stale OI-PS-03/OI-PS-05 references cleaned. §3.2 QUEUED freeze behavior implementation note added. |
| v1.5 (patch) | April 1, 2026 | Resolved OI-PS-01 and OI-PS-02. Two-entity withdrawal model (withdrawal_requests + withdrawal_executions) applied throughout: §2B, §4, §6, §7, §8, §9, §11. Carry fee formula `total_accrual_units × RC-03` and deposit claim formulas (RC-07 × RC-04/05/06) applied from SPR v1.17 Rate Card. Banking confirmation commands (/banking-confirmed, /banking-failed) removed — batch processor handles internally. 0 blocking issues. |

---

## Sign-Off

| Role | Name | Date |
|---|---|---|
| System Designer (author) | Adit (SD2) | |
| System Designer (cross-review) | Mukul (SD1) | |
| Architecture Governor (Satyam) | | |

---

## No Invention Declaration (MANDATORY — Hard Gate)

> I confirm that this OS spec does not introduce, modify, or redesign any OS-level behaviour. Every state, event, transition, guard, and parameter in this spec has direct authority in Payment & Settlement OS v1.8 (LOCKED). If any behaviour was unclear in the OS, I have flagged it as an open item — I have not filled the gap with spec-layer invention.

**Signed:** _______________ (Adit, SD2) | **Date:** _______________
**Cross-reviewed:** _______________ (Mukul, SD1) | **Date:** _______________

**ENFORCEMENT:** Missing declaration = automatic reject. Not eligible for cross-review, consultant review, or codegen.

---

## OS → Spec Trace Table (MANDATORY)

| Spec Element | Spec Section | OS Clause Reference | Trace Status |
|---|---|---|---|
| State: ACTIVE | §3.1 | Payment OS v1.8 §4.1 | TRACED |
| State: HOLD | §3.1 | Payment OS v1.8 §4.1 | TRACED |
| State: FROZEN | §3.1 | Payment OS v1.8 §4.1 | TRACED |
| State: SETTLING | §3.1 | Payment OS v1.8 §4.1 | TRACED |
| State: CLOSED | §3.1 | Payment OS v1.8 §4.1 | TRACED |
| State: INITIATED (withdrawal) | §3.1 | Payment OS v1.8 §4.5 | TRACED |
| State: COMPLETED (withdrawal) | §3.1 | Payment OS v1.8 §4.5 | TRACED |
| State: FAILED (withdrawal) | §3.1 | Payment OS v1.8 §4.5 | TRACED |
| Transition: ACTIVE→HOLD | §3.2 | Payment OS v1.8 §4.2 | TRACED |
| Transition: HOLD→ACTIVE | §3.2 | Payment OS v1.8 §4.2 | TRACED |
| Transition: ACTIVE→FROZEN | §3.2 | Payment OS v1.8 §4.2 | TRACED |
| Transition: HOLD→FROZEN | §3.2 | Payment OS v1.8 §4.2 | TRACED |
| Transition: FROZEN→ACTIVE | §3.2 | Payment OS v1.8 §4.2 | TRACED |
| Transition: Any→SETTLING | §3.2 | Payment OS v1.8 §4.2 | TRACED |
| Transition: SETTLING→CLOSED | §3.2 | Payment OS v1.8 §4.2 | TRACED |
| Transition: NEW→INITIATED | §3.2 | Payment OS v1.8 §4.5 | TRACED |
| Transition: INITIATED→COMPLETED | §3.2 | Payment OS v1.8 §4.5 | TRACED |
| Transition: INITIATED→FAILED | §3.2 | Payment OS v1.8 §4.5, §4.4 | TRACED |
| Event: DEPOSIT_BALANCE_UPDATED | §4 | Payment OS v1.8 §7.2, INV-PS-08 | TRACED |
| Event: SETTLEMENT_EXECUTION_COMPLETE | §4 | Payment OS v1.8 §4.7, §7.2, ESR v2.19 §3.10 | TRACED |
| Event: LIABILITY_AUTO_ADJUSTED | §4 | Payment OS v1.8 §2.1 item 4, INV-PAY-06, ESR v2.19 §3.10 | TRACED |
| Event: WITHDRAWAL_INITIATED | §4 | Payment OS v1.8 §4.5, INV-PS-17, INV-PS-21 | TRACED |
| Event: WITHDRAWAL_COMPLETED | §4 | Payment OS v1.8 §4.5, INV-PS-17, INV-PS-21 | TRACED |
| Event: WITHDRAWAL_FAILED | §4 | Payment OS v1.8 §4.5, INV-PS-17, INV-PS-18, INV-PS-21 | TRACED |
| Event: ASSET_LIABILITY_SETTLED | §4 | Payment OS v1.8 §7.2, §4.7, ESR v2.19 §3.9 | TRACED |
| Consumed: SETTLEMENT_LOCKED | §5 | Payment OS v1.8 §7.1 | TRACED |
| Consumed: COMP_POSTURE_CHANGED | §5 | Payment OS v1.8 §7.1, §4.1, §4.2 | TRACED |
| Consumed: SETTLEMENT_CORRECTION_ISSUED | §5 | Payment OS v1.8 §7.1, ESR v2.19 consumers | TRACED |
| Consumed: COMP_INTERVENTION_SUPPORT_CREATED | §5 | Payment OS v1.8 §7.1, ESR v2.19 consumers | TRACED |
| Consumed: CUSTODY_CARRY_FEE_ACCRUED | §5 | Payment OS v1.8 §7.1, ESR v2.19 consumers, SPR v1.17 RC-03 | TRACED — formula: total_accrual_units × RC-03 |
| Consumed: CUSTODY_CONDITION_CLASSIFIED | §5 | Payment OS v1.8 §7.1, §2.1 item 12, SPR v1.17 RC-05/RC-06/RC-07 | TRACED — formulas: RC-07 × RC-05 (DAMAGED), RC-07 × RC-06 (LOST) |
| Consumed: CUSTODY_STATE_CHANGED | §5 | Payment OS v1.8 §7.1, §7.2 DEVICE_RETURN_CREDIT | TRACED |
| Consumed: CUSTODY_CONFIRMED | §5 | Payment OS v1.8 §6.5, §4.7 | TRACED |
| Consumed: DEVICE_WRITE_OFF_CONFIRMED | §5 | Payment OS v1.8 §7.1 (ACS ASSET_LIABILITY_SETTLED consumption), §4.7, ESR v2.19 §3.9 | TRACED |
| Consumed: EXIT_TRIGGER_SETTLEMENT | §5 | Payment OS v1.8 §7.1, §4.7, §5.3, §4.2 (P36 forced closure path) | TRACED |
| Parameter: P158 PA_SETTLEMENT_RESERVE_MODE | §3.4 | Payment OS v1.8 §4.4, SPR v1.17 §13 | TRACED |
| Parameter: P175 PA_WITHDRAWAL_DAYS | §3.4 | Payment OS v1.8 §4.4, INV-PS-16, SPR v1.17 §13 | TRACED |
| Parameter: P176 PA_MAX_WITHDRAWALS_PER_DAY | §3.4 | Payment OS v1.8 §4.4, SPR v1.17 §13 | TRACED |
| Parameter: P192 PA_WITHDRAWAL_TIMEOUT | §3.4 | Payment OS v1.8 §4.5, INV-PS-18, SPR v1.17 §13 | TRACED |
| Three-balance model | §3.3 csp_wallet | Payment OS v1.8 §4.4 | TRACED |
| Withdrawal window guard | §3.2, §6 | Payment OS v1.8 §4.4, INV-PS-16, FM-PAY-06 | TRACED |
| Settlement ordering rule | §5 SETTLEMENT_LOCKED action | Payment OS v1.8 §4.4 settlement ordering rule | TRACED |
| Cross-ledger transfer | §6, §4 DEPOSIT_BALANCE_UPDATED | Payment OS v1.8 §4.6, INV-PS-19, INV-PS-20 | TRACED |
| Exit settlement Tranche 1 + 2 | §5 EXIT_TRIGGER_SETTLEMENT | Payment OS v1.8 §4.7, §5.3 | TRACED |
| POST_EXIT_RECOVERABLE_DUE | §5 EXIT_TRIGGER_SETTLEMENT TRANCHE_2 | Payment OS v1.8 §4.7, INV-PS-15 | TRACED |

---

**Gate conditions — all must be true before sign-off is valid:**
- [x] §12 is CLEAR — no blocking open issues remain (OI-PS-01, OI-PS-02, OI-PS-03, OI-PS-05 RESOLVED; OI-PS-04 non-blocking assumption)
- [ ] No placeholder text remains anywhere in the document
- [ ] No bracketed fill markers `[ ]` remain in any section
- [ ] Every §8 failure row has a structured log code specified
- [ ] Every §1 invariant has an enforcement mechanism and violation pattern specified
- [ ] §2C Approved Inputs is complete — no unlisted input types
- [ ] §2C Timer Detail is complete for every timer listed
- [ ] §3.4 Parameter Bindings lists every SPR parameter this service reads
- [ ] Every §4 event has Classification (CANONICAL/INTERNAL) and Replay safety (REPLAY-SAFE/SIDE-EFFECT-SENSITIVE) specified
- [ ] Every §5 consumed event has State derivation (SEQUENCE-DEPENDENT/TRUTH-DERIVED) and Semantic validation specified
- [ ] Every §5 endpoint has an authorization check specified
- [ ] Every §5 endpoint has an idempotency check specified
- [ ] §9.4 Database migration sequence complete — all migrations listed in order
- [ ] §11.7 Chain test coverage declared
- [ ] No Invention Declaration — signed declaration present + OS→Spec trace table complete with all rows TRACED (no unresolved GAPs)

**Spec status:** DRAFT — 0 blocking issues. Ready for architecture sign-off. (OI-PS-04 non-blocking — counter reset assumption to be documented before build gate. OI-PS-03 and OI-PS-05 RESOLVED.)

---
*Wiom Platform Service OS Spec — Payment Service (PS) v1.5 | Template v2.6 Framework-Agnostic | April 1, 2026*
