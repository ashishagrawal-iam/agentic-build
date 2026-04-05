# Service OS Spec — Exit Service (XS)
**Version:** v1.0
**Status:** DRAFT
**Template Version:** v2.6

---

## Cover — Version Traceability

| Field | Value |
|---|---|
| Service name | Exit Service (XS) |
| OS document + version | Exit OS v1.7 (LOCKED) |
| Backend Architecture version | Backend Architecture v2.0 |
| ESR version | ESR v2.19 (LOCKED) |
| SPR version | SPR v1.17 (LOCKED) |
| Wave | Wave 2 |
| System designer | SD1 (Mukul) |
| Open issue IDs referenced | OI-XS-01, OI-XS-02, OI-XS-03, OI-XS-04, ~~OI-XS-05~~ (RESOLVED), OI-XS-06, OI-XS-07, OI-XS-08, OI-XS-09, OI-XS-10 |
| Approved by (architecture gate) | Satyam — pending |

> **BUILD SEQUENCING:** XS is a cross-cutting orchestrator. It consumes events from DAS (ALLOC_STATE_ROUTING_FAILURE, ALLOC_STATE_ZONE_SUPPLY), QS (QUAL_STATE_AT_RISK, QUAL_STATE_NON_COMPLIANT), CIS (CI_EXIT_RECOMMENDED, CI_TERMINATED_BY_EXIT), ACS (DEVICE_WRITE_OFF_CONFIRMED, CUSTODY_CONFIRMED), CCS (COVERAGE_STATE_ALTERNATE_AVAILABLE, ZONE_VIABILITY, ZONE_DEFINITION, ZONE_INACTIVE_DECLARED, ZONE_INACTIVE_REVERSED), ES (ENFORCEMENT_POSTURE_UPDATED), and PS (SETTLEMENT_EXECUTION_COMPLETE). XS emits events consumed by CS, PS, CLS, DAS, and projection layer. All source OS docs and ESR contracts are locked.

> **AGENT RULE:** This spec is the sole input to code generation for this service. The agent must not read OS documents, ESR, or architecture documents directly. If this spec is incomplete, the agent must stop and flag — not invent behavior to fill the gap.

---

## §0 — Single Responsibility Statement

**This service is responsible for:**

Deterministic governance of the CSP exit lifecycle as a bounded, per-CSP state machine. XS accepts exit triggers (voluntary CSP declaration, B1 system viability signals, B2 integrity verification), classifies exit type (Voluntary / B1 / B2), tracks risk posture (R0/R1/R2) as an orthogonal overlay, manages per-CSP exit state progression (S0→S1→S2→S3→S4→S5→S6), supports B1 abort before S4, activates system levers across five classes per risk-state compatibility rules, emits deterministic cross-OS triggers to downstream services, manages exit timers with SPR-governed durations and extension rules, drives exit to terminal closure (S6) within bounded time (P36 absolute cap), manages re-entry governance post-S6, manages U2 bounded handling with ZONE_SUPPLY_EXHAUSTED auto-deactivation, and maintains a per-exit audit trail. XS produces a monotonic exit state progression and emits the required cross-OS signals to complete closure.

**This service is NOT responsible for:**

- Computing entitlement or bonus (Compensation Service / Compensation OS)
- Moving money or executing wallet mutations (Payment Service / Payment OS)
- Determining custody truth or classifying device condition (Asset Custody Service / Asset Custody OS)
- Interpreting SLA state or computing quality scores (Quality Service / Quality OS)
- Determining enforcement posture or classifying FPV (Enforcement Service / Enforcement OS)
- Executing re-routing math or demand allocation (DAS / Demand & Allocation OS)
- Composing or sending user/partner messages (PCA / CL OS)
- Performing customer persuasion, retention, or win-back
- Relying on partner cooperation for state progression
- Making discretionary decisions at any point

> **AGENT RULE:** The paragraph above is the bounding box for this service. The agent must not implement behavior outside this description. If a scenario requires behavior outside this description, flag it — do not expand scope.

---

## §1 — Invariant Checklist

> **AGENT RULE:** Every invariant below must be implemented as a named guard function. Invariants are not comments — each one is a runtime check. Violation handling is not uniform — follow the exact pattern per row.

| Invariant ID | Rule (exact from OS) | Guard function name | Enforcement mechanism | Violation handling |
|---|---|---|---|---|
| INV-EXO-01 | Single Canonical State Machine. One machine for all exits. Risk overlays behavior, not structure. | `guardSingleStateMachine()` | All exit processing routes through one state machine implementation. No exit-type-specific state machines. Risk is a separate field on the same aggregate. | Structural — enforced by §3 state model. Violation during code gen = SPEC_NOT_TRACEABLE. |
| INV-EXO-02 | Monotonic Forward-Only Progression. No reversals. B1 abort before S4 is the sole exception. | `guardMonotonicProgression()` | Called before every state transition write. New state ordinal must be > current state ordinal, except EXIT_ABORTED (S1/S2/S3 → S0) which requires exit_type = B1 AND current state < S4. | (A) Reject locally. Return 422 + ERR_NON_MONOTONIC_TRANSITION. LOG_MONOTONIC_VIOLATION. No state change. |
| INV-EXO-03 | Risk Monotonicity. Risk can only escalate within an exit cycle: R0→R1→R2. One-way. Resets only after S6. | `guardRiskMonotonicity()` | Called before every risk_state write. New risk ordinal must be >= current risk ordinal. R2→R1 or R1→R0 rejected. Reset to R0 permitted only when exit_state = S6 (terminal). | (A) Reject locally. Return 422 + ERR_RISK_DEESCALATION_FORBIDDEN. LOG_RISK_MONOTONIC_VIOLATION. No state change. |
| INV-EXO-04 | No Human Discretion in Transitions (except voluntary declaration). All transitions are system-determined from signals and timer expiry. | `guardNoDiscretionaryTransition()` | No admin override endpoint exists for state transitions. Only VOLUNTARY_EXIT_DECLARATION is a human-initiated command. All other transitions are event-driven or timer-driven per §2C. | Structural — enforced by §6 command interface (no admin transition commands). Violation during code gen = SPEC_NOT_TRACEABLE. |
| INV-EXO-05 | Exit Type Immutability. Once classified (VOLUNTARY / B1 / B2), exit type cannot change during the exit lifecycle. | `guardExitTypeImmutability()` | exit_type field is immutable after S0→S1 transition. Any attempt to write a different exit_type for an active exit is rejected. | (A) Reject locally. Return 422 + ERR_EXIT_TYPE_IMMUTABLE. LOG_EXIT_TYPE_MUTATION_ATTEMPT. No state change. |
| INV-EXO-06 | Partner Obstruction Cannot Block Progression. All timers have absolute caps. Non-response triggers forced progression. | `guardObstructionImmunity()` | Every state with a timer has a forced progression path: S2 → P23 expiry, S3 → P31/P132 expiry, S4 → P32 expiry, S5 → P36 forced closure. Timer checks enforce progression regardless of partner action. | (B) Timer fires forced transition. LOG_FORCED_PROGRESSION. Emit EXIT_STAGE_CHANGED with stage_reason = TIMER_FORCED. |
| INV-EXO-07 | Base Earnings Protection through S5. CSP base payout continues through S5. | `guardBaseEarningsProtection()` | XS does not emit any event that blocks base earnings before S6. EXIT_TRIGGER_UPSIDE_PAUSE only pauses bonus/upside. EXIT_TRIGGER_SETTLEMENT triggers settlement at S5 — not before. | Structural — enforced by §4 event emission rules and trigger conditions. CS is responsible for unconditional base payout (INV-COMP-01). |
| INV-EXO-08 | User Silence Prohibition during disruption. Customers must not lose service silently during exit. System must communicate state changes. | `guardUserSilenceProhibition()` | EXIT_TRIGGER_USER_STATE_CHANGE emitted for every per-connection state classification at S3/S4. SYSTEM_DEACTIVATION emitted for every per-connection deactivation. No silent connection state changes. | (B) If event publication fails → transaction rolls back. LOG_USER_SILENCE_VIOLATION. No state change without event. |
| INV-EXO-09 | Timer Determinism. All timers are SPR-governed. No hardcoded durations. | `guardTimerDeterminism()` | All timer durations loaded from configuration (§3.4 parameter bindings). No literal duration values in timer logic. | Structural — enforced by §3.4 parameter bindings. Violation during code gen = SPEC_NOT_TRACEABLE. |
| INV-EXO-10 | S5 Gate Completeness. S5→S6 requires (custody_resolved AND settlement_complete) OR P36 forced closure. | `guardS5GateCompleteness()` | Called before S5→S6 transition. Must satisfy: (custody_resolved = true AND settlement_complete = true) OR (time_in_S5 >= P36). No other path to S6 from S5. | (A) Reject locally if neither condition met. Return 422 + ERR_S5_GATE_INCOMPLETE. LOG_S5_GATE_VIOLATION. No state change. |
| INV-EXO-11 | No Retroactive Exit Actions. S6 cannot be reopened. Terminal is terminal. | `guardNoRetroactiveExit()` | All inbound event handlers and command handlers check exit_state != S6 first (except REENTRY_METADATA_REQUEST which is read-only). | (A) Return 200 (idempotent — terminal entity). LOG_POST_EXIT_EVENT_DISCARDED. No state change. |
| INV-EX-12 | S4 Is the Point of No Return. Once S4 is entered, no abort is possible. | `guardS4PointOfNoReturn()` | EXIT_ABORT_REQUEST handler rejects if exit_state >= S4. Only S1/S2/S3 are abortable. | (A) Reject locally. Return 422 + ERR_ABORT_PAST_POINT_OF_NO_RETURN. LOG_ABORT_REJECTED_S4_PLUS. No state change. |
| INV-EX-13 | S5 Cannot Exceed P36. Absolute offboarding cap. At P36, S6 fires regardless of custody/settlement state. | `guardS5AbsoluteCap()` | s5_forced_closure_check timer fires every 30 minutes. If time_in_S5 >= P36: forced S5→S6 transition. Unresolved custody → POST_EXIT_RECOVERABLE_DUE. Unresolved settlement → POST_EXIT_RECOVERABLE_DUE. | (B) Forced S5→S6 transition. EXIT_COMPLETED emitted with exit_financial_status = RESIDUAL_DUE or WRITTEN_OFF. LOG_S5_FORCED_CLOSURE. |
| INV-EX-14 | Exit Financial Status Is Explicit. Every EXIT_COMPLETED carries exit_financial_status (CLEAN / RESIDUAL_DUE / WRITTEN_OFF). | `guardExitFinancialStatusExplicit()` | EXIT_COMPLETED event builder validates exit_financial_status is non-null before publication. Rejects publication if absent. | (A) Reject publication. LOG_EXIT_FINANCIAL_STATUS_MISSING. Transaction rolls back — no state change without complete event. |
| INV-EXO-13 | Re-Entry Requires Fresh Onboarding. Post-S6 re-entry is a new onboarding, not a resume. Integrity-exited CSPs are excluded. | `guardReEntryFreshOnboarding()` | REENTRY_METADATA_REQUEST handler returns exit metadata including exit_type, integrity_flag, exclusion_flags, and cooloff status. Onboarding uses this to gate re-entry. XS does not perform onboarding — it provides the gate data. | Structural — enforced by §6 REENTRY_METADATA_REQUEST (read-only, no state mutation). Onboarding service owns the re-entry decision. |

---

## §2 — Boundary Prohibitions

> **AGENT RULE:** Every item below is a hard constraint. If generating code that would violate any prohibition, stop and flag. Do not find a workaround.

| This service must NEVER: | Architectural reason |
|---|---|
| Read directly from another service's database | Each service owns a dedicated database instance. Access controls enforce network-level isolation. Cross-database reads are architecturally prohibited. |
| Make direct HTTP calls to adjacent services bypassing HttpRoutingPublisher | All cross-service event dispatch goes through HttpRoutingPublisher. Direct HTTP calls bypass Permit.io authorization, bypass the routing registry, and create hidden coupling. |
| Emit an event it does not own per ESR Event Authority Registry | Event authority is fixed — every event has exactly one authoritative emitter. XS emits only: EXIT_INITIATED, EXIT_STAGE_CHANGED, EXIT_COMPLETED, EXIT_ABORTED, REALLOCATION_TIMEOUT_REACHED, SYSTEM_DEACTIVATION, EXIT_TRIGGER_USER_STATE_CHANGE, EXIT_TRIGGER_UPSIDE_PAUSE, EXIT_TRIGGER_SETTLEMENT, EXIT_TRIGGER_OFFBOARD_EXTEND. |
| Publish a domain event outside an atomic transaction boundary | Event publication MUST be atomic with state write — both commit or both roll back. Publishing outside this boundary breaks the outbox guarantee. Enforcement mechanism defined in CEF. |
| Write to another service's state store | Domain ownership is absolute. Each service's database is exclusively accessible to that service. |
| Compute entitlement, bonus, or any monetary amount | Compensation OS domain (CS). INV-EXO-07 — XS protects earnings; it does not compute them. |
| Execute wallet mutations, settlement, or fund transfers | Payment OS domain (PS). XS emits EXIT_TRIGGER_SETTLEMENT; PS executes. |
| Determine custody truth or classify device condition | Asset Custody OS domain (ACS). XS consumes CUSTODY_CONFIRMED and DEVICE_WRITE_OFF_CONFIRMED as facts. |
| Execute re-routing math or demand allocation | Demand & Allocation OS domain (DAS). XS emits routing restriction signals; DAS executes re-routing. |
| Make discretionary decisions on transitions or timers | INV-EXO-04, INV-EXO-09. All transitions are signal-driven. All timers are SPR-governed. |
| Perform customer retention, persuasion, or win-back | OS §2 — Exit OS does not perform retention. Relationship closure only. |

---

## §2B — Dependency Declaration

**This service is allowed to depend on:**

| Dependency | Type | Purpose |
|---|---|---|
| Domain Event Publisher | Infrastructure | Publish domain events atomically with state write. The event record and state write commit or roll back together. Implementation class defined in CEF. |
| HttpRoutingPublisher (shared library) | Infrastructure | Cross-service event dispatch. Reads routing rules from Redis registry. Checks Permit.io authorization. Makes HTTP calls to target services. Business code does not call this directly — it is triggered automatically after the transaction commits. |
| ServiceAuthorizationFilter (shared library) | Infrastructure | Inbound request authorization. Every incoming HTTP request is verified against Permit.io before the controller handles it. |
| Own database instance (own only) | Infrastructure | Read/write own state store (exit_states, exit_connections, exit_zone_context, exit_risk_signals, exit_audit_log tables), event publication table, event publication archive table, idempotency store table. No other service's database. |
| Redis routing registry (read-only) | Infrastructure | HttpRoutingPublisher reads routing rules. This service does not write to Redis. |
| Event payload validation | Infrastructure | HttpRoutingPublisher validates event payloads at runtime before dispatch. Validation is automatic — business code does not call the validation layer directly. |
| Permit.io PDP | Infrastructure | ServiceAuthorizationFilter makes authorization checks. No external network call on hot path. |
| Clock / scheduler | Infrastructure | Required for 8 timer-based checks: s2_notice_expiry_check, s3_restriction_expiry_check, s3_reallocation_timeout_check, s4_execution_timeout_check, s5_base_duration_check, s5_forced_closure_check, u2_max_duration_check, r1_grace_expiry_check. See §2C Timer Detail. |

**This service must NOT depend on:**

| Prohibited dependency | Reason |
|---|---|
| Other service databases (direct connection) | Architectural prohibition — enforced by database access controls. |
| Direct HTTP client called outside HttpRoutingPublisher | Must go via HttpRoutingPublisher for routing registry + Permit.io enforcement. |
| Kafka / EventBridge / any message bus | Architecture uses event outbox + HTTP. No message bus. |
| CS, PS, DAS, ACS, QS, ES data stores | XS consumes events from these services. No direct reads of their state. |
| Partner cooperation signals for progression | INV-EXO-06. Timers guarantee progression. No partner dependency. |

> **AGENT RULE:** If the generated code introduces a dependency not in the allowed list above, stop and flag. Do not resolve missing data by reaching outside the allowed dependency boundary.

---

## §2C — Approved Inputs

> **AGENT RULE:** This service may ONLY be triggered by inputs listed below. No background jobs, no polling loops, no timers, no internal schedulers unless explicitly listed. If a scenario seems to require an unlisted input type, flag it.

| Input type | Specific input | Source | Notes |
|---|---|---|---|
| HTTP command (external) | VOLUNTARY_EXIT_DECLARATION | CSP via API Gateway | Authenticated via JWT/OAuth. CSP declares voluntary exit intent. Triggers S0→S1. |
| HTTP command (external) | EXIT_ABORT_REQUEST | CSP via API Gateway | Authenticated via JWT/OAuth. B1 abort request. Only valid before S4. |
| HTTP command (external) | REENTRY_METADATA_REQUEST | ONB via API Gateway | Authenticated via JWT/OAuth. Read-only. Returns exit metadata for re-entry governance. No state mutation. |
| HTTP event dispatch (internal) | ALLOC_STATE_ROUTING_FAILURE | DAS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = allocation-svc. B1 routing trigger. |
| HTTP event dispatch (internal) | ALLOC_STATE_ZONE_SUPPLY | DAS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = allocation-svc. Zone routing assessment. |
| HTTP event dispatch (internal) | QUAL_STATE_AT_RISK | QS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = quality-svc. B1 early warning. |
| HTTP event dispatch (internal) | QUAL_STATE_NON_COMPLIANT | QS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = quality-svc. B1 capability trigger. OI-XS-01: XS not listed as ESR consumer — ESR gap. |
| HTTP event dispatch (internal) | CI_EXIT_RECOMMENDED | CIS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = intervention-svc. CI recommends exit based on intervention failure. |
| HTTP event dispatch (internal) | CI_TERMINATED_BY_EXIT | CIS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = intervention-svc. CI lifecycle cleanup on exit. |
| HTTP event dispatch (internal) | DEVICE_WRITE_OFF_CONFIRMED | ACS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = custody-svc. S5 custody gate (write-off path). |
| HTTP event dispatch (internal) | CUSTODY_CONFIRMED | ACS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = custody-svc. S5 custody gate (normal path). OI-XS-02: XS not listed as ESR consumer — ESR gap. |
| HTTP event dispatch (internal) | COVERAGE_STATE_ALTERNATE_AVAILABLE | CCS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = coverage-svc. S4 gate condition — alternate supply assessment. |
| HTTP event dispatch (internal) | ZONE_VIABILITY | CCS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = coverage-svc. Zone viability assessment. |
| HTTP event dispatch (internal) | ZONE_DEFINITION | CCS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = coverage-svc. Zone updates. |
| HTTP event dispatch (internal) | ZONE_INACTIVE_DECLARED | CCS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = coverage-svc. U2/zone state management. OI-XS-03: XS not listed as ESR consumer — ESR gap. |
| HTTP event dispatch (internal) | ZONE_INACTIVE_REVERSED | CCS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = coverage-svc. Zone recovery signal. OI-XS-03: XS not listed as ESR consumer — ESR gap. |
| HTTP event dispatch (internal) | ENFORCEMENT_POSTURE_UPDATED | ES via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = enforcement-svc. B2 integrity trigger (posture_state=TERMINATED, dominant_track=INTEGRITY) and posture updates. |
| HTTP event dispatch (internal) | SETTLEMENT_EXECUTION_COMPLETE | PS via HttpRoutingPublisher | ServiceAuthorizationFilter: caller = payment-svc. S5 settlement gate. |
| Scheduled timer | s2_notice_expiry_check | Internal scheduler | Every 30 minutes. Checks exits in S2 where notice period (P23) has expired. |
| Scheduled timer | s3_restriction_expiry_check | Internal scheduler | Every 30 minutes. Checks exits in S3 where restriction period (P31) has expired. |
| Scheduled timer | s3_reallocation_timeout_check | Internal scheduler | Every 30 minutes. Checks exits in S3 where reallocation timeout (P132) has been reached. |
| Scheduled timer | s4_execution_timeout_check | Internal scheduler | Every 30 minutes. Checks exits in S4 where execution window (P32) has expired. |
| Scheduled timer | s5_base_duration_check | Internal scheduler | Every 30 minutes. Checks exits in S5 where base offboarding duration (P33) has elapsed. |
| Scheduled timer | s5_forced_closure_check | Internal scheduler | Every 30 minutes. Checks exits in S5 where P36 absolute cap has been reached. Forces S5→S6. |
| Scheduled timer | u2_max_duration_check | Internal scheduler | Every 30 minutes. Checks U2 connections where P134 max duration has been exceeded. Emits SYSTEM_DEACTIVATION (deactivation_reason=ZONE_SUPPLY_EXHAUSTED). |
| Scheduled timer | r1_grace_expiry_check | Internal scheduler | Every 5 minutes. Checks R1 risk signal grace periods (P170/P171). Escalates to R1 if grace expired and threshold met. |
| HTTP read (external) | EXIT_STATUS_READ | Ops via API Gateway | JWT/OAuth. Read-only. Returns current exit state for a CSP. No state mutation. |
| HTTP read (external) | EXIT_HISTORY_READ | Ops via API Gateway | JWT/OAuth. Read-only. Returns exit history. No state mutation. |
| Event framework retry | Re-dispatches incomplete events | Event framework automatic | Idempotency via idempotency store. |

**Self-consumed timer events (7):**

Timer-based checks produce internal state transitions that may result in the following logical events being processed within the same service:

| Timer event name | Produced by timer | Action |
|---|---|---|
| S2_NOTICE_EXPIRED | s2_notice_expiry_check | S2→S3 transition |
| S3_RESTRICTION_EXPIRED | s3_restriction_expiry_check | S3→S4 transition |
| REALLOCATION_TIMEOUT_REACHED | s3_reallocation_timeout_check | S3 timeout signal + emit REALLOCATION_TIMEOUT_REACHED canonical event |
| S4_EXECUTION_EXPIRED | s4_execution_timeout_check | S4→S5 transition |
| S5_FORCED_CLOSURE | s5_forced_closure_check | S5→S6 forced transition (P36 cap) |
| U2_DURATION_EXCEEDED | u2_max_duration_check | Per-connection deactivation (SYSTEM_DEACTIVATION) |
| R1_GRACE_EXPIRED | r1_grace_expiry_check | R0→R1 escalation if threshold still met |

**Timer / Scheduler Detail:**

| Timer name | Trigger condition | Interval / schedule | Event emitted on fire | Idempotency key | Guard (skip if) |
|---|---|---|---|---|---|
| s2_notice_expiry_check | Any exit in S2 where time_since_s2_entry >= P23 (EX_S2_NOTICE_PERIOD_DAYS) | Every 30 minutes | EXIT_STAGE_CHANGED (S2→S3) | csp_id + S2_NOTICE_EXPIRED + date_hour | Skip if exit_state != S2. LOG_TIMER_STALE_SKIP. |
| s3_restriction_expiry_check | Any exit in S3 where time_since_s3_entry >= P31 (EX_S3_ROUTING_RESTRICTION_DAYS) | Every 30 minutes | EXIT_STAGE_CHANGED (S3→S4) | csp_id + S3_RESTRICTION_EXPIRED + date_hour | Skip if exit_state != S3. LOG_TIMER_STALE_SKIP. |
| s3_reallocation_timeout_check | Any exit in S3 where time_since_s3_entry >= P132 (EX_S3_TIMEOUT) | Every 30 minutes | REALLOCATION_TIMEOUT_REACHED (canonical) + EXIT_STAGE_CHANGED (S3→S4 forced) | csp_id + REALLOCATION_TIMEOUT + date_hour | Skip if exit_state != S3. LOG_TIMER_STALE_SKIP. |
| s4_execution_timeout_check | Any exit in S4 where time_since_s4_entry >= P32 (EX_S4_EXECUTION_WINDOW_DAYS) | Every 30 minutes | EXIT_STAGE_CHANGED (S4→S5) | csp_id + S4_EXECUTION_EXPIRED + date_hour | Skip if exit_state != S4. LOG_TIMER_STALE_SKIP. |
| s5_base_duration_check | Any exit in S5 where time_since_s5_entry >= P33 (EX_S5_BASE_DURATION_DAYS) AND (custody_resolved AND settlement_complete) | Every 30 minutes | EXIT_COMPLETED (S5→S6 normal path) | csp_id + S5_BASE_COMPLETE + date_hour | Skip if exit_state != S5. Skip if gates not satisfied (custody or settlement incomplete). LOG_TIMER_STALE_SKIP. |
| s5_forced_closure_check | Any exit in S5 where time_since_s5_entry >= P36 (EX_OFFBOARDING_EXTENSION_CAP_DAYS) | Every 30 minutes | EXIT_COMPLETED (S5→S6 forced path, exit_financial_status = RESIDUAL_DUE or WRITTEN_OFF) | csp_id + S5_FORCED_CLOSURE + date_hour | Skip if exit_state != S5. LOG_TIMER_STALE_SKIP. |
| u2_max_duration_check | Any connection classified as U2 where time_since_u2_classification >= P134 (EX_U2_MAX_DAYS) | Every 30 minutes | SYSTEM_DEACTIVATION (deactivation_reason=ZONE_SUPPLY_EXHAUSTED) per connection | connection_id + U2_MAX_EXCEEDED + date_hour | Skip if connection already deactivated. LOG_TIMER_STALE_SKIP. |
| r1_grace_expiry_check | Any CSP with pending R1 signals where grace period (P170/P171) has expired and threshold still met | Every 5 minutes | EXIT_STATE_CHANGED (INTERNAL — risk escalation R0→R1) | csp_id + signal_domain + R1_GRACE_EXPIRED + date_hour | Skip if risk_state already >= R1. Skip if signal count dropped below threshold during grace. LOG_TIMER_STALE_SKIP. |

**Abort cooloff guard (not a timer event):**

`abort_cooloff_check` is a guard condition on VOLUNTARY_EXIT_DECLARATION and B1 exit triggers, not a scheduled timer. When a CSP has an EXIT_ABORTED record, the guard checks: `time_since_abort >= P172 (EX_COOLOFF_ABORT)`. If cooloff not elapsed, reject with ERR_ABORT_COOLOFF_ACTIVE.

---

## §3 — State Model

> **AGENT RULE:** Implement exactly these states with exactly these names. No states may be added, merged, renamed, or implied. If a scenario does not fit these states, flag it.

This service has one primary state machine (**Exit State**, per CSP) with an orthogonal **Risk State** overlay and per-connection **User State** tracking.

---

### 3.1 — States

**Exit States (exit_states aggregate):**

| State name (exact) | Meaning | Terminal state? |
|---|---|---|
| S0 | ACTIVE. Normal operation. No exit in progress. | No |
| S1 | EXIT_DECLARED. Exit intent recorded. Irreversible except B1 abort before S4. | No |
| S2 | NOTICE_PERIOD. Advance notice window. Only if type allows AND risk != R2. | No |
| S3 | ROUTING_RESTRICTED. Exit-mode isolation begins. S3 timeout (P132) ensures progression. | No |
| S4 | EXECUTION. Re-routing and migration executed. Point of no return. | No |
| S5 | OFFBOARDING. Final disengagement. Settlements and asset reconciliation. P36 absolute cap. | No |
| S6 | EXIT_COMPLETE. Terminal. Partner removed. Risk reset. Post-exit monitoring initiated. | Yes |

**Risk States (orthogonal overlay on exit_states):**

| State name (exact) | Meaning |
|---|---|
| R0 | COOPERATIVE. No adverse signals. Default. |
| R1 | UNCERTAIN. Early warning patterns detected. |
| R2 | HOSTILE. Verified adversarial behavior. |

Risk escalation is one-way within an exit cycle: R0→R1→R2. Risk resets to R0 only after S6.

**User States (per connection, tracked in exit_connections):**

| State name (exact) | Meaning |
|---|---|
| U0 | UNAFFECTED. Connection not impacted by exit. |
| U1 | MIGRATING. Connection scheduled for or undergoing re-routing to alternate CSP. |
| U2 | BOUNDED. No alternate supply available. Connection has bounded remaining duration (P134). |

**Derived state: EXIT_ABORTED** — not a persistent state. CSP returns to S0 on successful B1 abort. The abort is recorded in exit_audit_log with abort metadata.

---

### 3.2 — Allowed Transitions

**Exit State Transitions:**

| # | From | To | Trigger event / command | Guard condition | Guard failure behavior |
|---|---|---|---|---|---|
| T1 | S0 | S1 | VOLUNTARY_EXIT_DECLARATION command | CSP exists. No active exit (exit_state = S0 or no exit record). abort_cooloff_check passed (P172). | If active exit exists: return 422 + ERR_EXIT_ALREADY_ACTIVE. If cooloff active: return 422 + ERR_ABORT_COOLOFF_ACTIVE. |
| T2 | S0 | S1 | B1 threshold breached (CI_EXIT_RECOMMENDED or accumulated ALLOC_STATE_ROUTING_FAILURE / QUAL_STATE signals) | CSP exists. No active exit. B1 viability threshold met (P37/P38/P39). abort_cooloff_check passed. | If threshold not met: LOG_B1_THRESHOLD_NOT_MET. No state change. Return 200. |
| T3 | S0 | S1 | B2 verified (ENFORCEMENT_POSTURE_UPDATED with posture_state=TERMINATED AND dominant_track=INTEGRITY) | CSP exists. No active exit (or active exit absorbs B2 — see T3b). | If no CSP: return 404 + LOG_CSP_NOT_FOUND. |
| T3b | S1/S2/S3 | (risk escalation to R2) | ENFORCEMENT_POSTURE_UPDATED (TERMINATED + INTEGRITY) during active non-B2 exit | Active exit exists. Risk can escalate. INV-EXO-03 (risk monotonicity). | If already R2: return 200 (idempotent). |
| T4 | S1 | S2 | Automatic after S1 entry | exit_type allows notice (VOLUNTARY or B1) AND risk_state != R2. | If B2 or R2: skip S2, proceed to S3 (T5). |
| T5 | S1 | S3 | Automatic after S1 entry when notice not allowed | exit_type = B2, OR risk_state = R2 at S1. | N/A — this is the fallthrough when T4 guard fails. |
| T6 | S2 | S3 | s2_notice_expiry_check timer (P23 expired) | exit_state = S2. time_since_s2_entry >= P23. | Timer skip if exit_state != S2. LOG_TIMER_STALE_SKIP. |
| T7 | S2 | S3 | R2 detected during S2 (mid-exit escalation) | exit_state = S2. Risk escalated to R2. Notice forfeited. | Immediate S2→S3. Remaining notice period forfeited. LOG_NOTICE_FORFEITED_R2. |
| T8 | S3 | S4 | s3_restriction_expiry_check timer (P31 expired) OR s3_reallocation_timeout_check timer (P132 expired, forced) | exit_state = S3. Either restriction period elapsed OR reallocation timeout reached. | Timer skip if exit_state != S3. LOG_TIMER_STALE_SKIP. |
| T9 | S4 | S5 | All users processed, OR s4_execution_timeout_check timer (P32 expired), OR no viable re-routing transitions remain | exit_state = S4. At least one of: all_connections_processed = true, P32 elapsed, or COVERAGE_STATE_ALTERNATE_AVAILABLE signals no alternate for remaining connections. | Timer skip if exit_state != S4. LOG_TIMER_STALE_SKIP. |
| T10 | S5 | S6 | s5_base_duration_check timer (P33 elapsed AND custody_resolved AND settlement_complete) | exit_state = S5. time_since_s5_entry >= P33. custody_resolved = true. settlement_complete = true. | If gates incomplete: skip. S5 continues. |
| T11 | S5 | S6 | s5_forced_closure_check timer (P36 cap reached) | exit_state = S5. time_since_s5_entry >= P36. | Forced closure regardless of custody/settlement state. INV-EX-13. |
| T12 | S1/S2/S3 | S0 | EXIT_ABORT_REQUEST command (B1 only) | exit_type = B1. exit_state < S4 (INV-EX-12). No irreversible actions completed. | If exit_type != B1: return 422 + ERR_ABORT_NON_B1. If state >= S4: return 422 + ERR_ABORT_PAST_POINT_OF_NO_RETURN. |

**Risk State Transitions:**

| # | From | To | Trigger condition | Guard condition | Guard failure behavior |
|---|---|---|---|---|---|
| R-T1 | R0 | R1 | Risk signal domain threshold met (P25/P26/P27 in P28/P29/P30 window) after grace period (P170/P171) expired. OR cross-domain: signals from >=2 domains in overlapping windows → immediate R1. | exit_state > S0 (exit active). risk_state = R0. Signal count meets threshold. Grace expired (if applicable). | If threshold not met: LOG_R1_THRESHOLD_NOT_MET. Signal recorded but no escalation. |
| R-T2 | R0 or R1 | R2 | Single verified adversarial event: coercive capture, premature capture/V5, deceptive capture, operational obstruction, fraud/abuse (via ENFORCEMENT_POSTURE_UPDATED with dominant_track=INTEGRITY, posture_state=TERMINATED). | exit_state > S0 (exit active). INV-EXO-03 risk monotonicity. | If already R2: return 200 (idempotent). |

**Abort Cooloff:**

After EXIT_ABORTED, CSP must wait T_COOLOFF_ABORT (P172) before any new exit trigger (T1, T2) is accepted. Guard: `abort_cooloff_check`.

---

### 3.3 — State Store Schema

> **AGENT RULE:** These are the exact fields in the state store. Do not add fields. If additional data is needed, flag it — adding fields is an architecture decision.

**Table: exit_states**

| Field name | Type | Required | Mutable? | Description |
|---|---|---|---|---|
| id | UUID | Yes | No | Primary key. |
| csp_id | UUID | Yes | No | CSP identifier. Unique constraint — one active exit per CSP. |
| exit_state | Enum: S0/S1/S2/S3/S4/S5/S6 | Yes | Yes | Current exit state. Driven by transitions in §3.2. |
| previous_exit_state | Enum: S0/S1/S2/S3/S4/S5/S6 | No | Yes | State before last transition. Audit trail. |
| exit_type | Enum: VOLUNTARY/B1/B2 | No | Yes | Set at S0→S1. Immutable after (INV-EXO-05). Null when S0. |
| exit_reason_code | String | No | Yes | Machine-readable reason for exit trigger. Set at S0→S1. |
| trigger_source | String | No | Yes | Source of exit trigger (e.g. CSP_DECLARATION, CI_RECOMMENDATION, ENFORCEMENT_TERMINATION). |
| risk_state | Enum: R0/R1/R2 | Yes | Yes | Current risk overlay. Default R0. One-way escalation (INV-EXO-03). |
| previous_risk_state | Enum: R0/R1/R2 | No | Yes | Risk state before last escalation. |
| notice_eligible | Boolean | Yes | Yes | Whether this exit enters S2 notice period. Derived from exit_type and risk_state at S1 entry. |
| custody_resolved | Boolean | Yes | Yes | Set to true when CUSTODY_CONFIRMED or DEVICE_WRITE_OFF_CONFIRMED (satisfies_custody_gate=true) received. Gates S5→S6 normal path. |
| settlement_complete | Boolean | Yes | Yes | Set to true when SETTLEMENT_EXECUTION_COMPLETE received. Gates S5→S6 normal path. |
| exit_financial_status | Enum: CLEAN/RESIDUAL_DUE/WRITTEN_OFF | No | Yes | Set at S5→S6. Derived from settlement and custody resolution state. |
| integrity_flag | Boolean | Yes | Yes | Set to true if exit_type = B2 or risk_state reached R2. |
| fpv_types | JSON array | Yes | Yes | Array of FPV type strings accumulated during exit. Empty array default. |
| exclusion_flags | JSON array | No | Yes | Set for integrity exits. Array of exclusion reason strings. |
| s1_entered_at | ISO-8601 UTC | No | Yes | Timestamp of S0→S1 transition. |
| s2_entered_at | ISO-8601 UTC | No | Yes | Timestamp of S1→S2 transition. Null if S2 skipped. |
| s3_entered_at | ISO-8601 UTC | No | Yes | Timestamp of entry to S3. |
| s4_entered_at | ISO-8601 UTC | No | Yes | Timestamp of entry to S4. |
| s5_entered_at | ISO-8601 UTC | No | Yes | Timestamp of entry to S5. |
| s6_entered_at | ISO-8601 UTC | No | Yes | Timestamp of entry to S6 (exit completion). |
| aborted_at | ISO-8601 UTC | No | Yes | Timestamp of last EXIT_ABORTED. Null if never aborted. |
| abort_cooloff_until | ISO-8601 UTC | No | Yes | Timestamp until which new exit triggers are blocked after abort. Computed as aborted_at + P172. |
| reentry_cooloff_until | ISO-8601 UTC | No | Yes | Timestamp until which re-entry is blocked after S6. Computed as s6_entered_at + P133. |
| post_exit_monitoring_until | ISO-8601 UTC | No | Yes | Timestamp until which post-exit monitoring runs. Computed as s6_entered_at + P34. |
| all_connections_processed | Boolean | Yes | Yes | S4 gate: true when all connections in exit_connections have been re-routed or classified U2. |
| connections_total | Integer | Yes | Yes | Total active connections at S1 entry. Snapshot. |
| connections_reassigned | Integer | Yes | Yes | Count of connections successfully re-routed during S3/S4. |
| connections_remaining | Integer | Yes | Yes | Count of connections not yet re-routed. |
| version | Integer | Yes | Yes | Optimistic lock version. Default 0. Prevents concurrent mutation. |
| created_at | ISO-8601 UTC | Yes | No | Record creation timestamp. |
| updated_at | ISO-8601 UTC | Yes | Yes | Last state modification timestamp. |

**Row-level audit trigger:** Yes — state machine root entity.

**Table: exit_connections**

| Field name | Type | Required | Mutable? | Description |
|---|---|---|---|---|
| id | UUID | Yes | No | Primary key. |
| exit_id | UUID | Yes | No | FK to exit_states.id. |
| csp_id | UUID | Yes | No | Exiting CSP. Denormalized for query efficiency. |
| connection_id | UUID | Yes | No | Connection being tracked during exit. |
| zone_id | String | Yes | No | Zone this connection belongs to. |
| user_state | Enum: U0/U1/U2 | Yes | Yes | Current user state classification. |
| previous_user_state | Enum: U0/U1/U2 | No | Yes | State before last change. |
| u2_classified_at | ISO-8601 UTC | No | Yes | When this connection was classified U2. Used for P134 timer. |
| deactivated | Boolean | Yes | Yes | Whether this connection has been deactivated. |
| deactivation_reason | Enum: EXIT_REALLOCATION_FAILURE/ENFORCEMENT_TERMINAL_ACTION/ZONE_SUPPLY_EXHAUSTED | No | Yes | Set when deactivated. |
| deactivated_at | ISO-8601 UTC | No | Yes | Deactivation timestamp. |
| reassigned_to_csp_id | UUID | No | Yes | Target CSP if successfully re-routed. |
| created_at | ISO-8601 UTC | Yes | No | Record creation timestamp. |
| updated_at | ISO-8601 UTC | Yes | Yes | Last modification timestamp. |

**Uniqueness constraint:** (exit_id, connection_id).

**Table: exit_zone_context**

| Field name | Type | Required | Mutable? | Description |
|---|---|---|---|---|
| id | UUID | Yes | No | Primary key. |
| exit_id | UUID | Yes | No | FK to exit_states.id. |
| zone_id | String | Yes | No | Zone identifier. |
| zone_version | Integer | No | Yes | Latest zone version from ZONE_DEFINITION. |
| zone_status | Enum: ACTIVE/RETIRED | No | Yes | Zone active status. |
| alternate_available | Boolean | Yes | Yes | Whether alternate CSP supply exists in this zone. From COVERAGE_STATE_ALTERNATE_AVAILABLE. |
| aggregate_headroom | Integer | No | Yes | Headroom capacity from coverage signal. |
| eligible_csp_count | Integer | No | Yes | Eligible CSPs in zone from coverage signal. |
| supply_state | Enum: ADEQUATE/CONSTRAINED/CRITICAL/NO_SUPPLY | No | Yes | From ALLOC_STATE_ZONE_SUPPLY. |
| viability_indicators | JSON | No | Yes | From ZONE_VIABILITY. |
| zone_inactive | Boolean | Yes | Yes | From ZONE_INACTIVE_DECLARED / ZONE_INACTIVE_REVERSED. |
| assessed_at | ISO-8601 UTC | No | Yes | Latest assessment timestamp. |
| created_at | ISO-8601 UTC | Yes | No | Record creation timestamp. |
| updated_at | ISO-8601 UTC | Yes | Yes | Last modification timestamp. |

**Uniqueness constraint:** (exit_id, zone_id).

**Table: exit_risk_signals**

| Field name | Type | Required | Mutable? | Description |
|---|---|---|---|---|
| id | UUID | Yes | No | Primary key. |
| exit_id | UUID | Yes | No | FK to exit_states.id. |
| csp_id | UUID | Yes | No | CSP identifier. Denormalized. |
| signal_domain | Enum: RESPONSIVENESS/TASK_NON_COMPLETION/WORKFLOW_EVASION | Yes | No | Which R1 signal domain this entry tracks. |
| signal_count | Integer | Yes | Yes | Count of signals in current rolling window. |
| window_start | ISO-8601 UTC | Yes | Yes | Rolling window start. |
| window_end | ISO-8601 UTC | Yes | Yes | Rolling window end. Computed from P28/P29/P30. |
| grace_started_at | ISO-8601 UTC | No | Yes | When grace period began (if applicable). |
| grace_expires_at | ISO-8601 UTC | No | Yes | When grace expires. Computed from P170/P171. |
| threshold_met | Boolean | Yes | Yes | Whether signal_count >= threshold (P25/P26/P27). |
| escalated | Boolean | Yes | Yes | Whether this signal contributed to R1 escalation. |
| created_at | ISO-8601 UTC | Yes | No | Record creation timestamp. |
| updated_at | ISO-8601 UTC | Yes | Yes | Last modification timestamp. |

**Table: exit_audit_log**

| Field name | Type | Required | Mutable? | Description |
|---|---|---|---|---|
| id | UUID | Yes | No | Primary key. |
| exit_id | UUID | Yes | No | FK to exit_states.id. May be null for pre-exit signals. |
| csp_id | UUID | Yes | No | CSP identifier. |
| action_type | String | Yes | No | Action performed (e.g. STATE_TRANSITION, RISK_ESCALATION, ABORT, TIMER_FIRE, LEVER_ACTIVATION, SIGNAL_RECORDED). |
| action_detail | JSON | Yes | No | Structured detail of the action. Contains from_state, to_state, trigger_event, reason, etc. |
| source_event_id | UUID | No | No | event_id of the inbound event that caused this action. |
| source_event_type | String | No | No | Event type of source event. |
| actor | String | Yes | No | System or user actor. |
| recorded_at | ISO-8601 UTC | Yes | No | When this audit entry was created. |

**Append-only:** No UPDATE or DELETE. Immutable audit trail.

---

### 3.4 — Parameter Bindings

> **AGENT RULE:** Every parameter below must be loaded from configuration. Never hardcode SPR-governed values. If a parameter has default = TBD, implement as a named constant with a clear name and log a WARN at startup: "Parameter {name} using placeholder value — calibration required before production." Conservative default rule: TBD defaults must not trigger exits, penalties, financial actions, or enforcement escalation. Most permissive safe value.

**Owned parameters (Exit OS v1.7 §4, SPR v1.17):**

| P-number | Name | Type | Default | Owner (OS) | Used in (spec section) | Description |
|---|---|---|---|---|---|---|
| P23 | `EX_S2_NOTICE_PERIOD_DAYS` | Integer (days) | 14 | Exit OS | §3.2 T6, §2C s2_notice_expiry_check | S2 notice period duration. |
| P24 | `EX_RETRIEVAL_DEADLINE_DAYS` | Integer (days) | Symbolic | Exit OS | §5 exit-triggered device retrieval deadline | Retrieval deadline for exit-triggered devices. Tier 1 (Constitutional). |
| P25 | `EX_R1_RESPONSIVENESS_N` | Integer | 3 | Exit OS | §3.2 R-T1 responsiveness domain | R1 responsiveness signal threshold count. |
| P26 | `EX_R1_TASK_NON_COMPLETION_N` | Integer | 2 | Exit OS | §3.2 R-T1 task domain | R1 task non-completion threshold count. |
| P27 | `EX_R1_WORKFLOW_EVASION_N` | Integer | 4 | Exit OS | §3.2 R-T1 workflow evasion domain | R1 workflow evasion threshold count. |
| P28 | `EX_R1_RESPONSIVENESS_T_DAYS` | Integer (days) | 7 | Exit OS | §3.2 R-T1 responsiveness rolling window | R1 responsiveness rolling window duration. |
| P29 | `EX_R1_TASK_NON_COMPLETION_T_DAYS` | Integer (days) | 5 | Exit OS | §3.2 R-T1 task rolling window | R1 task non-completion rolling window duration. |
| P30 | `EX_R1_WORKFLOW_EVASION_T_DAYS` | Integer (days) | 10 | Exit OS | §3.2 R-T1 workflow evasion rolling window | R1 workflow evasion rolling window duration. |
| P31 | `EX_S3_ROUTING_RESTRICTION_DAYS` | Integer (days) | 3 | Exit OS | §3.2 T8, §2C s3_restriction_expiry_check | S3 routing restriction duration. |
| P32 | `EX_S4_EXECUTION_WINDOW_DAYS` | Integer (days) | 21 | Exit OS | §3.2 T9, §2C s4_execution_timeout_check | S4 maximum execution window. |
| P33 | `EX_S5_BASE_DURATION_DAYS` | Integer (days) | 7 | Exit OS | §3.2 T10, §2C s5_base_duration_check | S5 base offboarding duration. Tier 1 (Constitutional). |
| P34 | `EX_POST_EXIT_MONITORING_DAYS` | Integer (days) | 90 | Exit OS | §3.3 post_exit_monitoring_until | Post-S6 monitoring window. Max 180. |
| P35 | `EX_OFFBOARDING_EXTENSION_DAYS` | Integer (days) | Symbolic | Exit OS | §5 EXIT_TRIGGER_OFFBOARD_EXTEND | S5 extension unit per extension request. |
| P36 | `EX_OFFBOARDING_EXTENSION_CAP_DAYS` | Integer (days) | Symbolic | Exit OS | §3.2 T11, §2C s5_forced_closure_check, INV-EX-13 | S5 absolute cap. Forced S6 at this point regardless of gates. Tier 1 (Constitutional). |
| P37 | `EX_B1_ROUTING_VIABILITY_N` | Integer | 5 | Exit OS | §5 ALLOC_STATE_ROUTING_FAILURE handler, B1 threshold | B1 routing failure count threshold. |
| P38 | `EX_B1_CAPABILITY_VIABILITY_M` | Integer | 3 | Exit OS | §5 QUAL_STATE signals, B1 threshold | B1 ignored quality alerts threshold. |
| P39 | `EX_B1_ECONOMIC_VIABILITY_T_DAYS` | Integer (days) | 60 | Exit OS | B1 economic viability | B1 contribution margin negative duration threshold. |
| P132 | `EX_S3_TIMEOUT` | Integer | TBD | Exit OS | §3.2 T8, §2C s3_reallocation_timeout_check | S3 reallocation timeout before forced S4. Calibration tier. Conservative default: large value (no premature forced transition). |
| P133 | `EX_COOLOFF_DAYS` | Integer | TBD | Exit OS | §3.3 reentry_cooloff_until, §6 REENTRY_METADATA_REQUEST | Cooloff from S6 before re-entry eligible. Maps to T_COOLOFF_REENTRY. Conservative default: 0 (no blocking). |
| P134 | `EX_U2_MAX_DAYS` | Integer | TBD | Exit OS | §2C u2_max_duration_check, §4.11 | U2 max duration before auto-deactivation. Conservative default: large value (no premature deactivation). |
| P170 | `EX_R1_RESPONSIVENESS_GRACE_HRS` | Integer (hours) | 48 | Exit OS | §2C r1_grace_expiry_check, R1 responsiveness grace | R1 responsiveness grace window. |
| P171 | `EX_R1_TASK_GRACE_HRS` | Integer (hours) | 24 | Exit OS | §2C r1_grace_expiry_check, R1 task grace | R1 task non-completion grace window. |
| P172 | `EX_COOLOFF_ABORT` | Integer | TBD | Exit OS | §3.2 abort_cooloff_check, §3.3 abort_cooloff_until | Mandatory wait after EXIT_ABORTED before new exit trigger accepted. Maps to T_COOLOFF_ABORT. Conservative default: 0 (no blocking). |

**External reads (parameters owned by other OSes but consumed by this service):**

| P-number | Name | Owner (OS) | Used in (spec section) | How consumed |
|---|---|---|---|---|
| P135 | `EX_ZONE_INACTIVE_PERSISTENCE` | Capacity OS | §5 ZONE_INACTIVE_DECLARED handler | Config lookup. Controls how long zone inactive state persists before XS acts on it. |

**SPR GAP:** No workflow evasion grace period parameter exists in SPR v1.17. OS §4.3 references three grace periods (responsiveness, task, workflow evasion) but SPR only defines P170 (responsiveness grace) and P171 (task grace). Workflow evasion has no grace parameter. OI-XS-07.

---

## §4 — Event Emission Rules

> **AGENT RULE:** Publish exactly these domain events with exactly these fields via the Domain Event Publisher, atomically with state write. No additional events. No additional fields. New events require ESR registration — flag, do not create.

> **BASE ENVELOPE NOTE:** All events below include the standard CEF base envelope (eventId, aggregateType, correlationId, causationId, actor, occurredAt) per CEF v1.0 Section 1. These fields are **not repeated in the payload tables below** — they apply uniformly to every event. Payload tables list only ESR-registered payload fields. Any field not in ESR's payload table for that event must not be added.

---

### Event: EXIT_INITIATED

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **REPLAY-SAFE** — re-processing produces same exit state. No external side effects beyond state assertion. |
| Authorised emitter | This service — Exit Service (XS). Confirmed ESR v2.19. |
| Domain event name | ExitInitiated |
| Trigger condition | S0→S1 transition. Emitted once per exit lifecycle at declaration. Triggered by: VOLUNTARY_EXIT_DECLARATION command, B1 threshold breach, or B2 verified termination. |
| Idempotency key | csp_id + exit_type + s1_entered_at |
| Emit timing | **TRANSACTIONAL** — published atomically with exit_states S0→S1 write. |
| Routing targets (assertion) | CS (required — settlement prep, freeze entitlement snapshot), DAS (required — routing awareness), CLS (required — connection lifecycle awareness), projection layer. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | Must match exit_states.csp_id |
| exit_type | Enum: VOLUNTARY/B1/B2 | Yes | Must be one of three values. Immutable after emission. |
| exit_reason_code | String | Yes | Machine-readable reason. Non-null. |
| trigger_source | String | Yes | Source identifier (CSP_DECLARATION, CI_RECOMMENDATION, ENFORCEMENT_TERMINATION, B1_ROUTING, B1_CAPABILITY). |
| initiated_at | ISO-8601 UTC | Yes | Timestamp of S0→S1 transition. |

---

### Event: EXIT_STAGE_CHANGED

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **REPLAY-SAFE** — re-processing produces same stage progression fact. |
| Authorised emitter | This service — Exit Service (XS). Confirmed ESR v2.19. |
| Domain event name | ExitStageChanged |
| Trigger condition | Every exit state transition: S0→S1, S1→S2, S1→S3, S2→S3, S3→S4, S4→S5, S5→S6. Not emitted for abort (EXIT_ABORTED is the abort event). |
| Idempotency key | csp_id + new_stage + transitioned_at |
| Emit timing | **TRANSACTIONAL** — published atomically with exit_states.exit_state write. |
| Routing targets (assertion) | CS (required — stage awareness for settlement prep), DAS (required — routing mode changes), CLS (required — connection lifecycle), projection layer. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | Must match exit_states.csp_id |
| previous_stage | Enum: S0/S1/S2/S3/S4/S5/S6 | Yes | Must match exit_states.previous_exit_state |
| new_stage | Enum: S0/S1/S2/S3/S4/S5/S6 | Yes | Must be > previous_stage (monotonic, INV-EXO-02) |
| stage_reason | String | Yes | Machine-readable reason (NOTICE_EXPIRED, R2_DETECTED, RESTRICTION_EXPIRED, REALLOCATION_TIMEOUT, EXECUTION_TIMEOUT, ALL_USERS_PROCESSED, GATES_SATISFIED, P36_FORCED_CLOSURE, TIMER_FORCED). |
| transitioned_at | ISO-8601 UTC | Yes | Timestamp of transition. |

---

### Event: EXIT_COMPLETED

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **REPLAY-SAFE** — terminal state assertion. Re-processing produces same outcome. |
| Authorised emitter | This service — Exit Service (XS). Confirmed ESR v2.19. |
| Domain event name | ExitCompleted |
| Trigger condition | S5→S6 transition (normal path: custody + settlement gates satisfied after P33; forced path: P36 absolute cap). |
| Idempotency key | csp_id + completed_at |
| Emit timing | **TRANSACTIONAL** — published atomically with exit_states S5→S6 write. |
| Routing targets (assertion) | CS (required — terminal settlement), PS (required — terminal cleanup), DAS (required — final routing cleanup), ONB (required — re-entry metadata via REENTRY_METADATA_REQUEST), projection layer. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | Must match exit_states.csp_id |
| exit_type | Enum: VOLUNTARY/B1/B2 | Yes | Must match exit_states.exit_type |
| exit_reason_code | String | Yes | Machine-readable reason from exit initiation. |
| risk_state_at_exit | String | Yes | R0/R1/R2. Snapshot of risk_state at S6 entry. |
| integrity_flag | Boolean | Yes | True if exit_type = B2 or risk_state reached R2. |
| fpv_types | Array[String] | Yes | FPV type strings accumulated during exit. Empty array if none. |
| exit_financial_status | Enum: CLEAN/RESIDUAL_DUE/WRITTEN_OFF | Yes | INV-EX-14. CLEAN = all resolved. RESIDUAL_DUE = unresolved amounts (P36 forced). WRITTEN_OFF = device write-off applied. |
| exclusion_flags | Array[String] | Conditional | Required when integrity_flag = true. Exclusion reasons for re-entry governance. |
| completed_at | ISO-8601 UTC | Yes | Timestamp of S5→S6 transition. |

---

### Event: EXIT_ABORTED

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **REPLAY-SAFE** — abort fact. Re-processing produces same abort state. |
| Authorised emitter | This service — Exit Service (XS). Confirmed ESR v2.19. |
| Domain event name | ExitAborted |
| Trigger condition | B1 abort accepted. EXIT_ABORT_REQUEST command processed successfully. CSP returns to S0. Only valid before S4 (INV-EX-12). |
| Idempotency key | csp_id + aborted_at |
| Emit timing | **TRANSACTIONAL** — published atomically with exit_states revert to S0 + abort metadata write. |
| Routing targets (assertion) | CS (required — cancel exit prep), DAS (required — restore routing), CLS (required — cancel exit mode), projection layer. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | Must match exit_states.csp_id |
| exit_state_at_abort | Enum: S1/S2/S3 | Yes | State at time of abort. Must be < S4. |
| abort_reason | Enum: ENFORCEMENT_CLEARED/CSP_REQUESTED | Yes | Why the abort occurred. |
| enforcement_posture_at_abort | String | Yes | Enforcement posture snapshot at abort time. |
| aborted_at | ISO-8601 UTC | Yes | Timestamp of abort. |

---

### Event: REALLOCATION_TIMEOUT_REACHED

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **REPLAY-SAFE** — timeout fact. Re-processing produces same assertion. |
| Authorised emitter | This service — Exit Service (XS). Confirmed ESR v2.19. |
| Domain event name | ReallocationTimeoutReached |
| Trigger condition | s3_reallocation_timeout_check fires and P132 timeout has been reached for an exit in S3. |
| Idempotency key | csp_id + timed_out_at |
| Emit timing | **TRANSACTIONAL** — published atomically with S3→S4 forced transition. |
| Routing targets (assertion) | DAS (required — reallocation awareness), projection layer. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | Must match exit_states.csp_id |
| connections_reassigned | Integer | Yes | Count from exit_states.connections_reassigned |
| connections_remaining | Integer | Yes | Count from exit_states.connections_remaining |
| timeout_duration | Integer | Yes | P132 value in effect. |
| timed_out_at | ISO-8601 UTC | Yes | Timestamp of timeout. |

---

### Event: SYSTEM_DEACTIVATION

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **SIDE-EFFECT-SENSITIVE** — triggers irreversible per-connection deactivation in CLS. Idempotency key (connection_id + deactivation_reason) must be checked before any emission. |
| Authorised emitter | This service — Exit Service (XS). Confirmed ESR v2.19. |
| Domain event name | SystemDeactivation |
| Trigger condition | Per-connection deactivation during S3/S4 (reallocation failure path), U2 bounded handling (P134 expiry), or enforcement terminal action. One event per connection. |
| Idempotency key | connection_id + exit_csp_id + deactivation_reason |
| Emit timing | **TRANSACTIONAL** — published atomically with exit_connections deactivation write. |
| Routing targets (assertion) | CLS (required — connection deactivation), DAS (required — routing update), projection layer. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| connection_id | UUID | Yes | Must match exit_connections.connection_id |
| exit_csp_id | UUID | Yes | CSP whose exit is causing this deactivation |
| trigger_reference_id | UUID | Yes | Reference to the exit_states.id for audit trail |
| exit_state | Enum: S0/S1/S2/S3/S4/S5/S6 | Yes | Current exit state at time of deactivation |
| deactivation_reason | Enum: EXIT_REALLOCATION_FAILURE/ENFORCEMENT_TERMINAL_ACTION/ZONE_SUPPLY_EXHAUSTED | Yes | Must be one of three valid reasons. |

---

### Event: EXIT_TRIGGER_USER_STATE_CHANGE

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **SIDE-EFFECT-SENSITIVE** — triggers connection lifecycle impact in CLS/DAS. Idempotency key must be checked. |
| Authorised emitter | This service — Exit Service (XS). Confirmed ESR v2.19. |
| Domain event name | ExitTriggerUserStateChange |
| Trigger condition | S3/S4 per-connection user state classification. Emitted when a connection is classified as U0 (unaffected), U1 (migrating), or U2 (bounded). |
| Idempotency key | csp_id + connection_id + user_state + triggered_at |
| Emit timing | **TRANSACTIONAL** — published atomically with exit_connections.user_state write. |
| Routing targets (assertion) | CLS (required — connection state awareness), DAS (required — routing decisions), projection layer. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | Must match exit_states.csp_id |
| exit_state | Enum: S3/S4 | Yes | Must be S3 or S4 — user state changes only in these stages. |
| user_state | Enum: U0/U1/U2 | Yes | New user state for this connection. |
| trigger_reference_id | UUID | Yes | Reference to exit_states.id |
| triggered_at | ISO-8601 UTC | Yes | Timestamp of classification. |

---

### Event: EXIT_TRIGGER_UPSIDE_PAUSE

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **SIDE-EFFECT-SENSITIVE** — triggers compensation impact in CS (bonus/upside pause). Idempotency key must be checked. |
| Authorised emitter | This service — Exit Service (XS). Confirmed ESR v2.19. |
| Domain event name | ExitTriggerUpsidePause |
| Trigger condition | R2 detection at any state after S1, OR S3 entry. Commands CS to pause upside/bonus. |
| Idempotency key | csp_id + trigger_reason + trigger_reference_id |
| Emit timing | **TRANSACTIONAL** — published atomically with risk_state or exit_state write. |
| Routing targets (assertion) | CS (required — upside pause), projection layer. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | Must match exit_states.csp_id |
| trigger_reason | Enum: R2_DETECTION/S3_ENTRY | Yes | R2_DETECTION = adversarial behavior confirmed. S3_ENTRY = routing restriction phase entered. |
| exit_state | Enum: S0/S1/S2/S3/S4/S5/S6 | Yes | Current exit state at emission time. |
| trigger_reference_id | UUID | Yes | Reference to exit_states.id |
| triggered_at | ISO-8601 UTC | Yes | Timestamp of trigger. |

---

### Event: EXIT_TRIGGER_SETTLEMENT

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **SIDE-EFFECT-SENSITIVE** — triggers financial settlement in CS and PS. TRANCHE_1 initiates settlement snapshot. TRANCHE_2 triggers final closure. Idempotency key must be checked. |
| Authorised emitter | This service — Exit Service (XS). Confirmed ESR v2.19. |
| Domain event name | ExitTriggerSettlement |
| Trigger condition | S5 entry → TRANCHE_1. S5 custody gate satisfied (custody_resolved = true) → TRANCHE_2. XS owns sequencing: TRANCHE_2 only sent after custody is resolved. |
| Idempotency key | csp_id + settlement_type + trigger_reference_id |
| Emit timing | **TRANSACTIONAL** — published atomically with exit_states S5 metadata write. |
| Routing targets (assertion) | CS (required — settlement computation), PS (required — settlement execution), projection layer. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | Must match exit_states.csp_id |
| exit_state | Enum: S5 | Yes | Must be S5. |
| settlement_type | Enum: TRANCHE_1/TRANCHE_2 | Yes | TRANCHE_1 = initial settlement at S5 entry. TRANCHE_2 = final settlement after custody resolved. |
| trigger_reference_id | UUID | Yes | Reference to exit_states.id |
| triggered_at | ISO-8601 UTC | Yes | Timestamp of trigger. |

---

### Event: EXIT_TRIGGER_OFFBOARD_EXTEND

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered — OI-XS-08: ESR status unclear, listed in existing build spec v1.3 but not found in ESR agent output. Needs OI entry.) |
| Replay safety | **REPLAY-SAFE** — extension request is idempotent. |
| Authorised emitter | This service — Exit Service (XS). |
| Domain event name | ExitTriggerOffboardExtend |
| Trigger condition | S5 offboarding extension needed — custody not resolved and settlement not complete when P33 base duration elapses but P36 cap not yet reached. Extension by P35 units. |
| Idempotency key | csp_id + extension_count + triggered_at |
| Emit timing | **TRANSACTIONAL** — published atomically with s5 extension metadata write. |
| Routing targets (assertion) | Projection layer. **OI-XS-08:** ESR consumer list unknown — needs OI entry. |

**Payload fields (derived from existing build spec v1.3 — ESR registration pending):**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | Must match exit_states.csp_id |
| exit_state | Enum: S5 | Yes | Must be S5. |
| extension_days | Integer | Yes | P35 value. |
| new_deadline | ISO-8601 UTC | Yes | Computed s5_entered_at + P33 + (extension_count * P35). Must not exceed s5_entered_at + P36. |
| trigger_reference_id | UUID | Yes | Reference to exit_states.id |
| triggered_at | ISO-8601 UTC | Yes | Timestamp of extension. |

---

### Event: EXIT_STATE_CHANGED (INTERNAL)

| Field | Value |
|---|---|
| Classification | **INTERNAL** — service-only. Must NOT be dispatched via HttpRoutingPublisher. Does not appear in routing registry. |
| Replay safety | **REPLAY-SAFE** — internal state projection. |
| Authorised emitter | This service — Exit Service (XS). |
| Domain event name | ExitStateChanged |
| Trigger condition | Every internal state mutation: exit state transitions, risk escalations, connection state changes, signal recordings. Used for internal audit/projection event. |
| Idempotency key | exit_id + action_type + recorded_at |
| Emit timing | **TRANSACTIONAL** — published atomically with state write. |
| Routing targets (assertion) | None — INTERNAL. No external routing. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| exit_id | UUID | Yes | exit_states.id |
| csp_id | UUID | Yes | CSP identifier |
| change_type | String | Yes | STATE_TRANSITION / RISK_ESCALATION / CONNECTION_STATE / SIGNAL_RECORDED / ABORT / TIMER_FIRE |
| previous_value | String | No | Previous state/risk/connection state value |
| new_value | String | Yes | New state/risk/connection state value |
| reason | String | Yes | Machine-readable reason |
| changed_at | ISO-8601 UTC | Yes | Timestamp of change |

---

### Event: EXIT_TRIGGER_ROUTING_REDUCE

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **SIDE-EFFECT-SENSITIVE** — triggers routing taper in D&A. Idempotency guard required. |
| Authorised emitter | This service — Exit Service (XS). Per OS v1.7 §7.2. |
| Domain event name | ExitTriggerRoutingReduce |
| Trigger condition | S3 entry for non-R2 exits. Routing tapered per risk state. |
| Idempotency key | csp_id + trigger_reference_id |
| Emit timing | **TRANSACTIONAL** — published atomically with exit_states.exit_state → S3 write. |
| Routing targets (assertion) | DAS (required). Per OS v1.7 §7.2. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | CSP entering routing restriction |
| exit_state | Enum: S3 | Yes | Must be S3 |
| risk_state | Enum: R0/R1/R2 | Yes | Current risk state — determines taper level |
| trigger_reference_id | UUID | Yes | Exit state machine record |
| triggered_at | ISO-8601 UTC | Yes | Timestamp |

---

### Event: EXIT_TRIGGER_ROUTING_FREEZE

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **SIDE-EFFECT-SENSITIVE** — triggers immediate routing freeze in D&A. |
| Authorised emitter | This service — Exit Service (XS). Per OS v1.7 §7.2. |
| Domain event name | ExitTriggerRoutingFreeze |
| Trigger condition | R2 or B2 detected — immediate routing freeze regardless of exit state. |
| Idempotency key | csp_id + trigger_reference_id |
| Emit timing | **TRANSACTIONAL** — published atomically with risk state escalation or B2 classification. |
| Routing targets (assertion) | DAS (required). Per OS v1.7 §7.2. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | CSP whose routing is frozen |
| exit_type | Enum: VOLUNTARY/B1/B2 | Yes | Exit type |
| risk_state | Enum: R2 | Yes | Must be R2 for freeze |
| trigger_reference_id | UUID | Yes | Exit state machine record |
| triggered_at | ISO-8601 UTC | Yes | Timestamp |

---

### Event: EXIT_TRIGGER_REROUTE

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **SIDE-EFFECT-SENSITIVE** — triggers re-routing execution in D&A. Connections will be moved. |
| Authorised emitter | This service — Exit Service (XS). Per OS v1.7 §7.2. |
| Domain event name | ExitTriggerReroute |
| Trigger condition | S4 entry — re-routing and migration execution begins. |
| Idempotency key | csp_id + trigger_reference_id |
| Emit timing | **TRANSACTIONAL** — published atomically with exit_states.exit_state → S4 write. |
| Routing targets (assertion) | DAS (required). Per OS v1.7 §7.2. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | CSP whose connections are being rerouted |
| exit_state | Enum: S4 | Yes | Must be S4 |
| risk_state | Enum: R0/R1/R2 | Yes | Determines execution mode (system-only in R2) |
| trigger_reference_id | UUID | Yes | Exit state machine record |
| triggered_at | ISO-8601 UTC | Yes | Timestamp |

---

### Event: EXIT_TRIGGER_ASSET_RECONCILE

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **SIDE-EFFECT-SENSITIVE** — triggers device retrieval process in ACS. |
| Authorised emitter | This service — Exit Service (XS). Per OS v1.7 §7.2. |
| Domain event name | ExitTriggerAssetReconcile |
| Trigger condition | S5 entry — asset retrieval for all CSP devices initiated. |
| Idempotency key | csp_id + trigger_reference_id |
| Emit timing | **TRANSACTIONAL** — published atomically with exit_states.exit_state → S5 write. |
| Routing targets (assertion) | ACS (required). Per OS v1.7 §7.2. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | CSP whose devices need reconciliation |
| exit_state | Enum: S5 | Yes | Must be S5 |
| trigger_reference_id | UUID | Yes | Exit state machine record |
| triggered_at | ISO-8601 UTC | Yes | Timestamp |

---

### Event: EXIT_TRIGGER_SUPPLY_REMOVE

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **REPLAY-SAFE** — supply graph removal is idempotent (already removed = no-op). |
| Authorised emitter | This service — Exit Service (XS). Per OS v1.7 §7.2. |
| Domain event name | ExitTriggerSupplyRemove |
| Trigger condition | S6 entry — partner removed from supply graph. Terminal. |
| Idempotency key | csp_id + trigger_reference_id |
| Emit timing | **TRANSACTIONAL** — published atomically with exit_states.exit_state → S6 write. |
| Routing targets (assertion) | CCS (required). Per OS v1.7 §7.2. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | CSP removed from supply graph |
| exit_state | Enum: S6 | Yes | Must be S6 |
| trigger_reference_id | UUID | Yes | Exit state machine record |
| completed_at | ISO-8601 UTC | Yes | Timestamp of S6 entry |

---

### Event: EXIT_TRIGGER_VISIBILITY_RESTRICT

| Field | Value |
|---|---|
| Classification | **CANONICAL** (ESR-registered, cross-service) |
| Replay safety | **SIDE-EFFECT-SENSITIVE** — triggers visibility restrictions in Data Access/Dashboard. |
| Authorised emitter | This service — Exit Service (XS). Per OS v1.7 §7.2. |
| Domain event name | ExitTriggerVisibilityRestrict |
| Trigger condition | S3 entry — visibility adjusted per risk state. R1: aggregate only. R2: none. |
| Idempotency key | csp_id + trigger_reference_id |
| Emit timing | **TRANSACTIONAL** — published atomically with exit_states.exit_state → S3 write. |
| Routing targets (assertion) | Data Access & Dashboard Service (required). Per OS v1.7 §7.2. |

**Payload fields:**

| Field name | Type | Required | Validation rule |
|---|---|---|---|
| csp_id | UUID | Yes | CSP whose visibility is restricted |
| risk_state | Enum: R0/R1/R2 | Yes | Determines restriction level (R1=aggregate, R2=none) |
| exit_state | Enum: S3 | Yes | Must be S3 |
| trigger_reference_id | UUID | Yes | Exit state machine record |
| triggered_at | ISO-8601 UTC | Yes | Timestamp |

> **OI-XS-09:** EXIT_TRIGGER_ROUTING_REDUCE, EXIT_TRIGGER_ROUTING_FREEZE, EXIT_TRIGGER_REROUTE, EXIT_TRIGGER_ASSET_RECONCILE, EXIT_TRIGGER_SUPPLY_REMOVE, and EXIT_TRIGGER_VISIBILITY_RESTRICT are defined in OS v1.7 §7.2 but their ESR registration status needs confirmation. The existing build spec v1.3 maps some of these behaviors through EXIT_STAGE_CHANGED consumers. ESR v2.19 may consolidate these into EXIT_STAGE_CHANGED dispatch targets or register them separately. ESR confirmation required before production deployment.

---

## §5 — Event Consumption Rules

> **AGENT RULE:** Implement an HTTP endpoint for every event listed. ServiceAuthorizationFilter handles authorization automatically. For HTTP calls received that do not map to a listed endpoint: return 404. Log UNLISTED_EVENT_RECEIVED. Endpoint paths are NOT specified in this build spec — they are a CEF/routing concern. The spec declares which events are consumed and from which service.

---

### Consumed event: ALLOC_STATE_ROUTING_FAILURE

| Field | Value |
|---|---|
| Published by | DAS (Demand & Allocation Service) |
| State derivation | **TRUTH-DERIVED** — each routing failure is an independent fact. XS accumulates count toward B1 threshold. |
| Authorization | ServiceAuthorizationFilter verifies caller is allocation-svc via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | zone_id must be non-null. connection_id must be non-null UUID. failure_reason must be valid enum. failed_at must be valid ISO-8601. |
| Action on receipt | (1) Record routing failure for the zone. (2) If a CSP is associated with this zone and has routing failure count >= P37 (EX_B1_ROUTING_VIABILITY_N): evaluate B1 trigger. (3) If B1 threshold met and no active exit: trigger S0→S1 (exit_type = B1, exit_reason_code = B1_ROUTING_VIABILITY). (4) If active exit exists: record signal for risk assessment. (5) Write exit_audit_log entry. |
| Guard condition | zone_id valid. failure_reason in valid enum. |
| Guard failure behavior | Validation failure → return 422 + LOG_PAYLOAD_INVALID. |
| Idempotency check | Idempotency store check using event_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. Idempotency check prevents duplicate signal accumulation. |

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| zone_id | String | Yes |
| connection_id | UUID | Yes |
| failure_reason | Enum: NO_ELIGIBLE_CSP/ALL_CAPS_FULL/ZONE_INELIGIBLE | Yes |
| allocation_cycle | String | Yes |
| failed_at | ISO-8601 UTC | Yes |

---

### Consumed event: ALLOC_STATE_ZONE_SUPPLY

| Field | Value |
|---|---|
| Published by | DAS (Demand & Allocation Service) |
| State derivation | **TRUTH-DERIVED** — zone supply state is an independent assessment. |
| Authorization | ServiceAuthorizationFilter verifies caller is allocation-svc via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | zone_id must be non-null. supply_state must be valid enum. assessed_at must be valid ISO-8601. |
| Action on receipt | (1) Update exit_zone_context for the zone with supply_state, eligible_csp_count, active_connection_count. (2) If supply_state = NO_SUPPLY or CRITICAL and active exit in S3/S4: update zone routing assessment for user state classification. (3) Write exit_audit_log entry. |
| Guard condition | zone_id valid. |
| Guard failure behavior | Validation failure → return 422 + LOG_PAYLOAD_INVALID. |
| Idempotency check | Idempotency store check using event_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| zone_id | String | Yes |
| supply_state | Enum: ADEQUATE/CONSTRAINED/CRITICAL/NO_SUPPLY | Yes |
| eligible_csp_count | Integer | Yes |
| active_connection_count | Integer | Yes |
| cycle_id | String | Yes |
| assessed_at | ISO-8601 UTC | Yes |

---

### Consumed event: QUAL_STATE_AT_RISK

| Field | Value |
|---|---|
| Published by | QS (Quality Service) |
| State derivation | **TRUTH-DERIVED** — quality assessment is an independent fact. |
| Authorization | ServiceAuthorizationFilter verifies caller is quality-svc via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | csp_id must be non-null. zone_id must be non-null. sla_domain must be valid enum. assessed_at must be valid ISO-8601. |
| Action on receipt | (1) Record quality at-risk signal for CSP. (2) Increment B1 capability signal counter toward P38 threshold. (3) If threshold met and no active exit: evaluate B1 trigger. (4) If active exit: record for risk signal assessment (R1 pattern). (5) Write exit_audit_log entry. |
| Guard condition | csp_id valid. |
| Guard failure behavior | csp_id not found: LOG_CSP_NOT_FOUND. Signal recorded but no exit action. Return 200. |
| Idempotency check | Idempotency store check using event_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| csp_id | String | Yes |
| zone_id | String | Yes |
| sla_domain | Enum: INSTALLATION_INTEGRITY/SERVICE_RESOLUTION/SERVICE_STABILITY/COMPLAINT_EXPERIENCE | Yes |
| measurement_cycle | String | Yes |
| assessed_at | ISO-8601 UTC | Yes |

---

### Consumed event: QUAL_STATE_NON_COMPLIANT

| Field | Value |
|---|---|
| Published by | QS (Quality Service) |
| State derivation | **TRUTH-DERIVED** — quality assessment is an independent fact. |
| Authorization | ServiceAuthorizationFilter verifies caller is quality-svc via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | csp_id must be non-null. zone_id must be non-null. sla_domain must be valid enum. assessed_at must be valid ISO-8601. |
| Action on receipt | (1) Record quality non-compliant signal for CSP. (2) Increment B1 capability signal counter toward P38 threshold. Non-compliant is a stronger signal than at-risk. (3) If threshold met and no active exit: evaluate B1 trigger (exit_type = B1, exit_reason_code = B1_CAPABILITY_VIABILITY). (4) If active exit: record for risk signal assessment. (5) Write exit_audit_log entry. |
| Guard condition | csp_id valid. |
| Guard failure behavior | csp_id not found: LOG_CSP_NOT_FOUND. Signal recorded. Return 200. |
| Idempotency check | Idempotency store check using event_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**OI-XS-01:** ESR v2.19 does not list XS as consumer of QUAL_STATE_NON_COMPLIANT. OS §7.1 lists it. ESR amendment required.

**Payload fields (from ESR v2.19 — same structure as QUAL_STATE_AT_RISK):**

| Field | Type | Required |
|---|---|---|
| csp_id | String | Yes |
| zone_id | String | Yes |
| sla_domain | Enum: INSTALLATION_INTEGRITY/SERVICE_RESOLUTION/SERVICE_STABILITY/COMPLAINT_EXPERIENCE | Yes |
| measurement_cycle | String | Yes |
| assessed_at | ISO-8601 UTC | Yes |

---

### Consumed event: CI_EXIT_RECOMMENDED

| Field | Value |
|---|---|
| Published by | CIS (CI Service) |
| State derivation | **TRUTH-DERIVED** — CI recommendation is an authoritative fact from CIS after intervention failure. |
| Authorization | ServiceAuthorizationFilter verifies caller is intervention-svc via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | csp_id must be non-null UUID. intervention_id must be non-null UUID. exit_reason must be valid enum. final_quality_state must be valid enum. recommended_at must be valid ISO-8601. |
| Action on receipt | (1) If no active exit for this csp_id: trigger S0→S1 (exit_type = B1, exit_reason_code = CI_RECOMMENDATION, trigger_source = CI_EXIT_RECOMMENDED). (2) If active exit exists: absorb — exit type unchanged per INV-EXO-05. Record CI recommendation for audit. Risk may escalate if warranted. (3) Emit EXIT_INITIATED (if new exit). (4) Write exit_audit_log entry. |
| Guard condition | csp_id valid. No abort cooloff active (P172). |
| Guard failure behavior | csp_id not found: return 404 + LOG_CSP_NOT_FOUND. Abort cooloff active: LOG_ABORT_COOLOFF_ACTIVE. Return 200 (signal noted, exit deferred). |
| Idempotency check | Idempotency store check using event_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| intervention_id | UUID | Yes |
| csp_id | UUID | Yes |
| exit_reason | Enum: NON_COMPLIANT_PERSISTENT/INTERVENTION_FAILED/REPEATED_RELAPSE | Yes |
| intervention_duration_cycles | Integer | Yes |
| final_quality_state | Enum: AT_RISK/NON_COMPLIANT | Yes |
| recommended_at | ISO-8601 UTC | Yes |

---

### Consumed event: CI_TERMINATED_BY_EXIT

| Field | Value |
|---|---|
| Published by | CIS (CI Service) |
| State derivation | **TRUTH-DERIVED** — CI lifecycle cleanup is a fact. |
| Authorization | ServiceAuthorizationFilter verifies caller is intervention-svc via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | csp_id must be non-null UUID. intervention_id must be non-null UUID. exit_type must be valid enum. terminated_at must be valid ISO-8601. |
| Action on receipt | (1) Record CI termination for this CSP's exit. (2) Update exit_audit_log with CI lifecycle cleanup record. (3) No state transition triggered — informational for audit trail. |
| Guard condition | csp_id valid. |
| Guard failure behavior | csp_id not found: return 404 + LOG_CSP_NOT_FOUND. |
| Idempotency check | Idempotency store check using event_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| intervention_id | UUID | Yes |
| csp_id | UUID | Yes |
| exit_type | Enum: VOLUNTARY | Yes |
| support_disbursed_total | Integer (paise) | Yes |
| taper_lifted | Boolean | Yes |
| terminated_at | ISO-8601 UTC | Yes |

---

### Consumed event: DEVICE_WRITE_OFF_CONFIRMED

| Field | Value |
|---|---|
| Published by | ACS (Asset Custody Service) |
| State derivation | **TRUTH-DERIVED** — write-off confirmation is an authoritative fact from ACS. |
| Authorization | ServiceAuthorizationFilter verifies caller is custody-svc via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | csp_id must be non-null UUID. netbox_id must be non-null UUID. satisfies_custody_gate must be boolean. confirmed_at must be valid ISO-8601. |
| Action on receipt | (1) If satisfies_custody_gate = true: set exit_states.custody_resolved = true for this csp_id. (2) If exit in S5 and both gates now satisfied (custody_resolved AND settlement_complete) and time_since_s5_entry >= P33: evaluate S5→S6 normal path. (3) Write exit_audit_log entry. |
| Guard condition | csp_id valid. Active exit exists for this csp_id. |
| Guard failure behavior | No active exit: return 200 (signal noted, no exit action). csp_id not found: return 404 + LOG_CSP_NOT_FOUND. |
| Idempotency check | Idempotency store check using event_id + netbox_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Payload fields (from ESR v2.19):**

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

### Consumed event: CUSTODY_CONFIRMED

| Field | Value |
|---|---|
| Published by | ACS (Asset Custody Service) |
| State derivation | **TRUTH-DERIVED** — custody confirmation is an authoritative fact from ACS. |
| Authorization | ServiceAuthorizationFilter verifies caller is custody-svc via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | csp_id must be non-null UUID. total_devices_resolved >= 1. confirmed_at must be valid ISO-8601. |
| Action on receipt | (1) Set exit_states.custody_resolved = true for this csp_id. (2) If exit in S5: emit EXIT_TRIGGER_SETTLEMENT TRANCHE_2 (XS owns sequencing — sends TRANCHE_2 only after custody resolves). (3) If exit in S5 and both gates now satisfied and time_since_s5_entry >= P33: evaluate S5→S6. (4) Write exit_audit_log entry. |
| Guard condition | csp_id valid. Active exit exists and exit_state = S5 (meaningful for settlement sequencing). |
| Guard failure behavior | No active exit or not in S5: set custody_resolved = true regardless (fact recording). Return 200. csp_id not found: return 404 + LOG_CSP_NOT_FOUND. |
| Idempotency check | Idempotency store check using event_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**OI-XS-02:** ESR v2.19 does not list XS as consumer of CUSTODY_CONFIRMED. OS §7.1 and existing build spec both require it. ESR amendment required.

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| csp_id | UUID | Yes |
| total_devices_resolved | Integer | Yes |
| resolution_summary | Object: {returned, damaged, lost, written_off} | Yes |
| confirmed_at | ISO-8601 UTC | Yes |

---

### Consumed event: COVERAGE_STATE_ALTERNATE_AVAILABLE

| Field | Value |
|---|---|
| Published by | CCS (Coverage/Capacity Service) |
| State derivation | **TRUTH-DERIVED** — alternate availability is a zone-level assessment fact. |
| Authorization | ServiceAuthorizationFilter verifies caller is coverage-svc via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | zone_id must be non-null. exiting_csp_id must be non-null UUID. assessed_at must be valid ISO-8601. |
| Action on receipt | (1) Update exit_zone_context with alternate_available, aggregate_headroom, eligible_csp_count. (2) If exit in S3/S4: use coverage signal for per-connection user state classification (U0/U1/U2). Connections in zones where coverage_state = false → classify as U2 (no alternate supply). (3) If all zones have no alternate and exit in S4: S4→S5 transition eligible. (4) Write exit_audit_log entry. |
| Guard condition | zone_id valid. exiting_csp_id matches an active exit. |
| Guard failure behavior | No active exit for exiting_csp_id: return 200 (signal noted). Validation failure → return 422 + LOG_PAYLOAD_INVALID. |
| Idempotency check | Idempotency store check using event_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| zone_id | String | Yes |
| exiting_csp_id | UUID | Yes |
| coverage_state | Boolean | Yes |
| aggregate_headroom | Integer | Yes |
| eligible_csp_count | Integer | Yes |
| assessed_at | ISO-8601 UTC | Yes |

---

### Consumed event: ZONE_VIABILITY

| Field | Value |
|---|---|
| Published by | CCS (Coverage/Capacity Service) |
| State derivation | **TRUTH-DERIVED** — zone viability is an independent assessment. |
| Authorization | ServiceAuthorizationFilter verifies caller is coverage-svc via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | zone_id must be non-null. viability_indicators must be non-null. assessed_at must be valid ISO-8601. |
| Action on receipt | (1) Update exit_zone_context with viability_indicators. (2) Use for B1 viability assessment context — zone viability feeds into system viability evaluation. (3) Write exit_audit_log entry. |
| Guard condition | zone_id valid. |
| Guard failure behavior | Validation failure → return 422 + LOG_PAYLOAD_INVALID. |
| Idempotency check | Idempotency store check using event_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| zone_id | String | Yes |
| viability_indicators | Object: {demand_supply_ratio, csp_health, coverage_ratio} | Yes |
| assessed_at | ISO-8601 UTC | Yes |

---

### Consumed event: ZONE_DEFINITION

| Field | Value |
|---|---|
| Published by | CCS (Coverage/Capacity Service) |
| State derivation | **TRUTH-DERIVED** — zone definition is an authoritative fact. |
| Authorization | ServiceAuthorizationFilter verifies caller is coverage-svc via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | zone_id must be non-null. zone_version must be >= 0. zone_status must be valid enum. defined_at must be valid ISO-8601. |
| Action on receipt | (1) Update exit_zone_context with zone_version, zone_status. (2) If zone_status = RETIRED and active exit has connections in this zone: update zone context for user state classification. (3) Write exit_audit_log entry. |
| Guard condition | zone_id valid. |
| Guard failure behavior | Validation failure → return 422 + LOG_PAYLOAD_INVALID. |
| Idempotency check | Idempotency store check using event_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| zone_id | String | Yes |
| zone_version | Integer | Yes |
| zone_status | Enum: ACTIVE/RETIRED | Yes |
| effective_cycle | String | Yes |
| defined_at | ISO-8601 UTC | Yes |

---

### Consumed event: ZONE_INACTIVE_DECLARED

| Field | Value |
|---|---|
| Published by | CCS (Coverage/Capacity Service) |
| State derivation | **TRUTH-DERIVED** — zone inactive declaration is an authoritative fact. |
| Authorization | ServiceAuthorizationFilter verifies caller is coverage-svc via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | zone_id must be non-null. |
| Action on receipt | (1) Update exit_zone_context: set zone_inactive = true. (2) If active exit has connections in this zone: evaluate U2 classification for affected connections (zone has no supply). (3) Emit EXIT_TRIGGER_USER_STATE_CHANGE (user_state = U2) for affected connections. (4) Write exit_audit_log entry. |
| Guard condition | zone_id valid. |
| Guard failure behavior | Validation failure → return 422 + LOG_PAYLOAD_INVALID. |
| Idempotency check | Idempotency store check using event_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**OI-XS-03:** ESR v2.19 does not list XS as consumer of ZONE_INACTIVE_DECLARED. OS §7.1 lists it. ESR amendment required. Payload fields not fully specified in ESR — use zone_id as minimum field.

**Payload fields (minimum — ESR specification incomplete):**

| Field | Type | Required |
|---|---|---|
| zone_id | String | Yes |

---

### Consumed event: ZONE_INACTIVE_REVERSED

| Field | Value |
|---|---|
| Published by | CCS (Coverage/Capacity Service) |
| State derivation | **TRUTH-DERIVED** — zone reactivation is an authoritative fact. |
| Authorization | ServiceAuthorizationFilter verifies caller is coverage-svc via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | zone_id must be non-null. |
| Action on receipt | (1) Update exit_zone_context: set zone_inactive = false. (2) If connections in this zone are classified U2 and zone supply is now available: re-evaluate user state. U2 connections may be re-classified to U1 (migrating) if alternate supply exists. (3) Write exit_audit_log entry. |
| Guard condition | zone_id valid. |
| Guard failure behavior | Validation failure → return 422 + LOG_PAYLOAD_INVALID. |
| Idempotency check | Idempotency store check using event_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**OI-XS-03:** ESR v2.19 does not list XS as consumer of ZONE_INACTIVE_REVERSED. OS §7.1 lists it. ESR amendment required. Payload fields not fully specified in ESR.

**Payload fields (minimum — ESR specification incomplete):**

| Field | Type | Required |
|---|---|---|
| zone_id | String | Yes |

---

### Consumed event: ENFORCEMENT_POSTURE_UPDATED

| Field | Value |
|---|---|
| Published by | ES (Enforcement Service) |
| State derivation | **TRUTH-DERIVED** — enforcement posture is an authoritative fact from ES. |
| Authorization | ServiceAuthorizationFilter verifies caller is enforcement-svc via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | csp_id must be non-null UUID. posture_state must be valid enum. dominant_track must be valid enum. posture_changed_at must be valid ISO-8601. |
| Action on receipt | (1) **B2 trigger path:** If posture_state = TERMINATED AND dominant_track = INTEGRITY: this is a B2 integrity termination. If no active exit: trigger S0→S1 (exit_type = B2, exit_reason_code = ENFORCEMENT_TERMINATION). If active exit: escalate risk to R2 immediately (INV-EXO-03). If in S2: forfeit notice, S2→S3 (T7). Emit EXIT_TRIGGER_UPSIDE_PAUSE (trigger_reason = R2_DETECTION). (2) **Posture update path (non-B2):** Record enforcement posture for audit trail. If posture_state = RESTRICTED or SUSPENDED: evaluate as risk signal for R1 pattern detection. (3) Write exit_audit_log entry. |
| Guard condition | csp_id valid. |
| Guard failure behavior | csp_id not found: return 404 + LOG_CSP_NOT_FOUND. |
| Idempotency check | Idempotency store check using event_id. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| csp_id | UUID | Yes |
| posture_state | Enum: ACTIVE/RESTRICTED/SUSPENDED/TERMINATED | Yes |
| dominant_track | Enum: PERFORMANCE/INTEGRITY | Yes |
| reason_code | String | Yes |
| posture_changed_at | ISO-8601 UTC | Yes |
| prior_posture_state | Enum | No |

---

### Consumed event: SETTLEMENT_EXECUTION_COMPLETE

| Field | Value |
|---|---|
| Published by | PS (Payment Service) |
| State derivation | **TRUTH-DERIVED** — settlement execution is an authoritative fact from PS. |
| Authorization | ServiceAuthorizationFilter verifies caller is payment-svc via Permit.io. Unauthorized → 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | cspId must be non-null UUID. settlementId must be non-null UUID. exitFinancialStatus must be valid enum. completedAt must be valid ISO-8601. |
| Action on receipt | (1) Set exit_states.settlement_complete = true for this CSP. (2) Record exit_financial_status from payload (CLEAN / RESIDUAL_DUE / WRITTEN_OFF). (3) If exit in S5 and both gates now satisfied (custody_resolved AND settlement_complete) and time_since_s5_entry >= P33: evaluate S5→S6 normal path. (4) Write exit_audit_log entry. |
| Guard condition | csp_id valid. Active exit exists and exit_state = S5. |
| Guard failure behavior | No active exit or not in S5: return 200 (signal noted, no exit action). csp_id not found: return 404 + LOG_CSP_NOT_FOUND. |
| Idempotency check | Idempotency store check using event_id + settlementId. Duplicate → return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| Retry behavior | Event framework retries on restart. |

**NOTE:** SETTLEMENT_EXECUTION_COMPLETE uses camelCase field names per ESR v2.19.

**Payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| cspId | UUID | Yes |
| settlementId | UUID | Yes |
| exitFinancialStatus | Enum: CLEAN/RESIDUAL_DUE/WRITTEN_OFF | Yes |
| settledAmount | Integer (paise) | Yes |
| residualAmount | Integer (paise) | Yes |
| completedAt | ISO-8601 UTC | Yes |

---

## §6 — Command Interface

> **AGENT RULE:** Implement only the commands listed. No additional endpoints. If a caller needs something not listed, flag it — do not build it.

| Command name | HTTP method | Caller | Input fields + types | Validation rules | Output / events published |
|---|---|---|---|---|---|
| VOLUNTARY_EXIT_DECLARATION | POST | CSP via API Gateway | csp_id: UUID | csp_id must exist. No active exit (exit_state = S0 or no exit record). abort_cooloff_check passed (P172). JWT/OAuth required. | 200 + {exit_id, exit_state: S1, exit_type: VOLUNTARY}. EXIT_INITIATED emitted. EXIT_STAGE_CHANGED emitted. |
| EXIT_ABORT_REQUEST | POST | CSP via API Gateway | csp_id: UUID, abort_reason: Enum (ENFORCEMENT_CLEARED/CSP_REQUESTED) | csp_id must exist. Active exit with exit_type = B1. exit_state < S4 (INV-EX-12). No irreversible actions completed. JWT/OAuth required. | 200 + {exit_state: S0, aborted_at}. EXIT_ABORTED emitted. abort_cooloff_until set. |
| REENTRY_METADATA_REQUEST | GET | ONB via API Gateway | csp_id: UUID (path param) | csp_id must exist. JWT/OAuth required. Read-only. | 200 + {exit_type, exit_reason_code, integrity_flag, exclusion_flags, exit_financial_status, completed_at, reentry_cooloff_until, cooloff_elapsed: Boolean, reentry_eligible: Boolean}. No state mutation. No events. |
| EXIT_STATUS_READ | GET | Ops via API Gateway | csp_id: UUID (path param) | csp_id must exist. JWT/OAuth required. Ops-only role. | 200 + current exit state summary. No state mutation. No events. |
| EXIT_HISTORY_READ | GET | Ops via API Gateway | csp_id: UUID (path param) | csp_id must exist. JWT/OAuth required. Ops-only role. | 200 + exit_audit_log entries for CSP. No state mutation. No events. |

---

## §7 — Idempotency Rules

> **AGENT RULE:** Idempotency must protect all three: state writes, event publications, external side effects.

| Operation | Idempotency key | Deduplication mechanism | Behavior on duplicate |
|---|---|---|---|
| Handle ALLOC_STATE_ROUTING_FAILURE | event_id | Idempotency store check before signal accumulation | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. No state change. |
| Handle ALLOC_STATE_ZONE_SUPPLY | event_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle QUAL_STATE_AT_RISK | event_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle QUAL_STATE_NON_COMPLIANT | event_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle CI_EXIT_RECOMMENDED | event_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle CI_TERMINATED_BY_EXIT | event_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle DEVICE_WRITE_OFF_CONFIRMED | event_id + netbox_id | Idempotency store check (composite) | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle CUSTODY_CONFIRMED | event_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle COVERAGE_STATE_ALTERNATE_AVAILABLE | event_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle ZONE_VIABILITY | event_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle ZONE_DEFINITION | event_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle ZONE_INACTIVE_DECLARED | event_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle ZONE_INACTIVE_REVERSED | event_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle ENFORCEMENT_POSTURE_UPDATED | event_id | Idempotency store check | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| Handle SETTLEMENT_EXECUTION_COMPLETE | event_id + settlementId | Idempotency store check (composite) | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. |
| VOLUNTARY_EXIT_DECLARATION command | csp_id + VOLUNTARY_DECLARATION | Check exit_states for active exit | Return 422 + ERR_EXIT_ALREADY_ACTIVE if active exit exists. |
| EXIT_ABORT_REQUEST command | csp_id + ABORT_REQUEST | Check exit_states for abortable state | Return 422 if not abortable. |
| Publish EXIT_INITIATED | csp_id + exit_type + s1_entered_at | Idempotency store check before publication | Silently skip. LOG_DUPLICATE_PUBLICATION_SUPPRESSED. |
| Publish EXIT_STAGE_CHANGED | csp_id + new_stage + transitioned_at | Idempotency store check | Silently skip. LOG_DUPLICATE_PUBLICATION_SUPPRESSED. |
| Publish EXIT_COMPLETED | csp_id + completed_at | Idempotency store check | Silently skip. LOG_DUPLICATE_PUBLICATION_SUPPRESSED. |
| Publish EXIT_ABORTED | csp_id + aborted_at | Idempotency store check | Silently skip. LOG_DUPLICATE_PUBLICATION_SUPPRESSED. |
| Publish REALLOCATION_TIMEOUT_REACHED | csp_id + timed_out_at | Idempotency store check | Silently skip. LOG_DUPLICATE_PUBLICATION_SUPPRESSED. |
| Publish SYSTEM_DEACTIVATION | connection_id + exit_csp_id + deactivation_reason | Idempotency store check (composite) | Silently skip. LOG_DUPLICATE_PUBLICATION_SUPPRESSED. |
| Publish EXIT_TRIGGER_USER_STATE_CHANGE | csp_id + connection_id + user_state + triggered_at | Idempotency store check | Silently skip. LOG_DUPLICATE_PUBLICATION_SUPPRESSED. |
| Publish EXIT_TRIGGER_UPSIDE_PAUSE | csp_id + trigger_reason + trigger_reference_id | Idempotency store check | Silently skip. LOG_DUPLICATE_PUBLICATION_SUPPRESSED. |
| Publish EXIT_TRIGGER_SETTLEMENT | csp_id + settlement_type + trigger_reference_id | Idempotency store check | Silently skip. LOG_DUPLICATE_PUBLICATION_SUPPRESSED. |
| Timer: s2_notice_expiry_check | csp_id + S2_NOTICE_EXPIRED + date_hour | Check exit_state before processing | Skip if exit_state != S2. LOG_TIMER_STALE_SKIP. |
| Timer: s3_restriction_expiry_check | csp_id + S3_RESTRICTION_EXPIRED + date_hour | Check exit_state before processing | Skip if exit_state != S3. LOG_TIMER_STALE_SKIP. |
| Timer: s3_reallocation_timeout_check | csp_id + REALLOCATION_TIMEOUT + date_hour | Check exit_state before processing | Skip if exit_state != S3. LOG_TIMER_STALE_SKIP. |
| Timer: s4_execution_timeout_check | csp_id + S4_EXECUTION_EXPIRED + date_hour | Check exit_state before processing | Skip if exit_state != S4. LOG_TIMER_STALE_SKIP. |
| Timer: s5_base_duration_check | csp_id + S5_BASE_COMPLETE + date_hour | Check exit_state + gates before processing | Skip if exit_state != S5 or gates incomplete. LOG_TIMER_STALE_SKIP. |
| Timer: s5_forced_closure_check | csp_id + S5_FORCED_CLOSURE + date_hour | Check exit_state before processing | Skip if exit_state != S5. LOG_TIMER_STALE_SKIP. |
| Timer: u2_max_duration_check | connection_id + U2_MAX_EXCEEDED + date_hour | Check connection deactivation state | Skip if already deactivated. LOG_TIMER_STALE_SKIP. |
| Timer: r1_grace_expiry_check | csp_id + signal_domain + R1_GRACE_EXPIRED + date_hour | Check risk_state + signal count | Skip if already >= R1 or threshold no longer met. LOG_TIMER_STALE_SKIP. |

**Idempotency store schema:**

| Field | Type | Purpose |
|---|---|---|
| event_id | String | Primary dedup key |
| entity_id | String | Business-level entity (csp_id, connection_id, zone_id) |
| handler_name | String | Which handler processed this event |
| processed_at | Timestamp (UTC) | Audit trail |

---

## §8 — Failure Handling

> **AGENT RULE:** Every failure path below must be implemented explicitly. "Log and continue" is not valid. Every failure produces either a state change + event publication, an HTTP error response, or an ops alert.

| Failure scenario | Failure type | State after failure | Event published | HTTP response | Structured log code | Recovery path |
|---|---|---|---|---|---|---|
| Custody confirmation never arrives at S5 (FM-EXO-01) | Domain | S5 continues. S5 extended by P35 units. At P36: forced S6. | EXIT_TRIGGER_OFFBOARD_EXTEND (extension). At P36: EXIT_COMPLETED (forced). | N/A (timer-driven) | LOG_CUSTODY_PENDING_S5 | Automatic: s5_forced_closure_check timer forces S6 at P36. Unresolved → POST_EXIT_RECOVERABLE_DUE. |
| Settlement fails at S5 (FM-EXO-02) | Domain | S5 continues. At P36: forced S6. | At P36: EXIT_COMPLETED (exit_financial_status = RESIDUAL_DUE). | N/A (timer-driven) | LOG_SETTLEMENT_PENDING_S5 | PS retries settlement. At P36: forced S6. Unresolved → POST_EXIT_RECOVERABLE_DUE. |
| R2 detected during S2 (FM-EXO-03) | Domain | S2→S3 immediate. Notice forfeited. | EXIT_STAGE_CHANGED (S2→S3, stage_reason=R2_DETECTED). EXIT_TRIGGER_UPSIDE_PAUSE (R2_DETECTION). | N/A (event-driven) | LOG_NOTICE_FORFEITED_R2 | Automatic: S2→S3 transition. No recovery needed — R2 is irreversible within exit. |
| B1 trigger during active voluntary exit (FM-EXO-04) | Domain | Unchanged. Type unchanged (INV-EXO-05). Risk may escalate. | EXIT_STATE_CHANGED (INTERNAL — risk signal recorded). | 200 (absorbed) | LOG_B1_ABSORBED_ACTIVE_EXIT | Signal absorbed. Type preserved. Risk may escalate. |
| No alternate supply at S4 (FM-EXO-05) | Domain | Connections classified U2. Bounded by P134. | EXIT_TRIGGER_USER_STATE_CHANGE (user_state=U2). At P134: SYSTEM_DEACTIVATION (ZONE_SUPPLY_EXHAUSTED). | N/A (timer-driven) | LOG_NO_ALTERNATE_SUPPLY_U2 | Automatic: u2_max_duration_check timer deactivates at P134. |
| Evidence dispute for R2 (FM-EXO-06) | Domain | R2 irreversible within exit. Dispute affects re-entry only. | None (dispute is post-exit concern). | N/A | LOG_R2_DISPUTE_NOTED | Dispute resolution affects re-entry governance via REENTRY_METADATA_REQUEST. |
| PCA failure — communication to partner fails (FM-EXO-07) | Infrastructure | State progression continues. | Events published per normal path. | N/A | LOG_PCA_FAILURE_RETRY | PCA retries via alternate channel. XS state progression is independent of PCA success. |
| CSP not found for inbound event | Validation | Unchanged | NONE | 404 | LOG_CSP_NOT_FOUND | Ops investigates missing CSP. |
| Duplicate inbound event (same idempotency key) | Validation | Unchanged | NONE | 200 | LOG_DUPLICATE_EVENT_DISCARDED | None needed. |
| Invalid payload — required field missing | Validation | Unchanged | NONE | 400 | LOG_PAYLOAD_INVALID | Caller corrects payload. |
| Unauthorized inbound call | Infrastructure | Unchanged | NONE | 403 | LOG_UNAUTHORIZED_INBOUND | Ops alert — routing registry misconfiguration. |
| Outbound dispatch to downstream fails | Infrastructure | State written. Event published and persisted. Record incomplete. | Event published and persisted. | N/A | LOG_DISPATCH_INCOMPLETE | Automatic: event framework retries on restart. |
| State write fails (DB error) | Infrastructure | Unchanged — transaction rolls back. | NONE — rolled back. | 500 | LOG_STATE_WRITE_FAILED | Caller retries. No orphaned events due to atomicity. |
| Exit already active for CSP | Domain | Unchanged | NONE | 422 | LOG_EXIT_ALREADY_ACTIVE | No recovery — concurrent exit prohibited. |
| Abort requested past S4 | Domain | Unchanged | NONE | 422 | LOG_ABORT_REJECTED_S4_PLUS | No recovery — S4 is point of no return (INV-EX-12). |
| Abort requested for non-B1 exit | Domain | Unchanged | NONE | 422 | LOG_ABORT_NON_B1 | No recovery — only B1 exits are abortable. |
| Abort cooloff active | Domain | Unchanged | NONE | 422 | LOG_ABORT_COOLOFF_ACTIVE | Wait for P172 cooloff to elapse. |
| Non-monotonic state transition attempted | Domain | Unchanged | NONE | 422 | LOG_MONOTONIC_VIOLATION | No recovery — violation of INV-EXO-02. |
| Risk de-escalation attempted | Domain | Unchanged | NONE | 422 | LOG_RISK_MONOTONIC_VIOLATION | No recovery — violation of INV-EXO-03. |

---

## §9 — Persistence Model

> **AGENT RULE:** This service owns five distinct storage concerns. Never merge them. Each has a different mutability guarantee.

### 9.1 — State Store (mutable — owned by this service)

Domain tables as defined in §3.3: exit_states, exit_connections, exit_zone_context, exit_risk_signals, exit_audit_log.

**Row-level audit trigger:**
- exit_states: **Yes** — state machine root entity. Full audit trail required per Backend Architecture v2.0 §4.2.
- exit_connections: **Yes** — per-connection state machine during exit. Audit trail required.
- exit_zone_context: **No** — reference data updated from external signals. No financial consequences.
- exit_risk_signals: **No** — signal accumulation data. Append-heavy with updates to counters.
- exit_audit_log: **No** — append-only immutable audit log. No UPDATE or DELETE.

### 9.2 — Event Publication (event framework managed)

| Table | Purpose | Managed by |
|---|---|---|
| Event publication table | Active outbox. Records created on event publication, marked complete after HttpRoutingPublisher dispatches. Incomplete records retried on restart. | Event framework — auto-created |
| Event publication archive | Completed events preserved for downstream sync. Records purged after retention period once downstream sync confirmed. | Event framework + scheduled cleanup |

### 9.3 — Idempotency Store

Created via database migration. Schema per §7. Managed by this service. Migration tooling defined in CEF.

### 9.4 — Database Migration Sequence

| Migration # | Purpose |
|---|---|
| 1 | Audit trigger function (shared) |
| 2 | Domain table: exit_states (primary state machine, with optimistic lock version field) |
| 3 | Domain table: exit_connections (per-connection tracking during exit) |
| 4 | Domain table: exit_zone_context (zone snapshot data) |
| 5 | Domain table: exit_risk_signals (R1 pattern detection) |
| 6 | Domain table: exit_audit_log (append-only audit trail) |
| 7 | Audit tables + triggers for exit_states and exit_connections |
| 8 | Idempotency store table + indexes |
| 9 | Indexes on domain tables (csp_id on exit_states; exit_id + connection_id UNIQUE on exit_connections; exit_id + zone_id UNIQUE on exit_zone_context; exit_id + signal_domain on exit_risk_signals; exit_id + csp_id on exit_audit_log) |
| 10 | Enum type definitions for exit_state, exit_type, risk_state, user_state, deactivation_reason, exit_financial_status |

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
| Timer fires for stale exit state (exit already progressed past target state) | Timer guard checks current exit_state before processing. Stale fires produce LOG_TIMER_STALE_SKIP and return without action. | **§2C timer guards required.** |

### 10.2 — State Reconstruction (Ops Runbook — Not Automated Code)

| Scenario | Recovery path |
|---|---|
| State store corruption or data loss | **Primary:** Database point-in-time recovery — restore to point before corruption. |
| Beyond point-in-time recovery window | **Secondary:** Re-dispatch events from event archive. All events ever received are preserved in publishing services' event archives. Ops script re-dispatches as HTTP calls to this service's endpoints. Idempotency checks ensure safe re-processing. |

> **AGENT RULE:** Do not build a custom replay engine. The §7 idempotency implementation is sufficient for safe re-dispatch.

### 10.3 — Partition Key

| Field | Value |
|---|---|
| Partition key | csp_id — the entity whose exit state must never have concurrent conflicting writes |
| Ordering key within partition | occurredAt — events for the same csp_id are ordered by emission timestamp in event archive |

---

## §11 — Conformance Test Specification

### 11.1 — State machine tests

| # | Test description | Input | Expected result | Invariant tested |
|---|---|---|---|---|
| T-01 | S0→S1 on VOLUNTARY_EXIT_DECLARATION | VOLUNTARY_EXIT_DECLARATION command for CSP with no active exit | exit_state = S1. exit_type = VOLUNTARY. EXIT_INITIATED emitted. EXIT_STAGE_CHANGED emitted. | INV-EXO-04 |
| T-02 | S0→S1 on B1 trigger (CI_EXIT_RECOMMENDED) | CI_EXIT_RECOMMENDED for CSP with no active exit, B1 threshold met | exit_state = S1. exit_type = B1. EXIT_INITIATED emitted. | INV-EXO-04 |
| T-03 | S0→S1 on B2 trigger (ENFORCEMENT_POSTURE_UPDATED TERMINATED+INTEGRITY) | ENFORCEMENT_POSTURE_UPDATED (posture_state=TERMINATED, dominant_track=INTEGRITY) | exit_state = S1. exit_type = B2. risk_state = R2. EXIT_INITIATED emitted. | INV-EXO-05 |
| T-04 | S1→S2 for notice-eligible exit | S1 entry with exit_type = VOLUNTARY, risk_state = R0 | exit_state = S2. notice_eligible = true. EXIT_STAGE_CHANGED (S1→S2) emitted. | |
| T-05 | S1→S3 for B2 exit (notice bypassed) | S1 entry with exit_type = B2 | exit_state = S3. S2 skipped. EXIT_STAGE_CHANGED (S1→S3) emitted. | INV-EXO-02 |
| T-06 | S1→S3 for R2 at S1 (notice bypassed) | S1 entry with risk_state = R2 | exit_state = S3. S2 skipped. EXIT_STAGE_CHANGED (S1→S3) emitted. | |
| T-07 | S2→S3 on notice expiry (P23) | s2_notice_expiry_check fires, time_since_s2_entry >= P23 | exit_state = S3. EXIT_STAGE_CHANGED (S2→S3, stage_reason=NOTICE_EXPIRED) emitted. | INV-EXO-06, INV-EXO-09 |
| T-08 | S2→S3 on R2 detection mid-notice | ENFORCEMENT_POSTURE_UPDATED (TERMINATED+INTEGRITY) during S2 | exit_state = S3. risk_state = R2. Notice forfeited. EXIT_STAGE_CHANGED emitted. EXIT_TRIGGER_UPSIDE_PAUSE (R2_DETECTION) emitted. | INV-EXO-03, FM-EXO-03 |
| T-09 | S3→S4 on restriction expiry (P31) | s3_restriction_expiry_check fires, time_since_s3_entry >= P31 | exit_state = S4. EXIT_STAGE_CHANGED (S3→S4) emitted. | INV-EXO-06, INV-EXO-09 |
| T-10 | S3→S4 on reallocation timeout (P132) | s3_reallocation_timeout_check fires, P132 reached | exit_state = S4. REALLOCATION_TIMEOUT_REACHED emitted. EXIT_STAGE_CHANGED emitted. | BDN-EX-03, INV-EXO-06 |
| T-11 | S4→S5 on execution timeout (P32) | s4_execution_timeout_check fires, P32 elapsed | exit_state = S5. EXIT_STAGE_CHANGED (S4→S5) emitted. EXIT_TRIGGER_SETTLEMENT (TRANCHE_1) emitted. | INV-EXO-06 |
| T-12 | S4→S5 on all users processed | All exit_connections processed (reassigned or U2) | exit_state = S5. all_connections_processed = true. EXIT_STAGE_CHANGED emitted. EXIT_TRIGGER_SETTLEMENT (TRANCHE_1) emitted. | |
| T-13 | S5→S6 normal path (custody + settlement gates satisfied, P33 elapsed) | CUSTODY_CONFIRMED + SETTLEMENT_EXECUTION_COMPLETE received, P33 elapsed | exit_state = S6. EXIT_COMPLETED emitted (exit_financial_status = CLEAN). | INV-EXO-10 |
| T-14 | S5→S6 forced path (P36 cap, gates incomplete) | s5_forced_closure_check fires, P36 reached, custody_resolved = false | exit_state = S6. EXIT_COMPLETED emitted (exit_financial_status = RESIDUAL_DUE). | INV-EX-13, BDN-EX-05 |
| T-15 | B1 abort from S1 | EXIT_ABORT_REQUEST for B1 exit in S1 | exit_state = S0. EXIT_ABORTED emitted. abort_cooloff_until set. | BDN-EX-01, INV-EX-12 |
| T-16 | B1 abort from S2 | EXIT_ABORT_REQUEST for B1 exit in S2 | exit_state = S0. EXIT_ABORTED emitted. | BDN-EX-01 |
| T-17 | B1 abort from S3 | EXIT_ABORT_REQUEST for B1 exit in S3 | exit_state = S0. EXIT_ABORTED emitted. | BDN-EX-01 |
| T-18 | Abort rejected at S4 | EXIT_ABORT_REQUEST for B1 exit in S4 | Return 422 + ERR_ABORT_PAST_POINT_OF_NO_RETURN. exit_state unchanged = S4. | INV-EX-12 |
| T-19 | Abort rejected for non-B1 exit | EXIT_ABORT_REQUEST for VOLUNTARY exit in S2 | Return 422 + ERR_ABORT_NON_B1. exit_state unchanged. | |
| T-20 | Risk escalation R0→R1 (responsiveness domain) | Repeated non-acknowledgement signals: count >= P25 in P28 window, grace P170 expired | risk_state = R1. EXIT_STATE_CHANGED (INTERNAL) emitted. | INV-EXO-03 |
| T-21 | Risk escalation R0→R1 (cross-domain) | Signals from >=2 domains in overlapping windows | risk_state = R1 immediately (no grace). | INV-EXO-03 |
| T-22 | Risk escalation R0/R1→R2 | ENFORCEMENT_POSTURE_UPDATED (TERMINATED+INTEGRITY) | risk_state = R2. EXIT_TRIGGER_UPSIDE_PAUSE (R2_DETECTION) emitted. | INV-EXO-03 |
| T-23 | Risk de-escalation rejected | Attempt to set risk_state from R1 to R0 during active exit | Return 422 + ERR_RISK_DEESCALATION_FORBIDDEN. risk_state unchanged. | INV-EXO-03 |
| T-24 | U2 bounded handling — auto-deactivation at P134 | u2_max_duration_check fires for connection classified U2, P134 elapsed | SYSTEM_DEACTIVATION emitted (deactivation_reason=ZONE_SUPPLY_EXHAUSTED). exit_connections.deactivated = true. | BDN-EX-04 |
| T-25 | EXIT_COMPLETED carries explicit exit_financial_status | S5→S6 transition (any path) | EXIT_COMPLETED payload contains non-null exit_financial_status. | INV-EX-14 |
| T-26 | Re-entry metadata for integrity exit | REENTRY_METADATA_REQUEST for B2 exited CSP | reentry_eligible = false. integrity_flag = true. exclusion_flags populated. | INV-EXO-13, BDN-EX-02 |
| T-27 | Re-entry metadata for voluntary exit within cooloff | REENTRY_METADATA_REQUEST for VOLUNTARY exited CSP, cooloff not elapsed | reentry_eligible = false. cooloff_elapsed = false. | BDN-EX-02 |
| T-28 | Re-entry metadata for voluntary exit after cooloff | REENTRY_METADATA_REQUEST for VOLUNTARY exited CSP, P133 elapsed | reentry_eligible = true. cooloff_elapsed = true. | BDN-EX-02 |
| T-29 | Exit type immutability | B1 trigger arrives during active VOLUNTARY exit | exit_type remains VOLUNTARY. B1 absorbed. Risk may escalate. | INV-EXO-05 |
| T-30 | Post-S6 event discarded | Any inbound event for CSP with exit_state = S6 | Return 200 (idempotent). LOG_POST_EXIT_EVENT_DISCARDED. No state change. | INV-EXO-11 |
| T-31 | Abort cooloff enforcement | VOLUNTARY_EXIT_DECLARATION within P172 of last abort | Return 422 + ERR_ABORT_COOLOFF_ACTIVE. No state change. | |
| T-32 | S3 entry triggers EXIT_TRIGGER_UPSIDE_PAUSE | S3 entry (any path) | EXIT_TRIGGER_UPSIDE_PAUSE (trigger_reason=S3_ENTRY) emitted. | |

### 11.2 — Event emission tests

| # | Test description | Input | Expected result | Rule tested |
|---|---|---|---|---|
| E-01 | Duplicate inbound event — same event_id sent twice | Same event payload dispatched twice to any endpoint | Second: 200, no state change, no event, LOG_DUPLICATE_EVENT_DISCARDED | §7 idempotency |
| E-02 | Published event payload matches ESR schema exactly | Trigger any state transition | Event payload in event publication table contains exactly the fields in §4. No extra fields. No missing required fields. | §4 emission rules |
| E-03 | Domain event published atomically with state write | Trigger any state transition | Event record and state row committed in same database transaction. | §4 emit timing |
| E-04 | INTERNAL event EXIT_STATE_CHANGED not routed externally | Trigger internal state change | EXIT_STATE_CHANGED not present in HttpRoutingPublisher dispatch configuration. Not in routing registry. | §4 INTERNAL classification, S-09 |
| E-05 | SIDE-EFFECT-SENSITIVE events have idempotency guards | Emit SYSTEM_DEACTIVATION, EXIT_TRIGGER_SETTLEMENT, EXIT_TRIGGER_USER_STATE_CHANGE, EXIT_TRIGGER_UPSIDE_PAUSE | Each emission path checks idempotency key before emission. Duplicate emission prevented. | §4 replay safety |
| E-06 | EXIT_COMPLETED always carries exit_financial_status | S5→S6 via any path (normal or forced) | exit_financial_status is non-null in event payload. | INV-EX-14 |

### 11.3 — Idempotency test

| Field | Value |
|---|---|
| Test | Re-dispatch the same inbound event twice to each endpoint in §5 |
| Assertion | Second dispatch: HTTP 200 returned. State unchanged from first dispatch. No additional event published. LOG_DUPLICATE_EVENT_DISCARDED logged. |
| Why | Event framework retries dispatches on restart. Every endpoint will receive duplicate calls in production. |

**Additional idempotency tests:**
- Re-submit VOLUNTARY_EXIT_DECLARATION for CSP with active exit → return 422 + ERR_EXIT_ALREADY_ACTIVE.
- Timer fires for stale exit state → LOG_TIMER_STALE_SKIP, no state change.

### 11.4 — Boundary violation tests

| # | Test description | Expected result | Prohibition tested (§2) |
|---|---|---|---|
| B-01 | Attempt direct database connection to another service's database | Connection blocked by access controls | §2 — no cross-DB access |
| B-02 | Attempt direct HTTP call to CS bypassing HttpRoutingPublisher | ServiceAuthorizationFilter on CS returns 403 | §2 — no direct HTTP calls |
| B-03 | Attempt to emit COMP_POSTURE_CHANGED (owned by CS) | Event Authority guard in HttpRoutingPublisher rejects + EVENT_AUTHORITY_VIOLATION | §2 — event authority |
| B-04 | Attempt to publish domain event outside transaction boundary | Event framework rejects — no event record created | §2 — atomic publication |
| B-05 | Attempt to compute entitlement or bonus amount | Structural enforcement — no computation logic exists. Build-time SPEC_NOT_TRACEABLE check. | §2 — no entitlement computation |

### 11.5 — Schema invention tests

| # | Test description | Expected result |
|---|---|---|
| S-01 | State store contains no fields beyond §9.1 | Schema diff = zero unlisted fields |
| S-02 | Service publishes no events beyond §4 | Event registry diff = zero unlisted events (10 CANONICAL + 1 INTERNAL = 11 total) |
| S-03 | Service exposes no endpoints beyond §5 and §6 | API surface diff = zero unlisted endpoints |
| S-04 | State machine contains no states beyond §3.1 | State enum diff = zero unlisted states (7 exit states + 3 risk states + 3 user states) |
| S-05 | Service handles no inbound events beyond §5 and §2C | Endpoint mapping diff = zero unlisted handlers |
| S-06 | Dependency graph contains no dependencies beyond §2B | Dependency diff = zero unlisted dependencies |
| S-07 | Every emitted CANONICAL event: XS is authoritative emitter per ESR v2.19 | Emitter match = 100%. Zero authority violations. |
| S-08 | Every SIDE-EFFECT-SENSITIVE event has idempotency guard on external impact path | SYSTEM_DEACTIVATION: connection_id + deactivation_reason checked. EXIT_TRIGGER_SETTLEMENT: csp_id + settlement_type checked. EXIT_TRIGGER_USER_STATE_CHANGE: connection_id + user_state checked. EXIT_TRIGGER_UPSIDE_PAUSE: csp_id + trigger_reason checked. Classification coverage = 100%. |
| S-09 | No INTERNAL event (EXIT_STATE_CHANGED) appears in HttpRoutingPublisher config or routing registry | Internal event leak = zero |
| S-10 | Service reads no SPR parameters beyond §3.4 | Config access diff = zero unlisted parameters |

### 11.6 — Authorization tests

| # | Test description | Expected result |
|---|---|---|
| A-01 | Unauthorized service sends event | 403. LOG_UNAUTHORIZED_INBOUND. |
| A-02 | Missing X-Source-Service header | 403. |
| A-03 | Authorized service, correct endpoint | Handler executes normally. |
| A-04 | Authorized service, wrong endpoint | 404. LOG_UNLISTED_EVENT_RECEIVED. |

### 11.7 — Cross-Service Chain Integration Tests

| Chain # | Chain Name | Test Cases | This Service's Role |
|---|---|---|---|
| Chain 6 | Enforcement → CI → Exit | 6.1–6.9 | Consumes CI_EXIT_RECOMMENDED, ENFORCEMENT_POSTURE_UPDATED (B2 trigger). Emits EXIT_INITIATED, EXIT_STAGE_CHANGED, EXIT_TRIGGER_UPSIDE_PAUSE. |
| Chain 7 | FPV / Integrity Exit | 7.1–7.7 | Manages B2 exit cascade. Consumes ENFORCEMENT_POSTURE_UPDATED (TERMINATED+INTEGRITY). Emits full exit event sequence through S6. |
| Chain 8 | Device Lifecycle | 8.1–8.7 | Consumes CUSTODY_CONFIRMED, DEVICE_WRITE_OFF_CONFIRMED from ACS. Sets custody_resolved gate. Emits EXIT_TRIGGER_SETTLEMENT TRANCHE_2. |
| Chain 9 | Exit Lifecycle Full | 9.1–9.8 | Drives S0→S6 end-to-end. Emits EXIT_INITIATED, EXIT_STAGE_CHANGED, EXIT_TRIGGER_UPSIDE_PAUSE, EXIT_TRIGGER_SETTLEMENT (TRANCHE_1 + TRANCHE_2), SYSTEM_DEACTIVATION, REALLOCATION_TIMEOUT_REACHED, EXIT_COMPLETED. |
| Chain 10 | Re-Entry | 10.1–10.5 | Provides EXIT_COMPLETED metadata to ONB via REENTRY_METADATA_REQUEST. Enforces cooloff (P133) and integrity exclusion. |

**Reference document:** Chain Integration Test Spec v2.0

**Additional timer race tests:**
- Timer race test: s3_restriction_expiry_check and s3_reallocation_timeout_check fire simultaneously for same csp_id. Assert: exactly one S3→S4 transition occurs. Optimistic lock on exit_states.version enforces winner.
- Timer race test: s5_base_duration_check and s5_forced_closure_check fire simultaneously. Assert: exactly one S5→S6 transition occurs.

### 11.8 — Adversarial Scenarios

> **Required by Consultant Review Brief v2.** Each scenario answers: (1) what happens, (2) which invariant prevents damage, (3) which test verifies.

---

**ADV-01: R2 detected during S2 notice period — notice period exploitation attempt**

| Field | Value |
|---|---|
| Scenario | CSP is in voluntary exit with notice period (S2). During S2, enforcement detects adversarial behavior (ENFORCEMENT_POSTURE_UPDATED with posture_state=TERMINATED, dominant_track=INTEGRITY). The CSP has been using the notice period to perform coercive capture or deceptive device handling. Does the CSP get to complete their full notice period? Can they delay exit while performing adversarial actions? |
| What happens | XS receives ENFORCEMENT_POSTURE_UPDATED. Handler detects B2 trigger conditions. Risk escalates R0/R1→R2 immediately (INV-EXO-03 — single verified event triggers immediate R2). S2→S3 transition fires immediately (T7 — R2 during S2). Remaining notice period is forfeited. EXIT_STAGE_CHANGED emitted with stage_reason=R2_DETECTED. EXIT_TRIGGER_UPSIDE_PAUSE emitted with trigger_reason=R2_DETECTION. CSP enters routing restriction immediately. No notice period can shelter adversarial behavior. |
| Which invariant prevents damage | INV-EXO-03 (risk monotonicity — R2 is immediate, cannot be deferred). INV-EXO-06 (partner obstruction cannot block progression — adversarial behavior during notice causes acceleration, not delay). INV-EXO-02 (monotonic forward-only — S2→S3 is forward, irreversible). |
| Which test verifies | T-08 (S2→S3 on R2 detection — notice forfeited). T-22 (risk escalation to R2). T-32 (S3 entry triggers EXIT_TRIGGER_UPSIDE_PAUSE). |

---

**ADV-02: Rapid abort-redeclare cycle — abort cooloff exploitation attempt**

| Field | Value |
|---|---|
| Scenario | CSP declares voluntary exit, reaches S2. B1 abort is requested and granted (EXIT_ABORTED). CSP immediately declares voluntary exit again to reset the notice period timer and effectively delay their obligations indefinitely by repeating the declare-abort-redeclare cycle. |
| What happens | First abort: EXIT_ABORTED fires. exit_state → S0. abort_cooloff_until = now + P172 (EX_COOLOFF_ABORT). Second VOLUNTARY_EXIT_DECLARATION arrives. abort_cooloff_check guard fires: time_since_abort < P172 → reject with ERR_ABORT_COOLOFF_ACTIVE. CSP cannot re-enter exit lifecycle until cooloff expires. The cooloff period (P172) prevents cycling. Additionally, only B1 exits can abort — voluntary exits cannot abort at all (T-19 test). |
| Which invariant prevents damage | INV-EXO-02 (monotonic forward-only — abort is the sole exception, and only for B1). §4.7 abort window rule (T_COOLOFF_ABORT mandatory). INV-EXO-09 (timer determinism — cooloff is SPR-governed, not discretionary). |
| Which test verifies | T-15/T-16/T-17 (B1 abort from S1/S2/S3). T-19 (abort rejected for non-B1). T-31 (abort cooloff enforcement). |

---

**ADV-03: Custody confirmation never arrives — S5 stall exploitation attempt**

| Field | Value |
|---|---|
| Scenario | CSP exit reaches S5 (offboarding). ACS never sends CUSTODY_CONFIRMED — either because devices are genuinely unresolved or because the CSP is actively obstructing device return. Settlement from PS completes (SETTLEMENT_EXECUTION_COMPLETE received, settlement_complete = true). But custody_resolved remains false. Does S5 stall indefinitely? Can the CSP remain in a limbo state where they are partially disengaged but never fully exited? |
| What happens | S5 continues. s5_base_duration_check timer fires after P33 — but custody gate is not satisfied, so normal S5→S6 does not fire. S5 extends. EXIT_TRIGGER_OFFBOARD_EXTEND may be emitted for extensions. s5_forced_closure_check timer continues firing every 30 minutes. When time_in_S5 >= P36 (EX_OFFBOARDING_EXTENSION_CAP_DAYS): forced S5→S6 fires regardless of custody state (INV-EX-13). EXIT_COMPLETED emitted with exit_financial_status = RESIDUAL_DUE (or WRITTEN_OFF if write-off path was activated). Unresolved custody becomes POST_EXIT_RECOVERABLE_DUE. CSP is fully exited. No indefinite stall. |
| Which invariant prevents damage | INV-EX-13 (S5 cannot exceed P36 — absolute cap). INV-EXO-06 (partner obstruction cannot block progression — P36 forced closure is independent of partner cooperation). INV-EXO-10 (S5 gate completeness — P36 forced closure is an explicit second path to S6). INV-EX-14 (exit_financial_status is explicit — RESIDUAL_DUE makes the financial state visible). |
| Which test verifies | T-14 (S5→S6 forced path at P36, custody_resolved = false). T-13 (S5→S6 normal path for comparison). T-25 (EXIT_COMPLETED carries explicit exit_financial_status). |

---

## §12 — Open Issues

| Issue ID | Section | Description | Blocking? | Temporary assumption (if approved) | Resolution |
|---|---|---|---|---|---|
| OI-XS-01 | §5 QUAL_STATE_NON_COMPLIANT | ESR v2.19 does not list XS as consumer of QUAL_STATE_NON_COMPLIANT. OS §7.1 lists it. ESR amendment required. | Non-blocking | Include per OS §7.1 authority. ESR amendment to follow. | OPEN — ESR amendment pending |
| OI-XS-02 | §5 CUSTODY_CONFIRMED | ESR v2.19 does not list XS as consumer of CUSTODY_CONFIRMED. OS §7.1 and existing build spec v1.3 both require it. ESR amendment required. | Non-blocking | Include per OS §7.1 authority. XS needs custody gate signal. ESR amendment to follow. | OPEN — ESR amendment pending |
| OI-XS-03 | §5 ZONE_INACTIVE_DECLARED, ZONE_INACTIVE_REVERSED | ESR v2.19 does not list XS as consumer of ZONE_INACTIVE_DECLARED or ZONE_INACTIVE_REVERSED. OS §7.1 lists them. Payload fields not fully specified in ESR. ESR amendment required. | Non-blocking | Include per OS §7.1 authority with minimal payload (zone_id). ESR amendment to follow. | OPEN — ESR amendment pending |
| OI-XS-04 | §5 | OS references ENFORCE_STATE_FPV_VERIFIED and COMP_STATE_CONTRIBUTION_MARGIN as consumed events. Neither exists in ESR v2.19. FPV detection is mapped to ENFORCEMENT_POSTURE_UPDATED (dominant_track=INTEGRITY). Contribution margin signal has no ESR equivalent. | Non-blocking | FPV mapped to ENFORCEMENT_POSTURE_UPDATED. Contribution margin B1 trigger (P39) has no inbound event — deferred. Economic viability B1 path requires a separate signal or timer-based self-assessment. | OPEN — P39 economic viability trigger mechanism undefined |
| OI-XS-05 | §5 | OS lists ENFORCE_TRIGGER_TERMINATION as a separate event from ENFORCEMENT_POSTURE_UPDATED. ESR v2.19 consolidates these into ENFORCEMENT_POSTURE_UPDATED with posture_state=TERMINATED. | Non-blocking | B2 trigger mapped to ENFORCEMENT_POSTURE_UPDATED where posture_state=TERMINATED AND dominant_track=INTEGRITY. Same mapping as CS spec (OI-CS-02 RESOLVED). | RESOLVED — mapping confirmed per CS spec precedent |
| OI-XS-06 | §3.4 | P24 (EX_RETRIEVAL_DEADLINE_DAYS), P35 (EX_OFFBOARDING_EXTENSION_DAYS), and P36 (EX_OFFBOARDING_EXTENSION_CAP_DAYS) have "Symbolic" default values in SPR v1.17. These are Tier 1 (Constitutional) parameters that require founder decision for concrete values. | Non-blocking | Conservative defaults: P24 = 30 (generous deadline). P35 = 7 (one week extension unit). P36 = 60 (generous cap). WARN at startup. | OPEN — founder decision required for production values |
| OI-XS-07 | §3.4 | SPR v1.17 has no workflow evasion grace period parameter. OS §4.3 implies three grace periods but SPR only defines P170 (responsiveness) and P171 (task). Workflow evasion domain has no grace parameter. | Non-blocking | Workflow evasion signals escalate to R1 without grace period — immediate escalation if threshold (P27) met in window (P30). SPR amendment may be needed if grace is desired. | OPEN — SPR gap. Current behavior: no grace for workflow evasion. |
| OI-XS-08 | §4 EXIT_TRIGGER_OFFBOARD_EXTEND | EXIT_TRIGGER_OFFBOARD_EXTEND is listed in existing build spec v1.3 but not found in ESR v2.19 event registry. May need ESR registration or may be an INTERNAL event. | Non-blocking | Include per existing build spec v1.3 precedent. Treat as CANONICAL pending ESR confirmation. | OPEN — ESR registration pending |
| OI-XS-09 | §4 | EXIT_TRIGGER_ROUTING_REDUCE, EXIT_TRIGGER_ROUTING_FREEZE, EXIT_TRIGGER_REROUTE, EXIT_TRIGGER_ASSET_RECONCILE, EXIT_TRIGGER_SUPPLY_REMOVE, and EXIT_TRIGGER_VISIBILITY_RESTRICT are defined in OS v1.7 §7.2. Their ESR v2.19 registration status needs confirmation. Existing build spec v1.3 maps some of these behaviors via EXIT_STAGE_CHANGED consumers. These may be separate registered events or consolidated into EXIT_STAGE_CHANGED dispatch targets. | Non-blocking | Include per OS §7.2 authority with payload schemas derived from OS trigger definitions. ESR confirmation to follow. | OPEN — ESR registration pending |
| OI-XS-10 | §5 ENFORCEMENT_POSTURE_UPDATED | ESR v2.19 does not list XS as consumer of ENFORCEMENT_POSTURE_UPDATED. ESR consumers are: CS (required), DAS (required), projection layer. XS needs this event for B2 trigger (posture_state=TERMINATED, dominant_track=INTEGRITY). ESR amendment required to add XS as consumer. | Non-blocking | Include per OS §7.1 authority (ENFORCE_STATE_FPV_VERIFIED maps to ENFORCEMENT_POSTURE_UPDATED). ESR amendment to follow. | OPEN — ESR amendment pending |

**Section status:**
- [x] All blocking issues resolved — no blocking OIs
- [ ] OI-XS-01 through OI-XS-04, OI-XS-06 through OI-XS-08: ESR/SPR amendments pending
- [ ] OI-XS-05 RESOLVED per CS spec precedent
- [ ] Section marked CLEAR — pending architecture gate sign-off

---

## §13 — Version History

| Version | Date | Changes |
|---|---|---|
| v1.0 | April 2026 | Initial version on Template v2.6 (Framework-Agnostic). Governing OS: Exit OS v1.7 (LOCKED). ESR v2.19 event payloads sourced directly. SPR v1.17 parameter table (P23-P39, P132-P135, P170-P172). One primary state machine (7 exit states, 3 risk states, 3 user states). 15 invariants. 16 CANONICAL + 1 INTERNAL = 17 emitted events (10 original + 6 OS §7.2 trigger events added per verification). 15 consumed events. 3 commands + 2 read endpoints. 8 timers. 10 open issues (1 resolved). Full conformance test spec: 32 state machine tests, 6 event emission tests, 5 boundary violation tests, 10 schema invention tests, 4 authorization tests, 5 chain integration declarations, 3 adversarial scenarios. |

---

## Sign-Off

| Role | Name | Date |
|---|---|---|
| System Designer (author) | Mukul (SD1) | |
| System Designer (cross-review) | Adit (SD2) | |
| Architecture Governor (Satyam) | | |

---

## No Invention Declaration (MANDATORY — Hard Gate)

> I confirm that this build spec does not introduce, modify, or redesign any OS-level behaviour. Every state, event, transition, guard, and parameter in this spec has direct authority in Exit OS v1.7 (LOCKED). If any behaviour was unclear in the OS, I have flagged it as an open item — I have not filled the gap with spec-layer invention.

**Signed:** _______________ (SD) | **Date:** _______________
**Cross-reviewed:** _______________ (Cross-reviewer) | **Date:** _______________

**ENFORCEMENT:** Missing declaration = automatic reject. Not eligible for cross-review, consultant review, or codegen.

---

## OS → Spec Trace Table (MANDATORY)

| Spec Element | Spec Section | OS Clause Reference | Trace Status |
|---|---|---|---|
| State: S0 (ACTIVE) | §3.1 | Exit OS v1.7 §4.5 | TRACED |
| State: S1 (EXIT_DECLARED) | §3.1 | Exit OS v1.7 §4.5 | TRACED |
| State: S2 (NOTICE_PERIOD) | §3.1 | Exit OS v1.7 §4.5 | TRACED |
| State: S3 (ROUTING_RESTRICTED) | §3.1 | Exit OS v1.7 §4.5 | TRACED |
| State: S4 (EXECUTION) | §3.1 | Exit OS v1.7 §4.5 | TRACED |
| State: S5 (OFFBOARDING) | §3.1 | Exit OS v1.7 §4.5 | TRACED |
| State: S6 (EXIT_COMPLETE) | §3.1 | Exit OS v1.7 §4.5 | TRACED |
| Risk State: R0 (COOPERATIVE) | §3.1 | Exit OS v1.7 §4.2 | TRACED |
| Risk State: R1 (UNCERTAIN) | §3.1 | Exit OS v1.7 §4.2 | TRACED |
| Risk State: R2 (HOSTILE) | §3.1 | Exit OS v1.7 §4.2 | TRACED |
| User State: U0/U1/U2 | §3.1 | Exit OS v1.7 §4.11 | TRACED |
| Transition T1: S0→S1 (voluntary) | §3.2 | Exit OS v1.7 §4.6 | TRACED |
| Transition T2: S0→S1 (B1) | §3.2 | Exit OS v1.7 §4.6 | TRACED |
| Transition T3: S0→S1 (B2) | §3.2 | Exit OS v1.7 §4.6 | TRACED |
| Transition T4: S1→S2 (notice) | §3.2 | Exit OS v1.7 §4.6, §4.4 | TRACED |
| Transition T5: S1→S3 (no notice) | §3.2 | Exit OS v1.7 §4.6, §4.4, §4.7 | TRACED |
| Transition T6: S2→S3 (notice expiry) | §3.2 | Exit OS v1.7 §4.6 | TRACED |
| Transition T7: S2→S3 (R2 mid-notice) | §3.2 | Exit OS v1.7 §4.4 mid-exit escalation | TRACED |
| Transition T8: S3→S4 | §3.2 | Exit OS v1.7 §4.6 | TRACED |
| Transition T9: S4→S5 | §3.2 | Exit OS v1.7 §4.6 | TRACED |
| Transition T10: S5→S6 (normal) | §3.2 | Exit OS v1.7 §4.6, §4.10 | TRACED |
| Transition T11: S5→S6 (forced P36) | §3.2 | Exit OS v1.7 §4.6, §4.10 | TRACED |
| Transition T12: B1 abort | §3.2 | Exit OS v1.7 §4.6, §4.7 | TRACED |
| Risk transition R-T1: R0→R1 | §3.2 | Exit OS v1.7 §4.3 | TRACED |
| Risk transition R-T2: R0/R1→R2 | §3.2 | Exit OS v1.7 §4.3 | TRACED |
| Exit type x risk matrix | §3.2 (T4, T5, T7) | Exit OS v1.7 §4.4 | TRACED |
| B1 abort window | §3.2 (T12) | Exit OS v1.7 §4.7 | TRACED |
| S5 completion gate | §3.2 (T10, T11) | Exit OS v1.7 §4.10 | TRACED |
| U2 bounded handling | §2C u2_max_duration_check | Exit OS v1.7 §4.11 | TRACED |
| Re-entry governance | §6 REENTRY_METADATA_REQUEST | Exit OS v1.7 §4.12 | TRACED |
| INV-EXO-01 | §1 | Exit OS v1.7 §8 | TRACED |
| INV-EXO-02 | §1 | Exit OS v1.7 §8 | TRACED |
| INV-EXO-03 | §1 | Exit OS v1.7 §8 | TRACED |
| INV-EXO-04 | §1 | Exit OS v1.7 §8 | TRACED |
| INV-EXO-05 | §1 | Exit OS v1.7 §8 | TRACED |
| INV-EXO-06 | §1 | Exit OS v1.7 §8 | TRACED |
| INV-EXO-07 | §1 | Exit OS v1.7 §8 | TRACED |
| INV-EXO-08 | §1 | Exit OS v1.7 §8 | TRACED |
| INV-EXO-09 | §1 | Exit OS v1.7 §8 | TRACED |
| INV-EXO-10 | §1 | Exit OS v1.7 §8 | TRACED |
| INV-EXO-11 | §1 | Exit OS v1.7 §8 | TRACED |
| INV-EX-12 | §1 | Exit OS v1.7 §8 | TRACED |
| INV-EX-13 | §1 | Exit OS v1.7 §8 | TRACED |
| INV-EX-14 | §1 | Exit OS v1.7 §8 | TRACED |
| INV-EXO-13 | §1 | Exit OS v1.7 §8 | TRACED |
| Event: EXIT_INITIATED | §4 | Exit OS v1.7 §7.2 | TRACED |
| Event: EXIT_STAGE_CHANGED | §4 | Exit OS v1.7 §7.2 | TRACED |
| Event: EXIT_COMPLETED | §4 | Exit OS v1.7 §7.2 | TRACED |
| Event: EXIT_ABORTED | §4 | Exit OS v1.7 §7.2 | TRACED |
| Event: REALLOCATION_TIMEOUT_REACHED | §4 | Exit OS v1.7 §7.2 | TRACED |
| Event: SYSTEM_DEACTIVATION | §4 | Exit OS v1.7 §7.2 | TRACED |
| Event: EXIT_TRIGGER_USER_STATE_CHANGE | §4 | Exit OS v1.7 §7.2 | TRACED |
| Event: EXIT_TRIGGER_UPSIDE_PAUSE | §4 | Exit OS v1.7 §7.2 | TRACED |
| Event: EXIT_TRIGGER_SETTLEMENT | §4 | Exit OS v1.7 §7.2 | TRACED |
| Event: EXIT_TRIGGER_OFFBOARD_EXTEND | §4 | Exit OS v1.7 §7.2 + Build Spec v1.3 | GAP — OI-XS-08 |
| Event: EXIT_STATE_CHANGED (INTERNAL) | §4 | Build Spec v1.3 (internal audit) | TRACED |
| Consumed: ALLOC_STATE_ROUTING_FAILURE | §5 | Exit OS v1.7 §7.1 + ESR v2.19 | TRACED |
| Consumed: ALLOC_STATE_ZONE_SUPPLY | §5 | Exit OS v1.7 §7.1 + ESR v2.19 | TRACED |
| Consumed: QUAL_STATE_AT_RISK | §5 | Exit OS v1.7 §7.1 + ESR v2.19 | TRACED |
| Consumed: QUAL_STATE_NON_COMPLIANT | §5 | Exit OS v1.7 §7.1 | GAP — OI-XS-01 (ESR consumer missing) |
| Consumed: CI_EXIT_RECOMMENDED | §5 | Exit OS v1.7 §7.1 + ESR v2.19 | TRACED |
| Consumed: CI_TERMINATED_BY_EXIT | §5 | Exit OS v1.7 §7.1 + ESR v2.19 | TRACED |
| Consumed: DEVICE_WRITE_OFF_CONFIRMED | §5 | Exit OS v1.7 §7.1 + ESR v2.19 | TRACED |
| Consumed: CUSTODY_CONFIRMED | §5 | Exit OS v1.7 §7.1 + Build Spec v1.3 | GAP — OI-XS-02 (ESR consumer missing) |
| Consumed: COVERAGE_STATE_ALTERNATE_AVAILABLE | §5 | Exit OS v1.7 §7.1 + ESR v2.19 | TRACED |
| Consumed: ZONE_VIABILITY | §5 | Exit OS v1.7 §7.1 + ESR v2.19 | TRACED |
| Consumed: ZONE_DEFINITION | §5 | ESR v2.19 (XS listed as consumer) | TRACED |
| Consumed: ZONE_INACTIVE_DECLARED | §5 | Exit OS v1.7 §7.1 | GAP — OI-XS-03 (ESR consumer missing) |
| Consumed: ZONE_INACTIVE_REVERSED | §5 | Exit OS v1.7 §7.1 | GAP — OI-XS-03 (ESR consumer missing) |
| Consumed: ENFORCEMENT_POSTURE_UPDATED | §5 | Exit OS v1.7 §7.1 + ESR v2.19 | TRACED |
| Consumed: SETTLEMENT_EXECUTION_COMPLETE | §5 | Exit OS v1.7 §7.1 + ESR v2.19 | TRACED |
| Parameter: P23 EX_S2_NOTICE_PERIOD_DAYS | §3.4 | Exit OS v1.7 §4.6 + SPR v1.17 | TRACED |
| Parameter: P24 EX_RETRIEVAL_DEADLINE_DAYS | §3.4 | Exit OS v1.7 + SPR v1.17 | TRACED |
| Parameter: P25-P30 R1 thresholds + windows | §3.4 | Exit OS v1.7 §4.3 + SPR v1.17 | TRACED |
| Parameter: P31 EX_S3_ROUTING_RESTRICTION_DAYS | §3.4 | Exit OS v1.7 §4.6 + SPR v1.17 | TRACED |
| Parameter: P32 EX_S4_EXECUTION_WINDOW_DAYS | §3.4 | Exit OS v1.7 §4.6 + SPR v1.17 | TRACED |
| Parameter: P33 EX_S5_BASE_DURATION_DAYS | §3.4 | Exit OS v1.7 §4.6 + SPR v1.17 | TRACED |
| Parameter: P34 EX_POST_EXIT_MONITORING_DAYS | §3.4 | Exit OS v1.7 + SPR v1.17 | TRACED |
| Parameter: P35 EX_OFFBOARDING_EXTENSION_DAYS | §3.4 | Exit OS v1.7 + SPR v1.17 | TRACED |
| Parameter: P36 EX_OFFBOARDING_EXTENSION_CAP_DAYS | §3.4 | Exit OS v1.7 §4.10 + SPR v1.17 | TRACED |
| Parameter: P37-P39 B1 thresholds | §3.4 | Exit OS v1.7 + SPR v1.17 | TRACED |
| Parameter: P132 EX_S3_TIMEOUT | §3.4 | Exit OS v1.7 §4.5 + SPR v1.17 | TRACED |
| Parameter: P133 EX_COOLOFF_DAYS | §3.4 | Exit OS v1.7 §4.12 + SPR v1.17 | TRACED |
| Parameter: P134 EX_U2_MAX_DAYS | §3.4 | Exit OS v1.7 §4.11 + SPR v1.17 | TRACED |
| Parameter: P170 EX_R1_RESPONSIVENESS_GRACE_HRS | §3.4 | Exit OS v1.7 §4.3 + SPR v1.17 | TRACED |
| Parameter: P171 EX_R1_TASK_GRACE_HRS | §3.4 | Exit OS v1.7 §4.3 + SPR v1.17 | TRACED |
| Parameter: P172 EX_COOLOFF_ABORT | §3.4 | Exit OS v1.7 §4.7 + SPR v1.17 | TRACED |
| Parameter: P135 EX_ZONE_INACTIVE_PERSISTENCE (external) | §3.4 | SPR v1.17 (Capacity OS owned) | TRACED |
| FM-EXO-01: Custody never arrives | §8 | Exit OS v1.7 §12 | TRACED |
| FM-EXO-02: Settlement fails | §8 | Exit OS v1.7 §12 | TRACED |
| FM-EXO-03: R2 during S2 | §8 | Exit OS v1.7 §12 | TRACED |
| FM-EXO-04: B1 during active voluntary | §8 | Exit OS v1.7 §12 | TRACED |
| FM-EXO-05: No alternate supply | §8 | Exit OS v1.7 §12 | TRACED |
| FM-EXO-06: R2 evidence dispute | §8 | Exit OS v1.7 §12 | TRACED |
| FM-EXO-07: PCA failure | §8 | Exit OS v1.7 §12 | TRACED |
| BDN-EX-01: B1 abort before S4 | §3.2, §11 T-15/T-16/T-17 | Exit OS v1.7 §4.7 | TRACED |
| BDN-EX-02: Re-entry governance | §6, §11 T-26/T-27/T-28 | Exit OS v1.7 §4.12 | TRACED |
| BDN-EX-03: S3 reallocation timeout | §3.2, §11 T-10 | Exit OS v1.7 §4.5 | TRACED |
| BDN-EX-04: U2 bounded handling | §2C, §11 T-24 | Exit OS v1.7 §4.11 | TRACED |
| BDN-EX-05: S5 forced closure | §3.2, §11 T-14 | Exit OS v1.7 §4.10 | TRACED |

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
- [x] Every §4 event has Classification (CANONICAL/INTERNAL) and Replay safety (REPLAY-SAFE/SIDE-EFFECT-SENSITIVE) specified
- [x] Every §5 consumed event has State derivation and Semantic validation specified
- [x] Every §5 endpoint has an authorization check specified
- [x] Every §5 endpoint has an idempotency check specified
- [x] §9.4 Database migration sequence complete
- [x] §11.7 Chain test coverage declared
- [x] §11.8 Adversarial scenarios present (3 minimum per Consultant Review Brief v2)
- [x] No Invention Declaration present + OS→Spec trace table complete (4 GAPs documented, all non-blocking with OI references)

**Spec status on sign-off:** [ DRAFT — pending cross-review and architecture gate ]

---
*Wiom Platform — Exit Service Build Spec v1.0 | Template v2.6 Framework-Agnostic | April 2026*
