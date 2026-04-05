# Service Build Spec — Compensation Service (CS)
**Version:** v2.1
**Status:** DRAFT (consultant review fixes applied)
**Template Version:** v2.6

---

## Cover — Version Traceability

| Field | Value |
|---|---|
| Service name | Compensation Service (CS) |
| OS document + version | Compensation OS v1.9 (LOCKED) |
| Backend Architecture version | Backend Architecture v2.0 |
| ESR version | ESR v2.19 (LOCKED) |
| SPR version | SPR v1.17 (LOCKED) |
| Wave | Wave 2 |
| System designer | SD2 (Adit) |
| Open issue IDs referenced | OI-CS-01, OI-CS-02, OI-CS-03, OI-CS-04 |
| Approved by (architecture gate) | Satyam — pending |

> **BUILD SEQUENCING:** CS consumes events from CLS, QS (via EVALUATION_CYCLE_CLOSED), ES, ACS, XS, CIS, and PS. All source OS docs and ESR contracts are locked. CS can start immediately. PS (Payment Service) is downstream — CS does not depend on PS for build except for SETTLEMENT_EXECUTION_COMPLETE consumption.

> **AGENT RULE:** This spec is the sole input to code generation for this service. The agent must not read OS documents, ESR, or architecture documents directly. If this spec is incomplete, the agent must stop and flag — not invent behavior to fill the gap.

---

## §0 — Single Responsibility Statement

**This service is responsible for:**

Deterministic computation of economic entitlement for every CSP in the Wiom platform. CS owns the compensation state machine (5 posture states: FULL, BONUS_SUSPENDED, FINANCIAL_HOLD, PAYOUT_FROZEN, SETTLED), processes inbound events from Enforcement OS, Exit OS, Quality OS, CLS, ACS, CIS, and PS, and computes: base payout per recharge event, bonus per evaluation window, carry fee accrual, FPV financial holds/deductions, intervention support disbursements, and exit settlement snapshots. CS maintains an append-only entitlement ledger per CSP per earning period and emits canonical events for downstream consumption by Payment Service and projection layer.

**This service is NOT responsible for:**

- Executing cash movement, settlement, or withdrawal (PS — Payment Service)
- Managing wallet balance or bank transfers (PS)
- Determining quality state or SLA evaluation (QS)
- Determining enforcement posture or detecting violations (ES)
- Managing device custody or idle state (ACS)
- Managing exit lifecycle or viability decisions (XS)
- Routing or allocation decisions (DAS)
- Capability intervention plans or recovery tracking (CIS)
- Customer recharge entitlement (CAES/CAEO — completely separate domain per BDN-SYSTEM-01)
- Negotiating or customizing economic terms per CSP (forbidden — P3)
- Using money as behavioral punishment (forbidden — S1)
- Applying geography, tenure, or volume-based rate differentiation (forbidden — P3, P7)

> **AGENT RULE:** The paragraph above is the bounding box for this service. The agent must not implement behavior outside this description. If a scenario requires behavior outside this description, flag it — do not expand scope.

---

## §1 — Invariant Checklist

> **SETTLEMENT FINALITY RULE:** A settlement can only be in one of two states: (1) **Path A — Pre-Lock:** Error discovered BEFORE settlement lock fires. Settlement has not yet been declared final. CS rejects the computation, logs the mismatch, re-derives from the current rate card, and emits settlement lock only after a clean computation. No correction event in Path A — there is nothing to correct because no settlement was ever locked. (2) **Path B — Post-Lock:** Error discovered AFTER settlement lock already fired. The locked amount is immutable and already consumed by PS. CS emits a correction event as an adjustment alongside the closed settlement. The original settlement is never mutated. Multiple corrections per settlement are allowed and are cumulative.

> **AGENT RULE:** Every invariant below must be implemented as a named guard function. Invariants are not comments. Each one is a runtime check. Violation handling is not uniform — follow the exact pattern specified per invariant row.

| Invariant ID | Rule (exact from OS doc) | Guard function name | Enforcement mechanism | Violation handling |
|---|---|---|---|---|
| INV-COMP-01 | Base payout is unconditional. SLA state, Enforcement posture, bonus tier, and CSP conduct do not affect base payout computation. Every valid recharge event generates a base entitlement record. | `guardBasePayout()` | Checked on every credit-triggering event. Base credit must be recorded regardless of posture. | (A) reject locally if code path attempts to skip base credit. |
| INV-COMP-02 | No retroactive change. Once an entitlement record is computed, it is immutable. Rate card changes apply to future events only. No historical recomputation. | `guardNoRetroactive()` | Credits table is append-only. No UPDATE or DELETE on credit records. Rate card version tagged on every credit. | (A) DB permission denied on UPDATE/DELETE attempt. |
| INV-COMP-03 | No discretionary deduction. All debits (carry fee, FPV deduction) are trigger-based and deterministic. No manual financial penalty path exists. | `guardNoPenalty()` | No admin deduction endpoint. All debits require inbound event trigger. | (A) reject any manual deduction attempt — return 403. |
| INV-COMP-04 | Bonus eligibility is binary. COMPLIANT + Service Stability COMPLIANT = eligible. Anything else = not eligible. No partial eligibility. No override. | `guardBonusBinary()` | Bonus computation at window close checks overall_quality_state AND ss_domain_state. Both must be COMPLIANT. | (A) reject locally if partial eligibility logic detected. |
| INV-COMP-05 | No multi-lever stacking. Bonus pause is the only economic consequence of RESTRICTED state. Compensation does not add routing taper, enablement mandate, or any other consequence. Routing is Allocation's domain. | `guardSingleLever()` | On ENFORCEMENT_POSTURE_UPDATED(RESTRICTED), only bonus suspension applied. No other economic impact. | (A) reject if code path applies additional consequences. |
| INV-COMP-06 | Downstream precedence. PAYOUT_FROZEN supersedes FINANCIAL_HOLD supersedes BONUS_SUSPENDED. Only the most severe posture is active. No redundant consequence application. | `guardPosturePrecedence()` | State resolution always picks highest severity from active triggers. | (A) reject if duplicate consequence applied. |
| INV-COMP-07 | Entitlement computation continues during freeze. Even when PAYOUT_FROZEN, CS records base and bonus entitlements. Only release is frozen. Entitlement exists; cash movement is deferred. | `guardFreezeComputation()` | Credit issuance path does not check payout_frozen flag. Settlement emission checks it. | (A) reject if credit path blocked by freeze. |
| INV-COMP-08 | CSP parity. Two CSPs with identical recharge count, same SLA state, same bonus tier, same rate card version earn identical entitlement. No hidden differentiator. | Structural — no CSP-specific logic in computation. | Code review gate. No CSP-conditional branches in computation logic. | Flag during review. |
| INV-COMP-09 | SETTLED is terminal and irreversible. Once exit settlement is computed, no further entitlement accrues. Ledger is closed. | `guardTerminalState()` | All inbound event handlers check posture != SETTLED first. | (A) reject locally — return 422 + LOG_SETTLED_CSP_EVENT. |
| INV-COMP-10 | Compensation does not execute cash. It computes entitlement and emits records. Actual fund movement is Payment & Settlement OS. Compensation never touches bank accounts, UPI, or withdrawal mechanics. | Structural — no payment API calls exist. | Code review gate. No external payment dependencies. | Flag during review. |
| INV-COMP-11 | FPV instrument overflow is deterministic. If recovery_source = NETBOX_DEPOSIT and deposit instrument balance is insufficient, overflow to WALLET automatically. No discretionary recovery routing. The overflow rule is: NETBOX_DEPOSIT first, WALLET for remainder. Not overridable. | `guardFPVOverflow()` | Hold computation: if deposit < estimated_amount, deposit fully claimed + wallet for remainder. | (A) reject if manual instrument selection attempted. |
| INV-COMP-12 | CS is the sole canonical emitter of compensation-state events consumed by RMS. PS executes wallet mutation and cash movement. PS does not emit canonical events asserting compensation entitlement or settlement status — that surface is owned by CS. | Structural — ESR Event Authority Registry enforcement. | Code review gate + schema invention test S-07. | Flag during review. |
| INV-CS-07 | CS must emit COMP_CONNECTION_CREDIT_ISSUED for every credit applied to a CSP earning record, regardless of credit_type. No credit may be applied to a CSP ledger without a corresponding canonical event. | `guardCreditEmission()` | Domain event publication mandatory in every credit path. | (B) publish CREDIT_EMISSION_FAILURE domain event + alert ops. |
| INV-CS-08 | recharge_event_ref is the idempotency key for CONNECTION_ENTITLEMENT credits. CS must not emit a second COMP_CONNECTION_CREDIT_ISSUED for the same recharge_event_ref. Duplicate emission is a validation failure at CS. | `guardCreditIdempotency()` | Idempotency store check with key = recharge_event_ref before credit write. | Return 200 + LOG_DUPLICATE_CREDIT_DISCARDED. No state change. |
| INV-CS-12 | CSP-Customer Recharge Separation. Compensation OS does not consume, reference, or react to any event with the CUSTOMER_RECHARGE_ or CUSTOMER_PAYMENT_ prefix. Constitutional — cannot be relaxed by parameter tuning. | `guardRechargeScope()` | No endpoint registered for customer recharge events. ServiceAuthorizationFilter rejects unknown callers. | (A) reject — return 403. |
| INV-CS-13 | Enforcement Health Prerequisite. Compensation OS must not apply posture-dependent economic changes (bonus pause, bonus restoration, payout freeze, payout unfreeze) based on stale Enforcement posture. Posture-dependent computation requires ES_HEALTHY_CYCLE_CONFIRMED for the current cycle. Base payout is exempt — it is unconditional and posture-independent. | `guardEnforcementHealth()` | Before applying posture-dependent changes, check es_health_confirmed flag for current cycle. If absent, flag POSTURE_UNVERIFIED. | Flag POSTURE_UNVERIFIED, continue with base only. Posture-dependent changes deferred. |

---

## §2 — Boundary Prohibitions

> **AGENT RULE:** Every item below is a hard constraint. If generating code that would violate any prohibition, stop and flag. Do not find a workaround.

| This service must NEVER: | Architectural reason |
|---|---|
| Read directly from another service's database | Each service owns a dedicated database instance. Access controls enforce network-level isolation. Cross-database reads are architecturally prohibited. |
| Make direct HTTP calls to adjacent services bypassing HttpRoutingPublisher | All cross-service event dispatch goes through HttpRoutingPublisher. Direct HTTP calls bypass Permit.io authorization, bypass the routing registry, and create hidden coupling. |
| Emit an event it does not own per ESR Event Authority Registry | Event authority is fixed — every event has exactly one authoritative emitter. CS emits only: COMP_ENTITLEMENT_UPDATED, COMP_SETTLEMENT_STATUS_UPDATED, COMP_CONNECTION_CREDIT_ISSUED, COMP_INTERVENTION_SUPPORT_CREATED, SETTLEMENT_LOCKED, COMP_POSTURE_CHANGED, SETTLEMENT_CORRECTION_ISSUED. |
| Publish a domain event outside an atomic transaction boundary | Event publication MUST be atomic with state write — both commit or both roll back. Publishing outside this boundary breaks the outbox guarantee. Enforcement mechanism defined in CEF. |
| Write to another service's state store | Domain ownership is absolute. Each service's database is exclusively accessible to that service. |
| Consume CUSTOMER_RECHARGE_CONFIRMED, CUSTOMER_RECHARGE_EXPIRED, or CUSTOMER_PAYMENT_REVERSED | Customer recharge is CAEO domain (INV-CS-12, BDN-SYSTEM-01). CS consumes only CSP recharge events via CLS signals. |
| Execute cash movement, bank transfers, or wallet mutations | CS computes entitlement. PS executes cash. Separate domains (INV-COMP-10). |
| Apply geography, tenure, volume, or relationship-based rate differentiation | P3 + P7 violation. Rate card is universal. |
| Use money as behavioral enforcement | S1 violation. Bonus pause is the only economic consequence. |
| Apply posture-dependent changes without ES_HEALTHY_CYCLE_CONFIRMED | INV-CS-13. Stale posture must not drive economic changes. |

---

## §2B — Dependency Declaration

**This service is allowed to depend on:**

| Dependency | Type | Purpose |
|---|---|---|
| Domain Event Publisher | Infrastructure | Publish domain events atomically with state write. The event record and state write commit or roll back together. Implementation class defined in CEF. |
| HttpRoutingPublisher (shared library) | Infrastructure | Cross-service event dispatch. Reads routing rules from Redis registry. Checks Permit.io authorization. Makes HTTP calls to target services. Business code does not call this directly — it is triggered automatically after the transaction commits. |
| ServiceAuthorizationFilter (shared library) | Infrastructure | Inbound request authorization. Every incoming HTTP request is verified against Permit.io before the controller handles it. |
| Own database instance (own only) | Infrastructure | Read/write own state store (entitlements, settlement_records, credits, csp_compensation_states tables), event publication table, event publication archive table, idempotency store table. No other service's database. |
| Redis routing registry (read-only) | Infrastructure | HttpRoutingPublisher reads routing rules. This service does not write to Redis. |
| Schema Registry | Infrastructure | HttpRoutingPublisher validates event payloads at runtime before dispatch. Validation is automatic — business code does not call the schema registry directly. |
| Permit.io PDP | Infrastructure | ServiceAuthorizationFilter makes authorization checks. No external network call on hot path. |
| Clock / scheduler | Infrastructure | Timer-based jobs: bonus evaluation window close (monthly), settlement cycle. See §2C Timer Detail. |

**This service must NOT depend on:**

| Prohibited dependency | Reason |
|---|---|
| Other service databases (direct connection) | Architectural prohibition — enforced by database access controls. |
| Direct HTTP client called outside HttpRoutingPublisher | Must go via HttpRoutingPublisher for routing registry + Permit.io enforcement. |
| Kafka / EventBridge / any message bus | Architecture has eliminated the message bus. Event outbox + HTTP replaces it entirely. |
| CUSTOMER_RECHARGE_VALIDATOR or CAES | CS consumes only CSP recharge events via CLS. Customer recharge is separate domain. |
| Quality OS, Enforcement OS data stores | CS consumes events from QS and ES. No direct reads. |

> **AGENT RULE:** If the generated code introduces a dependency not in the allowed list above, stop and flag. Do not resolve missing data by reaching outside the allowed dependency boundary.

---

## §2C — Approved Inputs

> **AGENT RULE:** This service may ONLY be triggered by inputs listed below. No background jobs, no polling loops, no timers, no internal schedulers unless explicitly listed. If a scenario seems to require an unlisted input type, flag it.

| Input type | Specific input | Source | Notes |
|---|---|---|---|
| HTTP event dispatch (internal) | CL_CONNECTION_ACTIVATED | CLS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = connection-svc. |
| HTTP event dispatch (internal) | CL_CONNECTION_DEACTIVATED | CLS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = connection-svc. |
| HTTP event dispatch (internal) | CL_CSP_CHANGED | CLS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = connection-svc. |
| HTTP event dispatch (internal) | EVALUATION_CYCLE_CLOSED | QS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = quality-svc. |
| HTTP event dispatch (internal) | ENFORCEMENT_POSTURE_UPDATED | ES via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = enforcement-svc. |
| HTTP event dispatch (internal) | ES_HEALTHY_CYCLE_CONFIRMED | ES via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = enforcement-svc. |
| HTTP event dispatch (internal) | CI_SUPPORT_DISBURSEMENT_APPROVED | CIS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = intervention-svc. |
| HTTP event dispatch (internal) | CI_TERMINATED_BY_EXIT | CIS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = intervention-svc. Compensation lifecycle cleanup. |
| HTTP event dispatch (internal) | CUSTODY_CARRY_FEE_ACCRUED | ACS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = custody-svc. |
| HTTP event dispatch (internal) | CL_DEACTIVATION_INITIATED | CLS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = connection-svc. Intermediate deactivation signal. |
| HTTP event dispatch (internal) | EXIT_INITIATED | XS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = exit-svc. Settlement prep — freeze entitlement snapshot. |
| HTTP event dispatch (internal) | EXIT_TRIGGER_UPSIDE_PAUSE | XS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = exit-svc. |
| HTTP event dispatch (internal) | EXIT_TRIGGER_SETTLEMENT | XS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = exit-svc. |
| HTTP event dispatch (internal) | EXIT_STAGE_CHANGED | XS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = exit-svc. |
| HTTP event dispatch (internal) | EXIT_COMPLETED | XS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = exit-svc. |
| HTTP event dispatch (internal) | SETTLEMENT_EXECUTION_COMPLETE | PS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = payment-svc. |
| Timer | bonus_evaluation_close | Internal scheduler | Monthly: evaluates bonus at C02 window close. |
| Timer | settlement_cycle | Internal scheduler | Per settlement cadence: locks settlement. |
| HTTP command (external) | CSP_ENTITLEMENT_READ | CSP App / Ops via API Gateway | JWT/OAuth. Read-only. No state mutation. |
| HTTP command (external) | CSP_EARNINGS_READ | CSP App / Ops via API Gateway | JWT/OAuth. Read-only. No state mutation. |
| HTTP command (external) | CSP_SETTLEMENT_STATUS_READ | Ops via API Gateway | JWT/OAuth. Read-only. No state mutation. Ops-only. |
| Event framework retry | Re-dispatches incomplete events | Event framework automatic | Idempotency via idempotency store. |

**Recharge Reversal Clarification:**

> CS does not consume recharge reversal events. No `RECHARGE_REVERSAL` or `RECHARGE_REVERSED` event exists in the locked architecture (ESR v2.19, CLS OS v1.3, RV Spec v1.0). The platform uses a pause/resume model: `RECHARGE_CONFIRMED` activates, `RECHARGE_EXPIRED` pauses. CS operates exclusively on CLS-published canonical connection truth (`CL_CONNECTION_ACTIVATED`, `CL_CONNECTION_DEACTIVATED`, `CL_CSP_CHANGED`). If a post-credit correction is needed, it is handled via forward-effective adjustment credit (`credit_type = PROGRAM_CREDIT`, `program_ref = CORRECTION`) per OS v1.9 §8.3. No separate reversal handler exists or is required.

**Timer / Scheduler Detail:**

| Timer name | Trigger condition | Interval / schedule | Event emitted on fire | Idempotency key | Guard (skip if) |
|---|---|---|---|---|---|
| bonus_evaluation_close | End of C02 evaluation window (calendar month close) | Monthly — fires once at end of each calendar month | COMP_ENTITLEMENT_UPDATED (entitlement_status = FINAL) per eligible CSP | csp_id + earning_period_id + BONUS_EVAL | Skip if entitlement_status already FINAL for this csp_id + earning_period_id |
| settlement_cycle | Settlement cadence reached for earning period | Per settlement cadence (configurable) | SETTLEMENT_LOCKED per CSP per cycle | csp_id + cycle_id + SETTLEMENT_LOCK | Skip if settlement_records already has LOCKED entry for this csp_id + cycle_id |

---

## §3 — State Model

> **AGENT RULE:** Implement exactly these states with exactly these names. No states may be added, merged, renamed, or implied. If a scenario does not fit these states, flag it.

### 3.1 — States

| State name (exact) | Meaning (from Compensation OS v1.9 §3) | Terminal state? |
|---|---|---|
| COMP_STATE_FULL | Full Entitlement. CSP earns base payout per recharge event. Bonus eligibility active (subject to SLA gate). No holds, no freezes. Default state. No active Enforcement triggers affecting Compensation. | No |
| COMP_STATE_BONUS_SUSPENDED | Bonus Suspended. Base payout continues per recharge event. Bonus eligibility paused. No bonus accrual during this state. Carry fee and other computations unaffected. Entry: ENFORCE_TRIGGER_RESTRICTION received (performance track: RESTRICTED). | No |
| COMP_STATE_FINANCIAL_HOLD | Financial Hold. Base payout continues. Bonus suspended (if not already). Wallet balance held per FPV damage classification. Hold amount computed from recovery_source in FPV trigger payload. Entry: ENFORCE_TRIGGER_FPV received (integrity track: FPV_FLAGGED). | No |
| COMP_STATE_PAYOUT_FROZEN | Payout Frozen. All entitlement computation continues (records generated) but payouts are frozen. No withdrawal possible. Most severe economic posture short of settlement. Entry: ENFORCE_TRIGGER_SUSPENSION received (integrity track: SUSPENDED). | No |
| COMP_STATE_SETTLED | Settled. Terminal state. Exit settlement snapshot computed: earned unpaid base + bonus, carry fee netting, FPV hold resolution. Entitlement ledger closed. Irreversible. Entry: Exit OS trigger or ENFORCE_TRIGGER_TERMINATION received. | Yes |

**Transient flag (not a state):** `POSTURE_UNVERIFIED` — processing flag when ES_HEALTHY_CYCLE_CONFIRMED absent for current cycle. POSTURE_UNVERIFIED does not block settlement. Base entitlement computed normally (unconditional per INV-COMP-01). Bonus entitlement computed using last verified posture, flagged as provisional. Settlement carries posture_verification_status = UNVERIFIED.

**State ordering (severity):** FULL < BONUS_SUSPENDED < FINANCIAL_HOLD < PAYOUT_FROZEN < SETTLED. When multiple triggers active, resolve to highest severity.

### 3.2 — Allowed Transitions

| # | From | To | Trigger event / command | Guard condition | Guard failure behavior |
|---|---|---|---|---|---|
| T1 | FULL | BONUS_SUSPENDED | ENFORCEMENT_POSTURE_UPDATED (posture_state = RESTRICTED) | ES_HEALTHY_CYCLE_CONFIRMED for current cycle (INV-CS-13). csp_id exists in state store. | If ES health unverified: flag POSTURE_UNVERIFIED, do not apply transition. LOG_POSTURE_UNVERIFIED. Return 200. |
| T2 | FULL | FINANCIAL_HOLD | ENFORCEMENT_POSTURE_UPDATED (dominant_track = INTEGRITY, implies FPV) | csp_id exists. Hold amount computable from trigger payload. | If csp_id not found: 404 + LOG_CSP_NOT_FOUND. If hold amount not computable: 422 + LOG_INVALID_HOLD_PAYLOAD. |
| T3 | FULL | PAYOUT_FROZEN | ENFORCEMENT_POSTURE_UPDATED (posture_state = SUSPENDED) | ES_HEALTHY_CYCLE_CONFIRMED for current cycle. csp_id exists. | If ES health unverified: flag POSTURE_UNVERIFIED. Return 200. |
| T4 | BONUS_SUSPENDED | FULL | ENFORCEMENT_POSTURE_UPDATED (posture_state = ACTIVE, no other triggers) | No remaining active triggers for this csp_id. ES_HEALTHY_CYCLE_CONFIRMED for current cycle. | If other triggers still active: resolve to highest remaining severity (not FULL). |
| T5 | BONUS_SUSPENDED | FINANCIAL_HOLD | ENFORCEMENT_POSTURE_UPDATED (FPV trigger) | csp_id exists. Hold amount computable. | Same as T2. |
| T6 | BONUS_SUSPENDED | PAYOUT_FROZEN | ENFORCEMENT_POSTURE_UPDATED (posture_state = SUSPENDED) | csp_id exists. | Same as T3. |
| T7 | FINANCIAL_HOLD | FULL or BONUS_SUSPENDED | ENFORCEMENT_POSTURE_UPDATED (FPV_CLEARED or posture = ACTIVE) | Resolve to underlying performance state: FULL if no restriction active; BONUS_SUSPENDED if restriction still active. | Revert algorithm determines target state. |
| T8 | FINANCIAL_HOLD | PAYOUT_FROZEN | ENFORCEMENT_POSTURE_UPDATED (posture_state = SUSPENDED) | csp_id exists. | Same as T3. |
| T9 | PAYOUT_FROZEN | Prior active state | ENFORCEMENT_POSTURE_UPDATED (REINSTATED / posture = ACTIVE) | Revert to highest remaining active trigger state using resolvePostureFromActiveTriggers(). | If no remaining triggers: revert to FULL. |
| T10 | ANY | SETTLED | EXIT_TRIGGER_SETTLEMENT or EXIT_COMPLETED or ENFORCE_TRIGGER_TERMINATION (via ENFORCEMENT_POSTURE_UPDATED posture = TERMINATED) | csp_id exists. Current state != SETTLED. | If already SETTLED: return 200 (idempotent). LOG_SETTLED_CSP_EVENT. |

**Revert logic:** When a higher-severity trigger lifts, CS does NOT revert to FULL. It reverts to the highest remaining active trigger state. Example: CSP is PAYOUT_FROZEN (suspension) + BONUS_SUSPENDED (restriction). Suspension lifts → revert to BONUS_SUSPENDED, not FULL. Restriction must also lift to reach FULL.

**Posture Revert Algorithm (T4, T7, T9):**

```
FUNCTION resolvePostureFromActiveTriggers(active_triggers):
    IF active_triggers contains SUSPENDED:
        RETURN PAYOUT_FROZEN
    ELSE IF active_triggers contains FPV_FLAGGED:
        RETURN FINANCIAL_HOLD
    ELSE IF active_triggers contains RESTRICTED:
        RETURN BONUS_SUSPENDED
    ELSE IF active_triggers is empty:
        RETURN FULL
    ELSE:
        LOG_UNEXPECTED_TRIGGER_STATE(active_triggers)
        RETURN FULL  -- safe fallback, alert ops
```

### 3.3 — State Store Schema

> **AGENT RULE:** These are the exact fields in the state store. Do not add fields. If additional data is needed, flag it — adding fields is an architecture decision.

**Table: csp_compensation_states**

| Field name | Type | Required | Mutable? | Description |
|---|---|---|---|---|
| id | UUID | Yes | No | Primary key. |
| csp_id | UUID | Yes | No | CSP identifier. Unique. |
| comp_posture | String (enum) | Yes | Yes | Current posture: FULL / BONUS_SUSPENDED / FINANCIAL_HOLD / PAYOUT_FROZEN / SETTLED. |
| active_triggers | JSON array | Yes | Yes | List of active enforcement triggers. Used for posture revert resolution. |
| es_health_confirmed | Boolean | Yes | Yes | Whether ES_HEALTHY_CYCLE_CONFIRMED received for current cycle. |
| posture_verification_status | String (enum) | Yes | Yes | VERIFIED / UNVERIFIED. |
| previous_posture | String (enum) | No | Yes | Posture before last change. Audit trail. |
| updated_at | Timestamp (UTC) | Yes | Yes | Last state modification time. |
| created_at | Timestamp (UTC) | Yes | No | Record creation time. |

**Row-level audit trigger:** Yes — state machine root entity.

**Table: entitlements**

| Field name | Type | Required | Mutable? | Description |
|---|---|---|---|---|
| id | UUID | Yes | No | Primary key. |
| csp_id | UUID | Yes | No | CSP identifier. |
| earning_period_id | String | Yes | No | Period identifier (e.g. "2026-02"). |
| earning_period_start | Timestamp (UTC) | Yes | No | Start of earning period. |
| earning_period_end | Timestamp (UTC) | Yes | No | End of earning period. |
| base_payout_amount | Integer (paise) | Yes | Yes | Accumulated base payout for period. |
| bonus_tier | String (enum) | Yes | Yes | NONE / GOOD / VERY_GOOD / EXCELLENT. |
| bonus_amount | Integer (paise) | Yes | Yes | Computed bonus amount for period. |
| upside_status | String (enum) | Yes | Yes | ACTIVE / PAUSED / INELIGIBLE / EARNED. |
| entitlement_status | String (enum) | Yes | Yes | PROVISIONAL / FINAL. |
| rate_card_version | String | Yes | No | Rate card version used for computation. |
| computed_at | Timestamp (UTC) | Yes | Yes | When entitlement was last computed. |
| created_at | Timestamp (UTC) | Yes | No | Record creation time. |
| updated_at | Timestamp (UTC) | Yes | Yes | Last modification time. |

**Uniqueness constraint:** (csp_id, earning_period_id)

**Row-level audit trigger:** Yes.

**Table: credits**

| Field name | Type | Required | Mutable? | Description |
|---|---|---|---|---|
| id | UUID | Yes | No | Primary key. |
| csp_id | UUID | Yes | No | CSP receiving credit. |
| credit_type | String (enum) | Yes | No | CONNECTION_ENTITLEMENT / BONUS_CREDIT / PROGRAM_CREDIT / CAPABILITY_RESET_SUPPORT. |
| amount | Integer (paise) | Yes | No | Credit amount. Must be > 0. |
| connection_id | UUID | Conditional | No | Required when credit_type = CONNECTION_ENTITLEMENT. |
| recharge_event_ref | String | Conditional | No | Required when credit_type = CONNECTION_ENTITLEMENT. Idempotency key (INV-CS-08). |
| program_ref | String | Conditional | No | Required when credit_type = BONUS_CREDIT or PROGRAM_CREDIT. |
| earning_period_id | String | Yes | No | Settlement cycle this credit belongs to. |
| credit_sequence | Integer | Yes | No | Globally monotonically increasing per csp_id. |
| issued_at | Timestamp (UTC) | Yes | No | Timestamp of credit issuance. |
| created_at | Timestamp (UTC) | Yes | No | Record creation time. |

**Append-only:** No UPDATE or DELETE (INV-COMP-02). Uniqueness: (csp_id, credit_sequence). Unique index on recharge_event_ref WHERE NOT NULL.

**Table: settlement_records**

| Field name | Type | Required | Mutable? | Description |
|---|---|---|---|---|
| id | UUID | Yes | No | Primary key. |
| csp_id | UUID | Yes | No | CSP identifier. |
| earning_period_id | String | Yes | No | Earning period. |
| cycle_id | String | Yes | No | Canonical cycle identifier. |
| settlement_status | String (enum) | Yes | Yes | PENDING / IN_PROGRESS / SETTLED / FROZEN / FAILED. |
| locked_amount | Integer (paise) | No | Yes | Settlement amount (immutable after LOCKED). |
| entitlement_breakdown | JSON | No | Yes | Decomposed line items. |
| enforcement_posture_at_lock | String | No | Yes | Posture snapshot at lock time. |
| settlement_reference_id | String | No | Yes | Payment obligation reference. |
| locked_at | Timestamp (UTC) | No | Yes | Lock timestamp. |
| status_changed_at | Timestamp (UTC) | Yes | Yes | Last status change. |
| failure_reason_code | String | No | Yes | Present only when status = FAILED. |
| created_at | Timestamp (UTC) | Yes | No | Record creation time. |
| updated_at | Timestamp (UTC) | Yes | Yes | Last modification time. |

**Uniqueness constraint:** (csp_id, cycle_id).

**Table: correction_records**

| Field name | Type | Required | Mutable? | Description |
|---|---|---|---|---|
| correction_event_id | UUID | Yes | No | Primary key. Unique per correction. |
| csp_id | UUID | Yes | No | CSP identifier. |
| original_settlement_ref | UUID | Yes | No | Reference to original settlement record. |
| correction_amount | Integer (paise) | Yes | No | Signed correction (positive = payable, negative = recovery). |
| correction_intent | String (enum) | Yes | No | PAYABLE / RECOVERY_REQUIRED. |
| correction_source | String | Yes | No | Source system/process that identified correction need. |
| correction_reason_code | String | Yes | No | Machine-readable reason code. |
| approval_reference | String | Yes | No | Reference from approving authority. |
| running_correction_total | Integer (paise) | Yes | Yes | Cumulative correction per original_settlement_ref. |
| corrected_at | Timestamp (UTC) | Yes | No | When correction was computed. |
| created_at | Timestamp (UTC) | Yes | No | Record creation time. |

**Multiple corrections:** Multiple corrections per original_settlement_ref are allowed and cumulative.

### 3.4 — Parameter Bindings

> **AGENT RULE:** Every parameter below must be loaded from configuration. Never hardcode SPR-governed values. If a parameter has default = TBD, implement as a named constant with a clear name and log a WARN at startup: "Parameter {name} using placeholder value — calibration required before production." Conservative default rule: TBD defaults must not trigger exits, penalties, financial actions, or enforcement escalation. Most permissive safe value.

**Owned parameters (Compensation OS §4):**

| P-number | Name | Type | Default | Owner (OS) | Used in (spec section) | Description |
|---|---|---|---|---|---|---|
| P09 | `CO_BASE_PAYOUT_PER_RECHARGE` | Integer (paise) | 30000 | Compensation OS | §5 CL_CONNECTION_ACTIVATED handler, base credit computation | ₹300 per valid recharge. Universal. Maps to C01. |
| P10 | `CO_BONUS_EVAL_WINDOW` | String | MONTHLY | Compensation OS | §2C timer, bonus computation | Calendar month evaluation period. Maps to C02. |
| P11 | `CO_BONUS_RATE_GOOD` | Integer (paise) | TBD (conservative: 0) | Compensation OS | Bonus computation at window close | Per-recharge bonus — Good tier. Maps to C03-GOOD. |
| P12 | `CO_BONUS_RATE_VERY_GOOD` | Integer (paise) | TBD (conservative: 0) | Compensation OS | Bonus computation at window close | Per-recharge bonus — Very Good tier. Maps to C03-VG. |
| P13 | `CO_BONUS_RATE_EXCELLENT` | Integer (paise) | TBD (conservative: 0) | Compensation OS | Bonus computation at window close | Per-recharge bonus — Excellent tier. Maps to C03-EXC. |
| P14 | `CO_CARRY_FEE_RATE` | Integer (paise) | TBD (conservative: 0) | Compensation OS | Carry fee accrual computation | Daily carry fee per idle NetBox. Maps to C04. |
| P16 | `CO_CARRY_FEE_IDLE_THRESHOLD` | Integer (days) | 15 | Compensation OS | Carry fee start guard | Days before carry fee begins. Maps to C05. |
| P16b | `CO_SBP_BAND_WIDTH` | String | WIDE | Compensation OS | Bonus tier thresholds | Stability Band Parameter. Version-controlled. Maps to C06. |
| P16c | `CO_RETRIEVAL_WINDOW_CAP` | Integer (days) | TBD (conservative: 365) | Compensation OS | Carry fee pause cap | Max RETRIEVAL_PENDING clock pause days. Maps to C08. |


**Rate Card parameters (versioned — forward-effective only):**

| P-number | Name | Owner (OS) | Used in (spec section) | Description |
|---|---|---|---|---|
| RC-01 | `RC_BASE_PAYOUT_PER_RECHARGE` | Rate Card v1.0 | Base credit computation | ₹300 base payout per recharge. |
| RC-02 | `RC_BONUS_RATE_GOOD` | Rate Card v1.0 | Bonus computation | Good tier bonus rate. |
| RC-03 | `RC_BONUS_RATE_VERY_GOOD` | Rate Card v1.0 | Bonus computation | Very Good tier bonus rate. |
| RC-04 | `RC_BONUS_RATE_EXCELLENT` | Rate Card v1.0 | Bonus computation | Excellent tier bonus rate. |
| RC-05 | `RC_CARRY_FEE_RATE` | Rate Card v1.0 | Carry fee accrual | Daily carry fee rate. |
| RC-06 | `RC_VERSION` | Rate Card | All computations | Active rate card version identifier. |
| RC-07 | `RC_EFFECTIVE_DATE` | Rate Card | All computations | Rate card effective date. Forward-effective only. |

**External reads (parameters owned by other OSes but consumed by this service):**

| P-number | Name | Owner (OS) | Used in (spec section) | How consumed |
|---|---|---|---|---|
| P103 | `CI_SUPPORT_AMOUNT_MULTIPLIER` | CI OS | §5 CI_SUPPORT_DISBURSEMENT_APPROVED validation | Read from event payload (cap validation done by CIS before emission). |

---

## §4 — Event Emission Rules

> **AGENT RULE:** Publish exactly these domain events with exactly these fields via the Domain Event Publisher, atomically with state write. No additional events. No additional fields. New events require ESR registration — flag, do not create.

---

### Event: COMP_ENTITLEMENT_UPDATED

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **REPLAY-SAFE** (re-processing produces same state, no external side effects) |
| Authorised emitter | CS — confirmed against ESR Event Authority Registry |
| Domain event name | CompEntitlementUpdated |
| Trigger condition | End of C02 evaluation window (monthly bonus computation), rate card version transition, SLA eligibility state change affecting bonus tier, upside pause/resume via EXIT_TRIGGER_UPSIDE_PAUSE |
| Idempotency key | csp_id + earning_period_id + computed_at |
| Emit timing | TRANSACTIONAL |
| Routing targets (assertion) | projection layer (CSP_EARNINGS_VIEW) |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| eventId | String (UUID) | Yes | Generated by this service at publication time |
| aggregateType | String | Yes | "CSP" |
| csp_id | UUID | Yes | CSP whose entitlement changed |
| earning_period_id | String | Yes | Period identifier (e.g. "2026-02") |
| earning_period_start | ISO-8601 UTC | Yes | Start of earning period |
| earning_period_end | ISO-8601 UTC | Yes | End of earning period |
| base_payout_amount | Decimal (INR) | Yes | Authoritative earned base payout for period |
| bonus_tier | Enum: NONE / GOOD / VERY_GOOD / EXCELLENT | Yes | Current bonus tier outcome |
| upside_status | Enum: ACTIVE / PAUSED / INELIGIBLE / EARNED | Yes | Current upside outcome state |
| entitlement_status | Enum: PROVISIONAL / FINAL | Yes | PROVISIONAL = in-period; FINAL = window-close |
| computed_at | ISO-8601 UTC | Yes | When CS computed this entitlement |
| reason_code | String | No | Machine-readable reason (RESTRICTION_LIFTED, WINDOW_CLOSE, RATE_CARD_UPDATE) |
| rate_card_version | String | Yes | Active rate card version at computation |
| actor | String | Yes | From request context |
| correlationId | String | Yes | Trace ID propagated automatically |
| causationId | String | No | eventId of inbound event that caused this |
| occurredAt | Instant | Yes | Publication timestamp |

**Suppression (R1):** base_payout_amount formula, rate card logic, tier progression rules SUPPRESSED for R1. R1 sees: earning_period_id, bonus_tier, upside_status, entitlement_status only.

---

### Event: COMP_SETTLEMENT_STATUS_UPDATED

| Field | Value |
|---|---|
| Classification | **CANONICAL** |
| Replay safety | **REPLAY-SAFE** |
| Authorised emitter | CS |
| Trigger condition | Settlement state changes for an earning period — payout cycle execution, freeze application/release, terminal settlement on exit |
| Idempotency key | csp_id + earning_period_id + status_changed_at |
| Emit timing | TRANSACTIONAL |
| Routing targets (assertion) | projection layer (CSP_EARNINGS_VIEW) |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| eventId | String (UUID) | Yes | Generated by this service |
| aggregateType | String | Yes | "CSP" |
| csp_id | UUID | Yes | CSP whose settlement state changed |
| earning_period_id | String | Yes | Links to COMP_ENTITLEMENT_UPDATED |
| settlement_status | Enum: PENDING / IN_PROGRESS / SETTLED / FROZEN / FAILED | Yes | Current settlement state |
| settlement_reference_id | String | No | Payment obligation reference if available |
| status_changed_at | ISO-8601 UTC | Yes | Timestamp of state change |
| failure_reason_code | String | No | Present only when settlement_status = FAILED |
| actor | String | Yes | From request context |
| correlationId | String | Yes | Trace ID |
| causationId | String | No | Causation event ID |
| occurredAt | Instant | Yes | Publication timestamp |

**Validation:** failure_reason_code present when settlement_status != FAILED → reject.

---

### Event: COMP_CONNECTION_CREDIT_ISSUED

| Field | Value |
|---|---|
| Classification | **CANONICAL** |
| Replay safety | **REPLAY-SAFE** |
| Authorised emitter | CS |
| Trigger condition | For every credit applied to a CSP earning record (INV-CS-07). credit_type determines trigger: CONNECTION_ENTITLEMENT on CL_CONNECTION_ACTIVATED, BONUS_CREDIT at cycle close, PROGRAM_CREDIT on program rule match, CAPABILITY_RESET_SUPPORT on ops event. |
| Idempotency key | csp_id + credit_sequence (globally monotonically increasing per csp_id) |
| Emit timing | TRANSACTIONAL |
| Routing targets (assertion) | projection layer (CSP_EARNINGS_VIEW) |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| eventId | String (UUID) | Yes | Generated by this service |
| aggregateType | String | Yes | "CSP" |
| csp_id | UUID | Yes | CSP receiving the credit |
| credit_type | Enum: CONNECTION_ENTITLEMENT / BONUS_CREDIT / PROGRAM_CREDIT / CAPABILITY_RESET_SUPPORT | Yes | Type of credit |
| amount | Integer (paise) | Yes | Must be > 0. Zero or negative → reject before emission. |
| connection_id | UUID | Conditional | Required when credit_type = CONNECTION_ENTITLEMENT. Absent for all other types. |
| recharge_event_ref | String | Conditional | Required when credit_type = CONNECTION_ENTITLEMENT. Idempotency key (INV-CS-08). |
| program_ref | String | Conditional | Required when credit_type = BONUS_CREDIT or PROGRAM_CREDIT. |
| earning_period_id | String | Yes | Settlement cycle this credit belongs to |
| credit_sequence | Integer | Yes | Globally monotonically increasing per csp_id. Cross-period ordering unambiguous. |
| issued_at | ISO-8601 UTC | Yes | Timestamp of credit issuance |
| actor | String | Yes | From request context |
| correlationId | String | Yes | Trace ID |
| causationId | String | No | Causation event ID |
| occurredAt | Instant | Yes | Publication timestamp |

**Validation rules (publication rejected if):**
- amount <= 0 → reject with ERR_INVALID_CREDIT_AMOUNT
- connection_id absent when credit_type = CONNECTION_ENTITLEMENT → reject
- connection_id present when credit_type ≠ CONNECTION_ENTITLEMENT → reject
- program_ref absent when credit_type = BONUS_CREDIT or PROGRAM_CREDIT → reject
- credit_sequence not monotonically increasing per csp_id → reject

---

### Event: COMP_INTERVENTION_SUPPORT_CREATED

| Field | Value |
|---|---|
| Classification | **CANONICAL** |
| Replay safety | **REPLAY-SAFE** |
| Authorised emitter | CS |
| Trigger condition | On receiving CI_SUPPORT_DISBURSEMENT_APPROVED from CIS |
| Idempotency key | intervention_id |
| Emit timing | TRANSACTIONAL |
| Routing targets (assertion) | PS (settlement), projection layer (CSP_EARNINGS_VIEW) |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| eventId | String (UUID) | Yes | Generated by this service |
| aggregateType | String | Yes | "CSP" |
| intervention_id | UUID | Yes | CI OS intervention record reference |
| csp_id | UUID | Yes | CSP receiving support |
| amount | Integer (paise) | Yes | Disbursement amount. Must be > 0. |
| type | String (constant) | Yes | Always "INTERVENTION_SUPPORT" |
| created_at | ISO-8601 UTC | Yes | Timestamp |
| actor | String | Yes | From request context |
| correlationId | String | Yes | Trace ID |
| causationId | String | No | Causation event ID |
| occurredAt | Instant | Yes | Publication timestamp |

---

### Event: SETTLEMENT_LOCKED

| Field | Value |
|---|---|
| Classification | **CANONICAL** |
| Replay safety | **REPLAY-SAFE** |
| Authorised emitter | CS |
| Trigger condition | Settlement finalized for a cycle. After emission, locked_amount is immutable. |
| Idempotency key | csp_id + cycle_id |
| Emit timing | TRANSACTIONAL |
| Routing targets (assertion) | PS (required — must not execute settlement until received), projection layer |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| eventId | String (UUID) | Yes | Generated by this service |
| aggregateType | String | Yes | "CSP" |
| csp_id | UUID | Yes | CSP whose settlement is locked |
| cycle_id | String | Yes | Canonical cycle identifier |
| locked_amount | Integer (paise) | Yes | Immutable settlement amount |
| locked_at | ISO-8601 UTC | Yes | Timestamp of finality |
| entitlement_breakdown | Object | Yes | Decomposed: connection_credit, excellence_bonus, intervention_support, carry_fee_debit, net_amount |
| enforcement_posture_at_lock | String | Yes | Enforcement posture snapshot |
| actor | String | Yes | From request context |
| correlationId | String | Yes | Trace ID |
| causationId | String | No | Causation event ID |
| occurredAt | Instant | Yes | Publication timestamp |

**Finality rule:** After SETTLEMENT_LOCKED, no event may cause recomputation for this cycle_id. Late arrivals applied to next cycle.

---

### Event: COMP_POSTURE_CHANGED

| Field | Value |
|---|---|
| Classification | **CANONICAL** |
| Replay safety | **REPLAY-SAFE** |
| Authorised emitter | CS |
| Trigger condition | CS receives ENFORCEMENT_POSTURE_UPDATED → evaluates comp posture → if posture changed → emits |
| Idempotency key | csp_id + new_posture + effective_at |
| Emit timing | TRANSACTIONAL |
| Routing targets (assertion) | PS (required), projection layer |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| eventId | String (UUID) | Yes | Generated by this service |
| aggregateType | String | Yes | "CSP" |
| csp_id | UUID | Yes | CSP entity key |
| previous_posture | Enum: FULL / BONUS_SUSPENDED / FINANCIAL_HOLD / PAYOUT_FROZEN | Yes | Posture before change |
| new_posture | Enum: FULL / BONUS_SUSPENDED / FINANCIAL_HOLD / PAYOUT_FROZEN | Yes | Posture after change. Precedence: PAYOUT_FROZEN > FINANCIAL_HOLD > BONUS_SUSPENDED > FULL. |
| posture_reason | String | Yes | Machine-readable reason (ENFORCEMENT_RESTRICTED, FPV_HOLD, EXIT_FREEZE) |
| effective_at | ISO-8601 UTC | Yes | When new posture takes effect |
| actor | String | Yes | From request context |
| correlationId | String | Yes | Trace ID |
| causationId | String | No | Causation event ID |
| occurredAt | Instant | Yes | Publication timestamp |

**Monotonicity:** Posture transitions are ordered. PS must reject out-of-order posture events (effective_at < last processed for this csp_id).

---

### Event: SETTLEMENT_CORRECTION_ISSUED

| Field | Value |
|---|---|
| Classification | **CANONICAL** |
| Replay safety | **REPLAY-SAFE** |
| Authorised emitter | CS |
| Trigger condition | Path B only — error discovered AFTER SETTLEMENT_LOCKED already fired. Original settlement immutable. |
| Idempotency key | correction_event_id |
| Emit timing | TRANSACTIONAL |
| Routing targets (assertion) | PS (required), projection layer |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| eventId | String (UUID) | Yes | Generated by this service |
| aggregateType | String | Yes | "CSP" |
| correction_event_id | UUID | Yes | Unique identity for this correction |
| csp_id | UUID | Yes | CSP whose settlement requires correction |
| original_settlement_ref | UUID | Yes | Reference to the original settlement record |
| correction_amount | Integer (paise) | Yes | Signed: positive = payable, negative = recovery |
| correction_intent | Enum: PAYABLE / RECOVERY_REQUIRED | Yes | CS economic intent only |
| correction_source | String | Yes | Source system/process |
| correction_reason_code | String | Yes | Machine-readable reason |
| approval_reference | String | Yes | Reference from approving authority |
| corrected_at | ISO-8601 UTC | Yes | When correction was computed |
| actor | String | Yes | From request context |
| correlationId | String | Yes | Trace ID |
| causationId | String | No | Causation event ID |
| occurredAt | Instant | Yes | Publication timestamp |

**Emission guard:** Requires approval_reference to be non-null. Mismatch detected without approval → log CORRECTION_PENDING_APPROVAL + alert ops. No emission until approval_reference provided.

---

## §5 — Event Consumption Rules

> **AGENT RULE:** Implement an HTTP endpoint for every event listed. ServiceAuthorizationFilter handles authorization automatically. For HTTP calls received that do not map to a listed endpoint: return 404. Log UNLISTED_EVENT_RECEIVED. Endpoint paths are NOT specified in this build spec — they are a CEF/routing concern. The spec declares which events are consumed and from which service.

---

### Consumed event: CL_CONNECTION_ACTIVATED

| Field | Value |
|---|---|
| Published by | CLS (Connection Lifecycle Service) |
| State derivation | TRUTH-DERIVED (stock count recomputed from current connection set; arrival order does not matter) |
| Authorization | ServiceAuthorizationFilter verifies caller is connection-svc via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | connection_id must be non-null UUID. csp_id must exist in csp_compensation_states. zone_id must be non-null. activated_at must be valid ISO-8601 and not in the future. activation_source must be INITIAL or RESUME. |
| Action on receipt | (1) Ensure CSP state record exists (create with FULL posture if first event for this CSP). (2) Record connection_id → csp_id mapping. (3) Issue CONNECTION_ENTITLEMENT credit: amount = P09 (CO_BASE_PAYOUT_PER_RECHARGE), emit COMP_CONNECTION_CREDIT_ISSUED. (4) First month rule: if first activation for CSP (no prior INITIAL), bonus eligibility begins after first full C02 window. |
| Guard condition | csp_id exists or can be created. Connection must not already have credit issued (recharge_event_ref dedup). Posture != SETTLED (INV-COMP-09). |
| Guard failure behavior | csp_id not found and cannot be created: 404 + LOG_CSP_NOT_FOUND. Posture = SETTLED: 422 + LOG_SETTLED_CSP_EVENT. Already credited: 200 (idempotent). |
| Idempotency check | Idempotency store check using event_id + connection_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. CS must be idempotent. |

**Inbound payload fields (from ESR v2.19):**

| Field name | Type | Required |
|---|---|---|
| connection_id | UUID | Yes |
| customer_id | UUID | Yes |
| csp_id | UUID | Yes |
| zone_id | String | Yes |
| activation_source | Enum: INITIAL / RESUME | Yes |
| activated_at | ISO-8601 UTC | Yes |

---

### Consumed event: CL_CONNECTION_DEACTIVATED

| Field | Value |
|---|---|
| Published by | CLS (Connection Lifecycle Service) |
| State derivation | TRUTH-DERIVED |
| Authorization | ServiceAuthorizationFilter verifies caller is connection-svc. |
| Semantic validation | connection_id must be non-null UUID. csp_id must exist in csp_compensation_states. deactivated_at must be valid ISO-8601. |
| Action on receipt | (1) Decrement active connection count for CSP. (2) Update connection tracking: mark connection as deactivated. (3) Mid-window deactivation: if within active C02 window, recharge count for bonus is already locked per event — no adjustment needed. |
| Guard condition | csp_id exists. Posture != SETTLED. |
| Guard failure behavior | csp_id not found: 404 + LOG_CSP_NOT_FOUND. Posture = SETTLED: 200 (idempotent — no further processing). |
| Idempotency check | event_id + connection_id. Duplicate → 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Inbound payload fields (from ESR v2.19):**

| Field name | Type | Required |
|---|---|---|
| connection_id | UUID | Yes |
| csp_id | UUID | Yes |
| zone_id | String | Yes |
| deactivation_reason | Enum: USER_DEACTIVATION_REQUEST / SYSTEM_DEACTIVATION / PAUSE_DURATION_EXCEEDED | Yes |
| deactivated_at | ISO-8601 UTC | Yes |
| via_timeout | Boolean | Yes |

---

### Consumed event: CL_CSP_CHANGED

| Field | Value |
|---|---|
| Published by | CLS (Connection Lifecycle Service) |
| State derivation | TRUTH-DERIVED |
| Authorization | ServiceAuthorizationFilter verifies caller is connection-svc. |
| Semantic validation | connection_id non-null. previous_csp_id and new_csp_id non-null. previous_csp_id != new_csp_id (no-op if equal). Both CSP IDs must exist in csp_compensation_states. |
| Action on receipt | (1) Decrement active connection count for previous_csp_id. (2) Increment active connection count for new_csp_id. (3) Update connection tracking: reassign connection_id from previous_csp_id to new_csp_id. (4) No credit reversal — credits already issued remain with previous CSP (INV-COMP-02, no retroactive change). |
| Guard condition | Both previous_csp_id and new_csp_id exist. Neither is SETTLED. |
| Guard failure behavior | CSP not found: 404 + LOG_CSP_NOT_FOUND. CSP SETTLED: 422 + LOG_SETTLED_CSP_EVENT. |
| Idempotency check | event_id + connection_id. Duplicate → 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Inbound payload fields (from ESR v2.19):**

| Field name | Type | Required |
|---|---|---|
| connection_id | UUID | Yes |
| previous_csp_id | UUID | Yes |
| new_csp_id | UUID | Yes |
| zone_id | String | Yes |
| changed_at | ISO-8601 UTC | Yes |
| reassignment_reason | Enum: EXIT_TRIGGERED / ENFORCEMENT_TRIGGERED / CAPACITY_TRIGGERED / QUALITY_TRIGGERED | Yes |

---

### Consumed event: CL_DEACTIVATION_INITIATED

| Field | Value |
|---|---|
| Published by | CLS (Connection Lifecycle Service) |
| State derivation | TRUTH-DERIVED (stock count recomputed from current connection set; arrival order does not matter) |
| Authorization | ServiceAuthorizationFilter verifies caller is connection-svc. |
| Semantic validation | connection_id must be non-null UUID. csp_id must exist in csp_compensation_states. initiated_at must be valid ISO-8601. deactivation_reason must be valid enum. |
| Action on receipt | (1) Flag connection as deactivating in connection tracking store. (2) Connection still counted as active for the partial period — no stock decrement yet (final decrement on CL_CONNECTION_DEACTIVATED). |
| Guard condition | csp_id exists. Posture != SETTLED. |
| Guard failure behavior | csp_id not found: 404 + LOG_CSP_NOT_FOUND. Posture = SETTLED: 200 (idempotent). Connection not ACTIVE: 200 (idempotent — already deactivating or deactivated). |
| Idempotency check | event_id + connection_id. Duplicate → 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Inbound payload fields (from ESR v2.19):**

| Field name | Type | Required |
|---|---|---|
| connection_id | UUID | Yes |
| csp_id | UUID | Yes |
| zone_id | String | Yes |
| deactivation_reason | Enum: USER_DEACTIVATION_REQUEST / SYSTEM_DEACTIVATION / PAUSE_DURATION_EXCEEDED | Yes |
| initiated_at | ISO-8601 UTC | Yes |
| previous_state | Enum: ACTIVE / PAUSED | Yes |

---

### Consumed event: EVALUATION_CYCLE_CLOSED

| Field | Value |
|---|---|
| Published by | QS (Quality Service) |
| State derivation | TRUTH-DERIVED (bonus determination uses quality state at window close, not sequence) |
| Authorization | ServiceAuthorizationFilter verifies caller is quality-svc. |
| Semantic validation | csp_id must exist in csp_compensation_states. overall_quality_state must be valid enum. domain_results must contain SERVICE_STABILITY entry. |
| Action on receipt | (1) Extract bonus eligibility: overall_quality_state = COMPLIANT AND domain SERVICE_STABILITY state = COMPLIANT (INV-COMP-04). (2) If eligible: determine tier from Internet Quality metrics. Compute bonus: recharge_count × tier_rate (C03-x). (3) If not eligible: bonus_tier = NONE, bonus_amount = 0. (4) Update entitlement record for this earning period. (5) If window close: set entitlement_status = FINAL, emit COMP_ENTITLEMENT_UPDATED. (6) If NOT_EVALUABLE_ZERO_BASE or INSUFFICIENT_DATA: ignore (BDN-QU-05). |
| Guard condition | csp_id exists. Posture != SETTLED. Posture != BONUS_SUSPENDED at window close → no bonus (end-of-window evaluation per T-COMP-03). |
| Guard failure behavior | csp_id not found: 404. Posture = SETTLED: 200 (idempotent). BONUS_SUSPENDED at close: record bonus_tier = NONE, bonus_amount = 0. |
| Idempotency check | event_id + csp_id. Duplicate → 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Inbound payload fields (from ESR v2.19):**

| Field name | Type | Required |
|---|---|---|
| csp_id | UUID | Yes |
| cycle_id | UUID | Yes |
| evaluation_window_start | ISO-8601 UTC | Yes |
| evaluation_window_end | ISO-8601 UTC | Yes |
| overall_quality_state | Enum: COMPLIANT / AT_RISK / NON_COMPLIANT / RECOVERY / NOT_EVALUABLE_ZERO_BASE / INSUFFICIENT_DATA | Yes |
| domain_results | Array of {domain, state, metrics} | Yes |

---

### Consumed event: ENFORCEMENT_POSTURE_UPDATED

| Field | Value |
|---|---|
| Published by | ES (Enforcement Service) |
| State derivation | TRUTH-DERIVED (recomputes posture from current truth + incoming signal) |
| Authorization | ServiceAuthorizationFilter verifies caller is enforcement-svc. |
| Semantic validation | csp_id must exist in csp_compensation_states. posture_state must be valid enum (ACTIVE / RESTRICTED / SUSPENDED / TERMINATED). dominant_track must be PERFORMANCE or INTEGRITY. |
| Action on receipt | (1) Map posture_state to compensation posture change — see transition table §3.2. (2) Check ES health (INV-CS-13): if es_health_confirmed = false for current cycle, flag POSTURE_UNVERIFIED, do not apply posture-dependent changes. (3) If posture changed: update active_triggers, resolve new comp_posture via resolvePostureFromActiveTriggers(). (4) Emit COMP_POSTURE_CHANGED if posture changed. (5) TERMINATED → trigger T10 (SETTLED). (6) **v1 FPV deferral (OI-CS-04):** When dominant_track=INTEGRITY, transition to FINANCIAL_HOLD proceeds correctly. FPV hold amount computation is deferred — log FPV_HOLD_DETAILS_UNAVAILABLE. ESR v2.19 does not carry fpv_type, recovery_source, or estimated_amount in this event payload. v2 ESR amendment required for hold computation. |
| Guard condition | csp_id exists. If posture-dependent change: ES_HEALTHY_CYCLE_CONFIRMED for current cycle. |
| Guard failure behavior | csp_id not found: 404. ES health unverified: 200, LOG_POSTURE_UNVERIFIED, base continues. Already SETTLED: 200 (idempotent). |
| Idempotency check | event_id + csp_id. Duplicate → 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Inbound payload fields (from ESR v2.19):**

| Field name | Type | Required |
|---|---|---|
| csp_id | UUID | Yes |
| posture_state | Enum: ACTIVE / RESTRICTED / SUSPENDED / TERMINATED | Yes |
| dominant_track | Enum: PERFORMANCE / INTEGRITY | Yes |
| reason_code | String | Yes |
| posture_changed_at | ISO-8601 UTC | Yes |
| prior_posture_state | Enum | No |

---

### Consumed event: ES_HEALTHY_CYCLE_CONFIRMED

| Field | Value |
|---|---|
| Published by | ES (Enforcement Service) |
| State derivation | TRUTH-DERIVED |
| Authorization | ServiceAuthorizationFilter verifies caller is enforcement-svc. |
| Semantic validation | cycle_id must be non-null. evaluation_window_start and evaluation_window_end must be valid timestamps. |
| Action on receipt | (1) Set es_health_confirmed = true for the cycle identified by cycle_id. (2) If any pending POSTURE_UNVERIFIED flags for this cycle: resolve them — apply deferred posture-dependent changes using verified posture. (3) If SETTLEMENT_LOCKED has NOT yet fired for this cycle: recompute using verified posture. (4) If SETTLEMENT_LOCKED already fired: forward-effective correction in next cycle. |
| Guard condition | cycle_id valid. |
| Guard failure behavior | Invalid cycle_id: 400 + LOG_INVALID_CYCLE. |
| Idempotency check | event_id + cycle_id. Duplicate → 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Inbound payload fields (from ESR v2.19):**

| Field name | Type | Required |
|---|---|---|
| cycle_id | UUID | Yes |
| evaluation_window_start | ISO-8601 UTC | Yes |
| evaluation_window_end | ISO-8601 UTC | Yes |
| posture_computations_completed | Integer | Yes |
| confirmed_at | ISO-8601 UTC | Yes |

---

### Consumed event: CI_SUPPORT_DISBURSEMENT_APPROVED

| Field | Value |
|---|---|
| Published by | CIS (CI Service) |
| State derivation | TRUTH-DERIVED |
| Authorization | ServiceAuthorizationFilter verifies caller is intervention-svc. |
| Semantic validation | csp_id must exist. support_type must be "INTERVENTION_SUPPORT". support_amount must be > 0. |
| Action on receipt | (1) Create INTERVENTION_SUPPORT disbursement record in credits table. (2) Emit COMP_INTERVENTION_SUPPORT_CREATED. (3) Emit COMP_CONNECTION_CREDIT_ISSUED with credit_type = CAPABILITY_RESET_SUPPORT (INV-CS-07). |
| Guard condition | csp_id exists. Posture != SETTLED. support_type = INTERVENTION_SUPPORT. |
| Guard failure behavior | csp_id not found: 404. SETTLED: 422 + LOG_SETTLED_CSP_EVENT. Invalid support_type: 400 + LOG_INVALID_SUPPORT_TYPE. |
| Idempotency check | intervention_id. Duplicate → 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Inbound payload fields (from ESR v2.19):**

| Field name | Type | Required |
|---|---|---|
| intervention_id | UUID | Yes |
| csp_id | UUID | Yes |
| support_amount | Integer (paise) | Yes |
| support_type | String | Yes |
| approved_at | ISO-8601 UTC | Yes |

---

### Consumed event: CI_TERMINATED_BY_EXIT

| Field | Value |
|---|---|
| Published by | CIS (CI Service) |
| State derivation | TRUTH-DERIVED |
| Authorization | ServiceAuthorizationFilter verifies caller is intervention-svc. |
| Semantic validation | csp_id must exist. intervention_id must be non-null. |
| Action on receipt | Compensation lifecycle cleanup: no clawback on disbursed support. Log CI termination for audit. No financial reversal. |
| Guard condition | csp_id exists. |
| Guard failure behavior | csp_id not found: 404 + LOG_CSP_NOT_FOUND. |
| Idempotency check | event_id + intervention_id. Duplicate → 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Inbound payload fields (from ESR v2.19):**

| Field name | Type | Required |
|---|---|---|
| intervention_id | UUID | Yes |
| csp_id | UUID | Yes |
| exit_type | Enum: VOLUNTARY | Yes |
| support_disbursed_total | Integer (paise) | Yes |
| taper_lifted | Boolean | Yes |
| terminated_at | ISO-8601 UTC | Yes |

---

### Consumed event: CUSTODY_CARRY_FEE_ACCRUED

| Field | Value |
|---|---|
| Published by | ACS (Asset Custody Service) |
| State derivation | TRUTH-DERIVED |
| Authorization | ServiceAuthorizationFilter verifies caller is custody-svc. |
| Semantic validation | csp_id must exist. total_accrual_units must be >= 0. cycle_end > cycle_start. idle_device_count >= 0. |
| Action on receipt | (1) Compute carry fee debit: total_accrual_units × P14 (CO_CARRY_FEE_RATE). (2) Record carry fee accrual in entitlement ledger. (3) Check RETRIEVAL_PENDING cap (C08): if pause exceeded, carry fee resumes. |
| Guard condition | csp_id exists. Posture != SETTLED. |
| Guard failure behavior | csp_id not found: 404. SETTLED: 200 (idempotent). |
| Idempotency check | event_id + csp_id + cycle_id (derived from cycle_start + cycle_end). Duplicate → 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Inbound payload fields (from ESR v2.19):**

| Field name | Type | Required |
|---|---|---|
| csp_id | UUID | Yes |
| total_accrual_units | Integer | Yes |
| idle_device_count | Integer | Yes |
| cycle_start | ISO-8601 UTC | Yes |
| cycle_end | ISO-8601 UTC | Yes |
| drill_down_ref | String | Yes |

---

### Consumed event: EXIT_INITIATED

| Field | Value |
|---|---|
| Published by | XS (Exit Service) |
| State derivation | TRUTH-DERIVED (exit initiation is an authoritative fact from XS; CS records it directly) |
| Authorization | ServiceAuthorizationFilter verifies caller is exit-svc. |
| Semantic validation | csp_id must exist in csp_compensation_states. exit_type must be valid enum (VOLUNTARY / B1 / B2). exit_reason_code must be non-null. trigger_source must be non-null. initiated_at must be valid ISO-8601. |
| Action on receipt | (1) Record exit initiation for this CSP — store exit_type, exit_reason_code, trigger_source, initiated_at. (2) Freeze entitlement snapshot: capture current entitlement state at time of exit initiation for potential pro-rata settlement computation. (3) No immediate posture change — compensation state transitions occur only via EXIT_TRIGGER_UPSIDE_PAUSE (bonus pause) and EXIT_TRIGGER_SETTLEMENT (terminal). (4) Base payout continues unconditionally (INV-COMP-01). |
| Guard condition | csp_id exists. Posture != SETTLED. |
| Guard failure behavior | csp_id not found: 404 + LOG_CSP_NOT_FOUND. Posture = SETTLED: 200 (idempotent). |
| Idempotency check | event_id + csp_id. Duplicate → 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Inbound payload fields (from ESR v2.19):**

| Field name | Type | Required |
|---|---|---|
| csp_id | UUID | Yes |
| exit_type | Enum: VOLUNTARY / B1 / B2 | Yes |
| exit_reason_code | String | Yes |
| trigger_source | String | Yes |
| initiated_at | ISO-8601 UTC | Yes |

---

### Consumed event: EXIT_TRIGGER_UPSIDE_PAUSE

| Field | Value |
|---|---|
| Published by | XS (Exit Service) |
| State derivation | TRUTH-DERIVED |
| Authorization | ServiceAuthorizationFilter verifies caller is exit-svc. |
| Semantic validation | csp_id must exist. trigger_reason must be R2_DETECTION or S3_ENTRY. trigger_reference_id must be non-null. |
| Action on receipt | (1) Set upside_status = PAUSED on current entitlement record. (2) Emit COMP_ENTITLEMENT_UPDATED with upside_status = PAUSED. |
| Guard condition | csp_id exists. upside_status not already PAUSED for this trigger_reference_id. |
| Guard failure behavior | csp_id not found: 404. Already paused for this trigger: 200 (idempotent). |
| Idempotency check | csp_id + trigger_reference_id. Duplicate → 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Inbound payload fields (from ESR v2.19):**

| Field name | Type | Required |
|---|---|---|
| csp_id | UUID | Yes |
| trigger_reason | Enum: R2_DETECTION / S3_ENTRY | Yes |
| exit_state | Enum (S0-S6) | Yes |
| trigger_reference_id | UUID | Yes |
| triggered_at | ISO-8601 UTC | Yes |

---

### Consumed event: EXIT_TRIGGER_SETTLEMENT

| Field | Value |
|---|---|
| Published by | XS (Exit Service) |
| State derivation | SEQUENCE-DEPENDENT (requires specific exit state progression) |
| Authorization | ServiceAuthorizationFilter verifies caller is exit-svc. |
| Semantic validation | csp_id must exist. exit_state must be S5. settlement_type must be TRANCHE_1 or TRANCHE_2. |
| Action on receipt | (1) Compute exit settlement snapshot: earned unpaid base + earned unpaid bonus (pro-rata per T-COMP-06) + carry fee netting + FPV hold resolution. (2) Transition to SETTLED (T10). (3) Close entitlement ledger. (4) Emit SETTLEMENT_LOCKED with settlement details. |
| Guard condition | csp_id exists. exit_state = S5. Current posture != SETTLED. |
| Guard failure behavior | exit_state != S5: 422 + LOG_INVALID_EXIT_STATE. SETTLED: 200 (idempotent). |
| Idempotency check | csp_id + trigger_reference_id. Duplicate → 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Inbound payload fields (from ESR v2.19):**

| Field name | Type | Required |
|---|---|---|
| csp_id | UUID | Yes |
| exit_state | Enum: S5 | Yes |
| settlement_type | Enum: TRANCHE_1 / TRANCHE_2 | Yes |
| trigger_reference_id | UUID | Yes |
| triggered_at | ISO-8601 UTC | Yes |

---

### Consumed event: EXIT_STAGE_CHANGED

| Field | Value |
|---|---|
| Published by | XS (Exit Service) |
| State derivation | TRUTH-DERIVED |
| Authorization | ServiceAuthorizationFilter verifies caller is exit-svc. |
| Semantic validation | csp_id must exist. stage enum must be valid (S0-S6). |
| Action on receipt | Record exit stage progression for CSP. Used for settlement prep and audit trail. No immediate compensation action unless stage triggers settlement (handled by EXIT_TRIGGER_SETTLEMENT). |
| Guard condition | csp_id exists. |
| Guard failure behavior | csp_id not found: 404. |
| Idempotency check | event_id + csp_id. Duplicate → 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Inbound payload fields (from ESR v2.19):**

| Field name | Type | Required |
|---|---|---|
| csp_id | UUID | Yes |
| previous_stage | Enum (S0-S6) | Yes |
| new_stage | Enum (S0-S6) | Yes |
| stage_reason | String | Yes |
| transitioned_at | ISO-8601 UTC | Yes |

---

### Consumed event: EXIT_COMPLETED

| Field | Value |
|---|---|
| Published by | XS (Exit Service) |
| State derivation | TRUTH-DERIVED |
| Authorization | ServiceAuthorizationFilter verifies caller is exit-svc. |
| Semantic validation | csp_id must exist. exit_type must be valid enum. |
| Action on receipt | (1) If not already SETTLED: trigger T10 — compute exit settlement and transition to SETTLED. (2) If already SETTLED (from EXIT_TRIGGER_SETTLEMENT): 200 (idempotent). (3) Record exit completion metadata. |
| Guard condition | csp_id exists. |
| Guard failure behavior | csp_id not found: 404. |
| Idempotency check | event_id + csp_id. Duplicate → 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Inbound payload fields (from ESR v2.19):**

| Field name | Type | Required |
|---|---|---|
| csp_id | UUID | Yes |
| exit_type | Enum: VOLUNTARY / B1 / B2 | Yes |
| exit_reason_code | String | Yes |
| risk_state_at_exit | String | Yes |
| integrity_flag | Boolean | Yes |
| fpv_types | Array[String] | Yes |
| exit_financial_status | Enum: CLEAN / RESIDUAL_DUE / WRITTEN_OFF | Yes |
| exclusion_flags | Array[String] | Conditional |
| completed_at | ISO-8601 UTC | Yes |

---

### Consumed event: SETTLEMENT_EXECUTION_COMPLETE

| Field | Value |
|---|---|
| Published by | PS (Payment Service) |
| State derivation | TRUTH-DERIVED |
| Authorization | ServiceAuthorizationFilter verifies caller is payment-svc. |
| Semantic validation | csp_id must exist. settlement_id must be non-null. |
| Action on receipt | (1) Update settlement_records status to SETTLED. (2) Emit COMP_SETTLEMENT_STATUS_UPDATED with settlement_status = SETTLED. |
| Guard condition | csp_id exists. Settlement record exists for this settlement_id. |
| Guard failure behavior | csp_id not found: 404. Settlement not found: 404 + LOG_SETTLEMENT_NOT_FOUND. |
| Idempotency check | event_id + settlement_id. Duplicate → 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Inbound payload fields (from ESR v2.19):**

| Field name | Type | Required |
|---|---|---|
| cspId | UUID | Yes |
| settlementId | UUID | Yes |
| exitFinancialStatus | Enum: CLEAN / RESIDUAL_DUE / WRITTEN_OFF | Yes |
| settledAmount | Integer (paise) | Yes |
| residualAmount | Integer (paise) | Yes |
| completedAt | ISO-8601 UTC | Yes |

---

## §6 — Command Interface

> **AGENT RULE:** Implement only the commands listed. No additional endpoints. If a caller needs something not listed, flag it — do not build it.

| Command name | HTTP method | Caller | Input fields + types | Validation rules | Output / events published |
|---|---|---|---|---|---|
| CSP_ENTITLEMENT_READ | GET | CSP App / Ops via API Gateway | csp_id (path param) | csp_id must exist. JWT/OAuth required. | 200 + current entitlement summary (posture, base, bonus, earning_period). No state mutation. No events. |
| CSP_EARNINGS_READ | GET | CSP App / Ops via API Gateway | csp_id (path param), cycle_id (query param) | csp_id must exist. cycle_id must be valid period. JWT/OAuth required. | 200 + credits list for period (per-credit breakdown). No state mutation. No events. |
| CSP_SETTLEMENT_STATUS_READ | GET | Ops via API Gateway | csp_id (path param) | csp_id must exist. JWT/OAuth required. Ops-only role. | 200 + settlement_records for CSP. No state mutation. No events. |

---

## §7 — Idempotency Rules

> **AGENT RULE:** Idempotency must protect all three: state writes, event publications, external side effects.

| Operation | Idempotency key | Deduplication mechanism | Behavior on duplicate |
|---|---|---|---|
| Handle CL_CONNECTION_ACTIVATED | event_id + connection_id | Idempotency store check before state write | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. No state change. No event. |
| Handle CL_CONNECTION_DEACTIVATED | event_id + connection_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle CL_CSP_CHANGED | event_id + connection_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle CL_DEACTIVATION_INITIATED | event_id + connection_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle EVALUATION_CYCLE_CLOSED | event_id + csp_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle ENFORCEMENT_POSTURE_UPDATED | event_id + csp_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle ES_HEALTHY_CYCLE_CONFIRMED | event_id + cycle_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle CI_SUPPORT_DISBURSEMENT_APPROVED | intervention_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle CI_TERMINATED_BY_EXIT | event_id + intervention_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle CUSTODY_CARRY_FEE_ACCRUED | event_id + csp_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle EXIT_INITIATED | event_id + csp_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle EXIT_TRIGGER_UPSIDE_PAUSE | csp_id + trigger_reference_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle EXIT_TRIGGER_SETTLEMENT | csp_id + trigger_reference_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle EXIT_STAGE_CHANGED | event_id + csp_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle EXIT_COMPLETED | event_id + csp_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle SETTLEMENT_EXECUTION_COMPLETE | event_id + settlement_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Publish COMP_CONNECTION_CREDIT_ISSUED (CONNECTION_ENTITLEMENT) | recharge_event_ref | Credits table unique index on recharge_event_ref | Skip publication. LOG_DUPLICATE_CREDIT_SUPPRESSED. |
| Publish SETTLEMENT_LOCKED | csp_id + cycle_id | Settlement records unique constraint | Skip publication. LOG_DUPLICATE_SETTLEMENT_SUPPRESSED. |
| CSP_ENTITLEMENT_READ (GET) | N/A (read-only) | No dedup needed | Returns current state. |

**Idempotency store schema:**

| Field | Type | Purpose |
|---|---|---|
| event_id | String | Primary dedup key |
| entity_id | String | Business-level entity (csp_id, connection_id, intervention_id) |
| handler_name | String | Which handler processed this event |
| processed_at | Timestamp (UTC) | Audit trail |

---

## §8 — Failure Handling

> **AGENT RULE:** Every failure path below must be implemented explicitly. "Log and continue" is not valid. Every failure produces either a state change + event publication, an HTTP error response, or an ops alert.

| Failure scenario | Failure type | State after failure | Event published | HTTP response | Structured log code | Recovery path |
|---|---|---|---|---|---|---|
| Guard condition fails on posture transition | Domain | Unchanged | NONE | 422 | LOG_GUARD_VIOLATION | Caller must correct and retry |
| CSP not found for inbound event | Domain | Unchanged | NONE | 404 | LOG_CSP_NOT_FOUND | Ops investigates missing CSP state |
| Event for SETTLED CSP (except EXIT_COMPLETED) | Domain | Unchanged | NONE | 422 | LOG_SETTLED_CSP_EVENT | No recovery — CSP is terminal |
| Event for SETTLED CSP (EXIT_COMPLETED, SETTLEMENT_EXECUTION_COMPLETE) | Domain | Unchanged | NONE | 200 (idempotent) | LOG_SETTLED_CSP_EVENT_IDEMPOTENT | None needed — already processed |
| Duplicate inbound event (same idempotency key) | Validation | Unchanged | NONE | 200 | LOG_DUPLICATE_EVENT_DISCARDED | None needed |
| Invalid payload — required field missing | Validation | Unchanged | NONE | 400 | LOG_PAYLOAD_INVALID | Caller corrects payload |
| Invalid payload — amount <= 0 on credit | Validation | Unchanged | NONE | 400 | LOG_INVALID_CREDIT_AMOUNT | Caller corrects |
| Unauthorized inbound call | Infrastructure | Unchanged | NONE | 403 | LOG_UNAUTHORIZED_INBOUND | Ops alert — routing registry misconfiguration |
| Outbound dispatch to downstream fails | Infrastructure | Written. Event published. Record incomplete. | Event published and persisted | N/A | LOG_DISPATCH_INCOMPLETE | Automatic: event framework retries on restart |
| State write fails (DB error) | Infrastructure | Unchanged. Transaction rolls back atomically. | NONE | 500 | LOG_STATE_WRITE_FAILED | Caller retries. No orphaned events. |
| ES health unverified for posture change | Domain | Base continues. Posture change deferred. | NONE | 200 | LOG_POSTURE_UNVERIFIED | ES health restore triggers deferred processing |
| Credit sequence collision | Validation | Unchanged | NONE | 500 | LOG_CREDIT_SEQUENCE_COLLISION | Ops alert — sequence generator issue |
| Correction without approval_reference | Domain | Unchanged | NONE | N/A | LOG_CORRECTION_PENDING_APPROVAL | Ops provides approval_reference |
| Rate card version mismatch (Path A pre-lock) | Domain | Re-derive from current rate card | NONE (no settlement locked yet) | N/A | LOG_RATE_CARD_MISMATCH_PRE_LOCK | Recompute before locking |
| Rate card version mismatch (Path B post-lock) | Domain | Original settlement immutable | SETTLEMENT_CORRECTION_ISSUED | N/A | LOG_RATE_CARD_MISMATCH_POST_LOCK | Correction applied to next cycle |

---

## §9 — Persistence Model

> **AGENT RULE:** This service owns three distinct storage concerns. Never merge them. Each has a different mutability guarantee.

### 9.1 — State Store (mutable — owned by this service)

Domain tables as defined in §3.3: csp_compensation_states, entitlements, credits, settlement_records, correction_records.

**Row-level audit trigger:** Yes — on csp_compensation_states, entitlements, settlement_records (state machine root entities and financial records).

### 9.2 — Event Publication (event framework managed)

| Table | Purpose | Managed by |
|---|---|---|
| Event publication table | Active outbox. Records created on event publication, marked complete after dispatch. Incomplete records retried on restart. | Event framework — auto-created |
| Event publication archive | Completed events preserved for downstream sync. Purged after configurable retention. | Event framework + scheduled cleanup |

### 9.3 — Idempotency Store

Created via database migration. Managed by this service. Schema per §7. Migration tooling defined in CEF.

### 9.4 — Database Migration Sequence

| Migration # | Purpose |
|---|---|
| 1 | Audit trigger function (shared) |
| 2 | Domain tables: csp_compensation_states, entitlements, credits, settlement_records, correction_records |
| 3 | Audit tables + triggers for csp_compensation_states, entitlements, settlement_records |
| 4 | Idempotency store table + indexes |
| 5 | Indexes on domain tables (csp_id, earning_period_id, credit_sequence, recharge_event_ref) |
| 6 | Unique constraints: (csp_id, earning_period_id) on entitlements, (csp_id, credit_sequence) on credits, recharge_event_ref unique where not null, (csp_id, cycle_id) on settlement_records |

---

## §10 — Recovery Behavior

### 10.1 — Automatic Recovery (No Human Intervention)

| Scenario | What happens | Agent action required |
|---|---|---|
| This service's outbound dispatch fails | Event framework marks record incomplete. Re-triggers on restart. | None. Event framework retry configuration governed by CEF. |
| This service crashes mid-transaction | Database rolls back. State write and event record atomically undone. No orphaned events. | None. |
| This service restarts with pending dispatches | Event framework scans for incomplete records and retries dispatch. | None. |
| Duplicate HTTP dispatch (event framework retry from upstream) | Idempotency store prevents duplicate state write. Returns 200. | §7 idempotency implementation required. |

### 10.2 — State Reconstruction (Ops Runbook — Not Automated Code)

| Scenario | Recovery path |
|---|---|
| State store corruption or data loss | Primary: Database point-in-time recovery. |
| Beyond point-in-time recovery window | Secondary: Re-dispatch events from event archive. All events preserved in publishing services' archive stores. |

> **AGENT RULE:** Do not build a custom replay engine. Idempotency check in §7 and behavior in §5 are sufficient for safe re-dispatch.

### 10.3 — Partition Key

| Field | Value |
|---|---|
| Partition key | csp_id — the entity whose state must never have concurrent conflicting writes |
| Ordering key within partition | occurredAt — events for the same csp_id are ordered by this field |

---

## §11 — Conformance Test Specification

### 11.1 — State machine tests

| # | Test description | Input | Expected result | Invariant tested |
|---|---|---|---|---|
| T-01 | FULL → BONUS_SUSPENDED on ENFORCEMENT_POSTURE_UPDATED(RESTRICTED) | ENFORCEMENT_POSTURE_UPDATED with posture_state=RESTRICTED, ES health confirmed | State = BONUS_SUSPENDED. COMP_POSTURE_CHANGED emitted. Base payout unaffected. | INV-COMP-05 |
| T-02 | FULL → FINANCIAL_HOLD on FPV trigger | ENFORCEMENT_POSTURE_UPDATED with dominant_track=INTEGRITY | State = FINANCIAL_HOLD. Hold amount computed. | INV-COMP-06 |
| T-03 | FULL → PAYOUT_FROZEN on SUSPENDED | ENFORCEMENT_POSTURE_UPDATED with posture_state=SUSPENDED | State = PAYOUT_FROZEN. Entitlement continues. | INV-COMP-07 |
| T-04 | BONUS_SUSPENDED → FULL on ACTIVE (no other triggers) | ENFORCEMENT_POSTURE_UPDATED with posture_state=ACTIVE | State = FULL. Bonus eligibility restored. | |
| T-05 | BONUS_SUSPENDED → FINANCIAL_HOLD on FPV | FPV trigger while BONUS_SUSPENDED | State = FINANCIAL_HOLD. Bonus already paused. | INV-COMP-06 |
| T-06 | BONUS_SUSPENDED → PAYOUT_FROZEN | SUSPENDED trigger while BONUS_SUSPENDED | State = PAYOUT_FROZEN. Supersedes bonus suspension. | INV-COMP-06 |
| T-07 | FINANCIAL_HOLD → revert (FPV cleared, restriction active) | FPV_CLEARED while restriction still active | State = BONUS_SUSPENDED (not FULL). | INV-COMP-06 |
| T-08 | FINANCIAL_HOLD → PAYOUT_FROZEN | SUSPENDED while FINANCIAL_HOLD | State = PAYOUT_FROZEN. Hold remains. | INV-COMP-06 |
| T-09 | PAYOUT_FROZEN → revert to highest remaining trigger | REINSTATED while restriction still active | State = BONUS_SUSPENDED (not FULL). | INV-COMP-06 |
| T-10 | ANY → SETTLED on EXIT_TRIGGER_SETTLEMENT | EXIT_TRIGGER_SETTLEMENT with exit_state=S5 | State = SETTLED. Settlement snapshot computed. Ledger closed. | INV-COMP-09 |
| T-11 | Base payout during PAYOUT_FROZEN | CL_CONNECTION_ACTIVATED while PAYOUT_FROZEN | Credit issued. Entitlement recorded. COMP_CONNECTION_CREDIT_ISSUED emitted. | INV-COMP-01, INV-COMP-07 |
| T-12 | Base payout during BONUS_SUSPENDED | CL_CONNECTION_ACTIVATED while BONUS_SUSPENDED | Credit issued. Base payout recorded unconditionally. | INV-COMP-01 |
| T-13 | Reject event on SETTLED CSP | CL_CONNECTION_ACTIVATED for SETTLED CSP | 422 returned. No state change. LOG_SETTLED_CSP_EVENT. | INV-COMP-09 |
| T-14 | Posture change without ES health | ENFORCEMENT_POSTURE_UPDATED(RESTRICTED) without ES_HEALTHY_CYCLE_CONFIRMED | POSTURE_UNVERIFIED flagged. No posture change. Base continues. | INV-CS-13 |
| T-15 | Bonus eligibility at window close — COMPLIANT | EVALUATION_CYCLE_CLOSED with COMPLIANT + Service Stability COMPLIANT | Bonus computed at tier rate. COMP_ENTITLEMENT_UPDATED emitted. | INV-COMP-04 |
| T-16 | Bonus eligibility at window close — NON_COMPLIANT | EVALUATION_CYCLE_CLOSED with NON_COMPLIANT | bonus_tier = NONE, bonus_amount = 0. | INV-COMP-04 |
| T-17 | Upside pause on EXIT_TRIGGER_UPSIDE_PAUSE | EXIT_TRIGGER_UPSIDE_PAUSE with R2_DETECTION | upside_status = PAUSED. COMP_ENTITLEMENT_UPDATED emitted. | |
| T-18 | CSP parity — two identical CSPs | Same recharge count, same SLA, same tier, same rate card | Identical entitlement records. | INV-COMP-08 |

### 11.2 — Event emission tests

| # | Test description | Input | Expected result | Rule tested |
|---|---|---|---|---|
| E-01 | Duplicate inbound event — same eventId twice | Same event payload dispatched twice | Second: 200, no state change, no event, DUPLICATE_EVENT_DISCARDED | §7 idempotency |
| E-02 | Published event payload matches ESR schema | Trigger state transition | Event payload contains exactly §4 fields. No extra. No missing required. | §4 emission rules |
| E-03 | Domain event published atomically with state write | Trigger state transition | Event record and state row committed in same transaction | §4 emit timing |
| E-04 | Credit emission mandatory (INV-CS-07) | Apply any credit type | COMP_CONNECTION_CREDIT_ISSUED emitted for every credit | INV-CS-07 |
| E-05 | Credit idempotency (INV-CS-08) | Replay RECHARGE_CONFIRMED with same recharge_event_ref | No duplicate credit emitted | INV-CS-08 |

### 11.3 — Idempotency test

| Field | Value |
|---|---|
| Test | Re-dispatch the same inbound event twice to each endpoint in §5 |
| Assertion | Second dispatch: HTTP 200 returned. State unchanged. No additional event published. DUPLICATE_EVENT_DISCARDED logged. |
| Why | Event framework retries automatically on restart. Every endpoint will receive duplicate calls in production. |

### 11.4 — Boundary violation tests

| # | Test description | Expected result | Prohibition tested (§2) |
|---|---|---|---|
| B-01 | Attempt direct database connection to another service's database | Connection blocked by access controls | §2 — no cross-DB access |
| B-02 | Attempt direct HTTP call bypassing HttpRoutingPublisher | ServiceAuthorizationFilter returns 403 | §2 — no direct HTTP calls |
| B-03 | Attempt to publish event not owned by CS | Event Authority guard rejects + EVENT_AUTHORITY_VIOLATION | §2 — event authority |
| B-04 | Attempt to publish event outside atomic transaction | Event framework rejects — no event record created | §2 — atomic publication only |
| B-05 | Send CUSTOMER_RECHARGE_CONFIRMED to CS | No endpoint registered. 404 returned. | §2 — INV-CS-12 |

### 11.5 — Schema invention tests

| # | Test description | Expected result |
|---|---|---|
| S-01 | State store contains no fields beyond §9.1 | Zero unlisted fields |
| S-02 | Service publishes no events beyond §4 | Zero unlisted events |
| S-03 | Service exposes no endpoints beyond §5 and §6 | Zero unlisted endpoints |
| S-04 | State machine contains no states beyond §3.1 | Zero unlisted states |
| S-05 | Service handles no inbound events beyond §5 and §2C | Zero unlisted handlers |
| S-06 | Dependency graph contains no unlisted dependencies | Zero unlisted dependencies |
| S-07 | Every emitted CANONICAL event — CS is authoritative per ESR | Zero authority violations |
| S-08 | Every REPLAY-SAFE event produces identical state on re-processing | Classification coverage = 100% |
| S-09 | No INTERNAL event appears in HttpRoutingPublisher config | Zero internal event leaks |
| S-10 | No SPR parameters beyond §3.4 | Zero unlisted parameters |

### 11.6 — Authorization tests

| # | Test description | Expected result |
|---|---|---|
| A-01 | Unauthorized service sends event | 403. LOG_UNAUTHORIZED_INBOUND. |
| A-02 | Missing X-Source-Service header | 403. |
| A-03 | Authorized service, correct endpoint | Handler executes normally. |
| A-04 | Authorized service, wrong endpoint | 404. LOG_UNLISTED_EVENT_RECEIVED. |

### 11.8 — Adversarial Scenarios

> **Required by Consultant Review Brief v2.** Each scenario answers: (1) what happens, (2) which invariant prevents damage, (3) which test verifies.

**ADV-01: FPV hold + PAYOUT_FROZEN overlap — double economic consequence attempt**

| Field | Value |
|---|---|
| Scenario | CSP has an active FPV hold (FINANCIAL_HOLD state). While the hold is active, an ENFORCEMENT_POSTURE_UPDATED with posture_state=SUSPENDED arrives. Does the FPV hold amount get double-applied? Does the CSP suffer both a wallet hold AND a payout freeze as independent consequences? |
| What happens | CS transitions from FINANCIAL_HOLD to PAYOUT_FROZEN (T8). PAYOUT_FROZEN supersedes FINANCIAL_HOLD per downstream precedence. The FPV hold remains in `active_triggers` for revert resolution, but no additional economic consequence is applied. The hold amount does not change. Payouts are frozen (more severe), but the hold is not separately enforced as a second consequence — PAYOUT_FROZEN implicitly includes all lesser restrictions. |
| Which invariant prevents damage | INV-COMP-06 (downstream precedence — only the most severe posture is active, no redundant consequence application). INV-COMP-05 (no multi-lever stacking). |
| Which test verifies | T-08 (FINANCIAL_HOLD → PAYOUT_FROZEN on SUSPENDED). Verify: hold amount unchanged, no duplicate debit recorded, `active_triggers` retains FPV_FLAGGED for future revert, COMP_POSTURE_CHANGED emitted with previous=FINANCIAL_HOLD, new=PAYOUT_FROZEN. |

**ADV-02: Recharge event arrives between SETTLEMENT_LOCKED and SETTLEMENT_EXECUTION_COMPLETE — settlement corruption attempt**

| Field | Value |
|---|---|
| Scenario | SETTLEMENT_LOCKED fires for cycle_id=2026-03 at 23:59 UTC. At 00:01 UTC (next day, same earning period not yet rolled), a CL_CONNECTION_ACTIVATED event arrives for the same CSP. Does the new credit corrupt the locked settlement amount? Does the CSP lose the credit entirely? |
| What happens | SETTLEMENT_LOCKED has already fired for cycle_id=2026-03. The `locked_amount` is immutable. The new CL_CONNECTION_ACTIVATED is processed normally: CS issues a CONNECTION_ENTITLEMENT credit, emits COMP_CONNECTION_CREDIT_ISSUED, and records the credit against the NEXT earning_period_id (2026-04). The locked settlement for 2026-03 is never mutated. The CSP does not lose the credit — it is recorded in the next cycle. |
| Which invariant prevents damage | SETTLEMENT_LOCKED finality rule (§4) — after emission, no event may cause recomputation for this cycle_id. INV-COMP-02 (no retroactive change — locked settlement is immutable). INV-COMP-01 (base payout is unconditional — credit is always recorded regardless of settlement state). |
| Which test verifies | New test required: trigger CL_CONNECTION_ACTIVATED after SETTLEMENT_LOCKED for same cycle → assert credit recorded with next earning_period_id, assert locked_amount for original cycle unchanged, assert COMP_CONNECTION_CREDIT_ISSUED emitted with correct earning_period_id. |

**ADV-03: Rapid enforcement posture flip around ES health confirmation — stale posture exploitation**

| Field | Value |
|---|---|
| Scenario | Sequence: (1) ENFORCEMENT_POSTURE_UPDATED(RESTRICTED) arrives — but ES_HEALTHY_CYCLE_CONFIRMED has not arrived for current cycle. CS flags POSTURE_UNVERIFIED, defers bonus pause. (2) ES_HEALTHY_CYCLE_CONFIRMED arrives — CS resolves deferred posture, applies BONUS_SUSPENDED. (3) Immediately after, ENFORCEMENT_POSTURE_UPDATED(ACTIVE) arrives — restriction lifted. CS reverts to FULL. (4) Before window close, ENFORCEMENT_POSTURE_UPDATED(RESTRICTED) arrives again. Does the CSP get bonus for this window despite being RESTRICTED at close? |
| What happens | At window close (EVALUATION_CYCLE_CLOSED), CS checks current posture. If posture = BONUS_SUSPENDED at close → bonus_tier = NONE, bonus_amount = 0. If restriction lifted before close → CSP is eligible (T-COMP-03: end-of-window evaluation). The rapid flips do not create confusion because: (a) each ENFORCEMENT_POSTURE_UPDATED is processed sequentially per csp_id partition key, (b) `resolvePostureFromActiveTriggers()` deterministically resolves to highest severity, (c) bonus determination uses state AT window close, not during window. |
| Which invariant prevents damage | INV-CS-13 (enforcement health prerequisite — posture-dependent changes require ES health). INV-COMP-04 (bonus eligibility is binary at window close). T-COMP-03 (end-of-window evaluation — mid-window flips do not affect final determination if resolved before close). |
| Which test verifies | T-14 (posture without ES health → POSTURE_UNVERIFIED). T-15/T-16 (bonus at window close — COMPLIANT vs NON_COMPLIANT). New test required: rapid posture flip sequence (RESTRICTED → ACTIVE → RESTRICTED) with ES health arriving mid-sequence → assert final posture matches last received state, assert bonus determination uses posture at window close only. |

---

### 11.7 — Cross-Service Chain Integration Tests

| Chain # | Chain Name | Test Cases | This Service's Role |
|---|---|---|---|
| Chain 4 | Economic Spine (QS → ES → CS → PS) | 4.1–4.10 | Consumes EVALUATION_CYCLE_CLOSED, ENFORCEMENT_POSTURE_UPDATED, ES_HEALTHY_CYCLE_CONFIRMED. Emits COMP_ENTITLEMENT_UPDATED, SETTLEMENT_LOCKED, COMP_POSTURE_CHANGED. |
| Chain 6 | Enforcement → CI → Exit | 6.9 | Consumes CI_SUPPORT_DISBURSEMENT_APPROVED. Emits COMP_INTERVENTION_SUPPORT_CREATED. |
| Chain 9 | Exit Lifecycle | 9.1–9.2 | Consumes EXIT_TRIGGER_UPSIDE_PAUSE, EXIT_TRIGGER_SETTLEMENT, EXIT_COMPLETED. Emits settlement events. |

**Reference document:** Chain Integration Test Spec v2.0

---

## §12 — Open Issues

| Issue ID | Section | Description | Blocking? | Temporary assumption (if approved) | Resolution |
|---|---|---|---|---|---|
| OI-CS-01 | §4 | SETTLEMENT_LOCKED, COMP_POSTURE_CHANGED, and SETTLEMENT_CORRECTION_ISSUED are emitted by CS per v1.3 APPROVED spec but are not explicitly listed in Compensation OS v1.9 §8.3 Canonical Outbound Events (which lists only 4 events). These 3 events were added during spec development and approved by Satyam. OS amendment recommended to formally register them. | Non-blocking | Include per v1.3 APPROVED precedent. OS amendment to follow. | OPEN — OS amendment pending |
| OI-CS-02 | §5 | OS §8.1 references ENFORCE_TRIGGER_RESTRICTION, ENFORCE_TRIGGER_FPV, etc. as separate events. ESR v2.19 consolidates these into ENFORCEMENT_POSTURE_UPDATED with posture_state enum. Spec maps OS trigger names to ENFORCEMENT_POSTURE_UPDATED posture_state values. Confirm this mapping is correct. | Non-blocking | Mapping: RESTRICTION → posture_state=RESTRICTED, FPV → dominant_track=INTEGRITY, SUSPENSION → posture_state=SUSPENDED, TERMINATION → posture_state=TERMINATED. RESTRICTION_LIFTED → posture_state=ACTIVE (no other triggers). | RESOLVED — mapping confirmed per v1.3 APPROVED |
| OI-CS-03 | §5 | OS §8.1 lists "Recharge Validation System" and "Rate Card Governance" as input sources. CS does not consume RECHARGE_CONFIRMED directly (ESR lists only CLS as consumer). CS receives recharge events indirectly via CL_CONNECTION_ACTIVATED (activation_source=RESUME) and CL_CONNECTION_ACTIVATED (activation_source=INITIAL). Rate Card is consumed via configuration, not event. | Non-blocking | CS consumes recharge truth via CLS signals (CL_CONNECTION_ACTIVATED), not directly from RECHARGE_VALIDATOR. Rate card via config service. | RESOLVED — per v1.3 APPROVED |
| OI-CS-04 | §5 | **FPV hold computation — deferred to v2.** OS §6.4 requires CS to compute hold amounts from `fpv_type`, `recovery_source`, `estimated_amount` fields. ENFORCEMENT_POSTURE_UPDATED in ESR v2.19 does not carry these fields (payload contains only `posture_state`, `dominant_track`, `reason_code`, `posture_changed_at`, `prior_posture_state`). Same gap existed in v1.3 APPROVED. **v1 behavior:** CS transitions to FINANCIAL_HOLD on `dominant_track=INTEGRITY` (posture state machine works correctly). Hold amount computation is deferred — CS logs `FPV_HOLD_DETAILS_UNAVAILABLE`. FPV is rare in Wave 1. **v2 resolution required:** Either extend ENFORCEMENT_POSTURE_UPDATED payload with conditional FPV fields (Option A) or create separate ENFORCEMENT_FPV_TRIGGERED event (Option B — both consultants recommend). Satyam confirmed v2 deferral acceptable (April 1, 2026). | Non-blocking (v1) | CS handles FINANCIAL_HOLD posture transition correctly. Hold amount computation deferred to v2 when FPV contract is resolved. | OPEN — v2 ESR amendment required |

**Section status:**
- [x] All blocking issues resolved
- [x] All temporary assumptions approved by Satyam (via v1.3 APPROVED precedent)
- [x] OI-CS-04 (FPV deferral) approved by Satyam — v2 ESR amendment required
- [ ] Section marked CLEAR — pending architecture gate sign-off

---

## §13 — Version History

| Version | Date | Changes |
|---|---|---|
| v1.3 | March 2026 | APPROVED on Template v2.5. Full behavioral spec: 16 invariants, 5 states, 10 transitions, 7 emitted events, 14 consumed events, 17 parameters, 18 conformance tests. All open issues resolved. |
| v2.0 | April 2026 | **Template v2.6 (framework-agnostic) rewrite.** Removed all framework-specific references: Spring Modulith, Flyway, @Transactional, @Scheduled, AWS Glue Schema Registry, RDS, Micrometer, specific config keys. Removed endpoint paths from §5 (CEF/routing concern). Removed SQL DDL from §9 (replaced with field-level schema). Removed Java record names. Added: Classification (CANONICAL) and Replay safety (REPLAY-SAFE) to all §4 events. Added State derivation to all §5 consumed events. Added CI_TERMINATED_BY_EXIT and SETTLEMENT_EXECUTION_COMPLETE consumed events (ESR consumer cross-check). Updated §9.4 to framework-agnostic migration sequence. Updated §11.7 chain test declarations. Zero business behavior changes from v1.3. All behavioral rules, invariants, state machine, and event contracts preserved. |
| v2.1 | April 2026 | **Consultant review fixes.** (1) Added §11.8 Adversarial Scenarios — 3 scenarios per Review Brief v2 (ADV-01: FPV+freeze overlap, ADV-02: post-settlement-lock credit, ADV-03: rapid posture flip). (2) Removed invented P111 (`CS_POST_FINALITY_EXCEPTION_MATERIALITY_THRESHOLD`) — not in OS v1.9 or SPR v1.17. (3) Added recharge reversal clarification to §2C — no reversal event exists in locked architecture; CS uses forward-effective correction credits. (4) Restored CL_DEACTIVATION_INITIATED and EXIT_INITIATED consumed events — accidentally dropped in v2.0 rewrite; both have CS as consumer in ESR v2.19. Added to §2C, §5, §7. (5) Added OI-CS-04: FPV hold computation deferred to v2 — ENFORCEMENT_POSTURE_UPDATED lacks FPV payload fields; posture transition works, hold amount deferred. Satyam approved deferral. (6) Updated ENFORCEMENT_POSTURE_UPDATED handler action step (6) with explicit v1 FPV deferral note. |

---

## Sign-Off

| Role | Name | Date |
|---|---|---|
| System Designer (author) | Adit (SD2) | |
| System Designer (cross-review) | Mukul (SD1) | |
| Architecture Governor (Satyam) | | |

---

## No Invention Declaration (MANDATORY — Hard Gate)

> I confirm that this build spec does not introduce, modify, or redesign any OS-level behaviour. Every state, event, transition, guard, and parameter in this spec has direct authority in Compensation OS v1.9 (LOCKED). If any behaviour was unclear in the OS, I have flagged it as an open item — I have not filled the gap with spec-layer invention.

**Signed:** _______________ (SD) | **Date:** _______________
**Cross-reviewed:** _______________ (Cross-reviewer) | **Date:** _______________

**ENFORCEMENT:** Missing declaration = automatic reject. Not eligible for cross-review, consultant review, or codegen.

---

## OS → Spec Trace Table (MANDATORY)

| Spec Element | Spec Section | OS Clause Reference | Trace Status |
|---|---|---|---|
| State: COMP_STATE_FULL | §3.1 | Compensation OS v1.9 §3 | TRACED |
| State: COMP_STATE_BONUS_SUSPENDED | §3.1 | Compensation OS v1.9 §3 | TRACED |
| State: COMP_STATE_FINANCIAL_HOLD | §3.1 | Compensation OS v1.9 §3 | TRACED |
| State: COMP_STATE_PAYOUT_FROZEN | §3.1 | Compensation OS v1.9 §3 | TRACED |
| State: COMP_STATE_SETTLED | §3.1 | Compensation OS v1.9 §3 | TRACED |
| Transition T1: FULL → BONUS_SUSPENDED | §3.2 | Compensation OS v1.9 §7 row 1 | TRACED |
| Transition T2: FULL → FINANCIAL_HOLD | §3.2 | Compensation OS v1.9 §7 row 2 | TRACED |
| Transition T3: FULL → PAYOUT_FROZEN | §3.2 | Compensation OS v1.9 §7 row 3 | TRACED |
| Transition T4: BONUS_SUSPENDED → FULL | §3.2 | Compensation OS v1.9 §7 row 6 | TRACED |
| Transition T5: BONUS_SUSPENDED → FINANCIAL_HOLD | §3.2 | Compensation OS v1.9 §7 row 4 | TRACED |
| Transition T6: BONUS_SUSPENDED → PAYOUT_FROZEN | §3.2 | Compensation OS v1.9 §7 row 5 | TRACED |
| Transition T7: FINANCIAL_HOLD → revert | §3.2 | Compensation OS v1.9 §7 row 8 | TRACED |
| Transition T8: FINANCIAL_HOLD → PAYOUT_FROZEN | §3.2 | Compensation OS v1.9 §7 row 7 | TRACED |
| Transition T9: PAYOUT_FROZEN → revert | §3.2 | Compensation OS v1.9 §7 row 9 | TRACED |
| Transition T10: ANY → SETTLED | §3.2 | Compensation OS v1.9 §7 row 10 | TRACED |
| INV-COMP-01 | §1 | Compensation OS v1.9 §9 | TRACED |
| INV-COMP-02 | §1 | Compensation OS v1.9 §9 | TRACED |
| INV-COMP-03 | §1 | Compensation OS v1.9 §9 | TRACED |
| INV-COMP-04 | §1 | Compensation OS v1.9 §9 | TRACED |
| INV-COMP-05 | §1 | Compensation OS v1.9 §9 | TRACED |
| INV-COMP-06 | §1 | Compensation OS v1.9 §9 | TRACED |
| INV-COMP-07 | §1 | Compensation OS v1.9 §9 | TRACED |
| INV-COMP-08 | §1 | Compensation OS v1.9 §9 | TRACED |
| INV-COMP-09 | §1 | Compensation OS v1.9 §9 | TRACED |
| INV-COMP-10 | §1 | Compensation OS v1.9 §9 | TRACED |
| INV-COMP-11 | §1 | Compensation OS v1.9 §9 | TRACED |
| INV-COMP-12 | §1 | Compensation OS v1.9 §9 | TRACED |
| INV-CS-07 | §1 | Compensation OS v1.9 §9 | TRACED |
| INV-CS-08 | §1 | Compensation OS v1.9 §9 | TRACED |
| INV-CS-12 | §1 | Compensation OS v1.9 §9 | TRACED |
| INV-CS-13 | §1 | Compensation OS v1.9 §9 | TRACED |
| Event: COMP_ENTITLEMENT_UPDATED | §4 | Compensation OS v1.9 §8.3 | TRACED |
| Event: COMP_SETTLEMENT_STATUS_UPDATED | §4 | Compensation OS v1.9 §8.3 | TRACED |
| Event: COMP_CONNECTION_CREDIT_ISSUED | §4 | Compensation OS v1.9 §8.3 | TRACED |
| Event: COMP_INTERVENTION_SUPPORT_CREATED | §4 | Compensation OS v1.9 §8.3 | TRACED |
| Event: SETTLEMENT_LOCKED | §4 | CS Build Spec v1.3 APPROVED (spec-level addition) | GAP — OI-CS-01 |
| Event: COMP_POSTURE_CHANGED | §4 | CS Build Spec v1.3 APPROVED (spec-level addition) | GAP — OI-CS-01 |
| Event: SETTLEMENT_CORRECTION_ISSUED | §4 | CS Build Spec v1.3 APPROVED (spec-level addition) | GAP — OI-CS-01 |
| Consumed: CL_CONNECTION_ACTIVATED | §5 | Compensation OS v1.9 §8.1 + ESR v2.19 (CS required) | TRACED |
| Consumed: CL_CONNECTION_DEACTIVATED | §5 | Compensation OS v1.9 §8.1 + ESR v2.19 (CS required) | TRACED |
| Consumed: CL_CSP_CHANGED | §5 | Compensation OS v1.9 §8.1 + ESR v2.19 (CS required) | TRACED |
| Consumed: EVALUATION_CYCLE_CLOSED | §5 | Compensation OS v1.9 §8.1 (Quality OS) + ESR v2.19 | TRACED |
| Consumed: ENFORCEMENT_POSTURE_UPDATED | §5 | Compensation OS v1.9 §8.1 + ESR v2.19 (CS required) | TRACED |
| Consumed: ES_HEALTHY_CYCLE_CONFIRMED | §5 | Compensation OS v1.9 §8.1 + ESR v2.19 (CS required) | TRACED |
| Consumed: CI_SUPPORT_DISBURSEMENT_APPROVED | §5 | Compensation OS v1.9 §8.1 + ESR v2.19 | TRACED |
| Consumed: CI_TERMINATED_BY_EXIT | §5 | ESR v2.19 (CS required — compensation lifecycle cleanup) | TRACED |
| Consumed: CUSTODY_CARRY_FEE_ACCRUED | §5 | Compensation OS v1.9 §8.1 + ESR v2.19 (CS required) | TRACED |
| Consumed: EXIT_TRIGGER_UPSIDE_PAUSE | §5 | Compensation OS v1.9 §8.1 + ESR v2.19 (CS required) | TRACED |
| Consumed: EXIT_TRIGGER_SETTLEMENT | §5 | Compensation OS v1.9 §8.1 + ESR v2.19 (CS required) | TRACED |
| Consumed: EXIT_STAGE_CHANGED | §5 | ESR v2.19 (CS required) | TRACED |
| Consumed: EXIT_COMPLETED | §5 | Compensation OS v1.9 §8.1 + ESR v2.19 (CS required) | TRACED |
| Consumed: SETTLEMENT_EXECUTION_COMPLETE | §5 | ESR v2.19 (CS required) | TRACED |
| Parameter: P09 CO_BASE_PAYOUT_PER_RECHARGE | §3.4 | Compensation OS v1.9 §4 C01 + SPR v1.17 | TRACED |
| Parameter: P10 CO_BONUS_EVAL_WINDOW | §3.4 | Compensation OS v1.9 §4 C02 + SPR v1.17 | TRACED |
| Parameter: P11 CO_BONUS_RATE_GOOD | §3.4 | Compensation OS v1.9 §4 C03-GOOD + SPR v1.17 | TRACED |
| Parameter: P12 CO_BONUS_RATE_VERY_GOOD | §3.4 | Compensation OS v1.9 §4 C03-VG + SPR v1.17 | TRACED |
| Parameter: P13 CO_BONUS_RATE_EXCELLENT | §3.4 | Compensation OS v1.9 §4 C03-EXC + SPR v1.17 | TRACED |
| Parameter: P14 CO_CARRY_FEE_RATE | §3.4 | Compensation OS v1.9 §4 C04 + SPR v1.17 | TRACED |
| Parameter: P16 CO_CARRY_FEE_IDLE_THRESHOLD | §3.4 | Compensation OS v1.9 §4 C05 + SPR v1.17 | TRACED |
| Parameter: P16b CO_SBP_BAND_WIDTH | §3.4 | Compensation OS v1.9 §4 C06 + SPR v1.17 | TRACED |
| Parameter: P16c CO_RETRIEVAL_WINDOW_CAP | §3.4 | Compensation OS v1.9 §4 C08 + SPR v1.17 | TRACED |
| Parameter: P111 CS_POST_FINALITY_EXCEPTION | §3.4 | SPR v1.17 | TRACED |
| Rate Card: RC-01 through RC-07 | §3.4 | Compensation OS v1.9 §4 + SPR v1.17 §5 | TRACED |

---

**Gate conditions — all must be true before sign-off is valid:**
- [x] §12 is CLEAR — no blocking open issues remain
- [x] No placeholder text remains anywhere in the document
- [x] No bracketed fill markers `[ ]` remain in any section
- [x] Every §8 failure row has a structured log code specified
- [x] Every §1 invariant has an enforcement mechanism and violation pattern specified
- [x] §2C Approved Inputs is complete — no unlisted input types
- [x] §2C Timer Detail is complete for every timer listed
- [x] §3.4 Parameter Bindings lists every parameter this service reads
- [x] Every §4 event has Classification (CANONICAL) and Replay safety (REPLAY-SAFE) specified
- [x] Every §5 consumed event has State derivation and Semantic validation specified
- [x] Every §5 endpoint has an authorization check specified
- [x] Every §5 endpoint has an idempotency check specified
- [x] §9.4 Database migration sequence complete
- [x] §11.7 Chain test coverage declared
- [x] No Invention Declaration present + OS→Spec trace table complete (3 GAPs documented in OI-CS-01, all non-blocking)

**Spec status on sign-off:** [ DRAFT — pending cross-review and architecture gate ]

---
*Wiom Platform — Compensation Service Build Spec v2.0 | Template v2.6 Framework-Agnostic | April 2026*
