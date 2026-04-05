# Service Build Spec — Connection Lifecycle Service (CLS)
**Version:** v1.6
**Status:** MIGRATED — execution-layer update from v1.5 (namastack-outbox v2.1)
**Template Version:** v2.5

---

## Cover — Version Traceability

| Field | Value |
|---|---|
| Service name | Connection Lifecycle Service (CLS) |
| OS document + version | Connection Lifecycle OS v1.3 (LOCKED) |
| Backend Architecture version | Backend Architecture v2.1 |
| Scaffold version | Scaffold v2.16 (LOCKED) |
| ESR version | ESR v2.19 (LOCKED) |
| CEF version | CEF v2.0 |
| SPR version | SPR v1.17 (LOCKED) |
| Wave | Wave 2 |
| Kubernetes name | `connection-svc` |
| System designer | SD1 (Claude) + Mukul (cross-review merge) |
| Open issue IDs referenced | NONE |
| Approved by (architecture gate) | Satyam — pending |

> **BUILD SEQUENCING:** CLS has no upstream service dependency for build. RV (Recharge Validator) and DAS are event sources but their ESR contracts are locked. CLS can start immediately.

> **AGENT RULE:** This spec is the sole behavioral input to code generation for this service. Execution patterns come from CEF v2.0. Codegen discipline comes from CLAUDE.md v2.0. If this spec is incomplete, the agent must stop and flag — not invent behavior to fill the gap.

---

## §0 — Single Responsibility Statement

**This service is responsible for:**

The canonical lifecycle state of every connection object in the Wiom platform. CLS owns the connection state machine (6 states, 11 transitions), processes inbound events that trigger state transitions, emits outbound signals on every transition, enforces idempotency and source authority rules, and maintains an append-only event history per connection. The connection object is the atomic economic unit of the system — all downstream OSes (Quality, Enforcement, Compensation, Capacity, Exit, D&A) consume connection state truth from CLS.

**This service is NOT responsible for:**

- Routing or allocating connections (DAS)
- Evaluating service quality (QS)
- Calculating compensation (CS)
- Managing devices (ACS)
- Defining zones or capacity (CCS)
- Managing exit flows (XS)
- Governing customer behavior, CRM workflows, funnel logic, or messaging
- Scheduling technicians or installations
- Customer recharge entitlement (CAES/CAEO — separate domain)
- Enforcement posture or CSP-level restrictions (ES domain — Enforcement acts through Exit OS chain, never directly into CLS)
- Exit orchestration (XS domain — CLS receives per-connection SYSTEM_DEACTIVATION from XS)

> **AGENT RULE:** The paragraph above is the bounding box for this service. The agent must not implement behavior outside this description. If a scenario requires behavior outside this description, flag it — do not expand scope.

> **CEF Implementation:** This service implements the Common Engineering Framework v2.0 for: §1 Ordering (YES), §2 Precedence (YES), §3 Replay (YES), §4 Dup Handling (YES), §5 Ingress (YES — commands: CONNECTION_REQUEST, USER_DEACTIVATION_REQUEST, USER_CANCELLATION, INSTALLATION_COMPLETE, INSTALLATION_FAILED via IngressController), §6 Audit (YES — add csp_id per CEF §6.3), §7 Enum (YES), §8 Naming (YES), §9 Correlation (YES). Per CEF v2.0 §11 applicability matrix.

---

## §1 — Invariant Checklist

> **AGENT RULE:** Every invariant below must be implemented as a named guard function. Invariants are not comments. Each one is a runtime check. Violation handling is not uniform — follow the exact pattern specified per invariant row.

| Invariant ID | Rule | Guard function name | Enforcement mechanism | Violation handling |
|---|---|---|---|---|
| INV-CLO-01 | Every connection has exactly ONE canonical state at any time. No dual states. | `guardSingleState()` | Checked at every state write. State field is non-nullable enum. | (A) reject locally — throw `IllegalStateException`. |
| INV-CLO-02 | Every state transition requires a system-verifiable event with conforming payload (§5 schema). | `guardEventPayload()` | Called on every inbound event before processing. Validates required fields per event type. | (A) reject locally — return 400 + LOG_PAYLOAD_INVALID. |
| INV-CLO-03 | State transitions are forward-effective only. No retroactive state change. | `guardNoRetroactive()` | State writes always use current timestamp. No UPDATE to past state_timestamp. | (A) reject locally — throw `RetroactiveStateException`. |
| INV-CLO-04 | Every state transition emits a downstream signal. No silent transitions. | `guardSignalEmission()` | `replayAwareOutbox.schedule()` call is mandatory inside every transition method. Post-commit verification: outbox_records row must exist. | (B) publish SIGNAL_EMISSION_FAILURE + alert ops. |
| INV-CLO-05 | DEACTIVATED is terminal. No transition out. | `guardTerminalState()` | Called before every state write. If current state = DEACTIVATED, reject. | (A) reject locally — return 422 + LOG_TERMINAL_STATE_VIOLATION. |
| INV-CLO-06 | No batch mutations. Every event must target a single connection_id. | `guardPerConnection()` | Validates connection_id is present and singular on every inbound event. | (A) reject locally — return 400 + LOG_BATCH_MUTATION_REJECTED. |
| INV-CLO-07 | Connection state persists through CSP reassignment. Reassignment is attribute update, not state transition. | `guardReassignmentIsAttribute()` | REASSIGNMENT_COMPLETE handler updates csp_id only. Does not call state transition method. | (A) reject locally if reassignment attempts state change. |
| INV-CLO-08 | PAUSED is generic structural state. In v1.2, only RECHARGE_EXPIRED triggers it. | `guardPauseTrigger()` | T4 handler validates event_type = RECHARGE_EXPIRED. Rejects any other pause trigger. | (A) reject locally — return 422 + LOG_INVALID_PAUSE_TRIGGER. |
| INV-CLO-09 | Resume requires explicit event satisfying gate conditions for recorded pause_reason. No auto-resume. | `guardResumeEvent()` | T5 handler validates RECHARGE_CONFIRMED + connection is PAUSED. No timer-based resume. | (A) reject locally — return 422 + LOG_INVALID_RESUME. |
| INV-CLO-10 | Duplicate events (same event_id) are logged and discarded. No state change. No duplicate signals. | `guardIdempotency()` | processed_events table check before any state write. Key: (event_id, partition_key) where partition_key = connection_id. | Return 200 + LOG_DUPLICATE_EVENT_DISCARDED. |
| INV-CLO-11 | Every connection object carries connection_id, customer_id, csp_id, zone_id, current_state, state_timestamp, pause_reason, and full event history. | `guardCompleteness()` | JPA entity validation. Non-null constraints on required fields. | (A) reject locally — throw ConstraintViolationException. |
| INV-CLO-12 | CL OS does not evaluate business logic, commercial viability, or behavioral prediction. | Structural — no business logic methods exist in domain layer. | Code review gate (§11.5 S-01 through S-06). | Flag during review. |
| INV-CLO-13 | Event history is append-only. Cannot be mutated, overwritten, or deleted. | `guardAppendOnly()` | connection_audit_log table has no UPDATE or DELETE grants. Flyway migration enforces. INSERT only. Database trigger enforces immutability. | Infrastructure — DB permission denied on attempt. If audit write fails, entire transaction rolls back. |
| INV-CLO-14 | No backward-incompatible schema changes without version bump. | Structural — ESR governs. | Build-time schema validation (§11.5 S-02). | Flag during review. |
| INV-CLO-15 | ONE RECHARGE_CONFIRMED per connection per 30-day window. Triple gate enforcement at RECHARGE_VALIDATOR, not CLS. CLS trusts RV's idempotency. | `guardRechargeWindow()` (defensive) | CLS defensively checks: if connection is ACTIVE and RECHARGE_CONFIRMED arrives, drop + log (already resumed). | Return 200 + LOG_DUPLICATE_RECHARGE_DISCARDED. |

---

## §2 — Boundary Prohibitions

> **AGENT RULE:** Every item below is a hard constraint. If generating code that would violate any prohibition, stop and flag. Do not find a workaround.

| This service must NEVER: | Architectural reason |
|---|---|
| Read directly from another service's database | RDS security group isolation. Each service owns dedicated PostgreSQL. |
| Make direct RestClient / HTTP calls bypassing HttpRoutingPublisher | All cross-service dispatch via HttpRoutingPublisher for routing registry + Permit.io. |
| Emit an event it does not own per ESR Event Authority Registry | Event authority is fixed per ESR v2.19. |
| Call replayAwareOutbox.schedule() outside of a @Transactional method | namastack-outbox transactional capture guarantee. All event scheduling must be within @Transactional. Use replayAwareOutbox.schedule() — never raw Outbox or ApplicationEventPublisher. |
| Write to another service's state store | Domain ownership is absolute. |
| Consume CUSTOMER_RECHARGE_CONFIRMED or CUSTOMER_RECHARGE_EXPIRED | Customer recharge is CAEO domain (INV-CAEO-02, BDN-SYSTEM-01). CLS consumes only unprefixed CSP recharge events. |
| Directly mutate quality, compensation, or enforcement state | CLS emits signals. Downstream OSes consume. No direct writes. |
| Accept SYSTEM_DEACTIVATION from execution surfaces or Enforcement OS | Only Exit OS and internal timeout engine may emit SYSTEM_DEACTIVATION (Source Authority Matrix). |
| Directly set connection state without processing an event | INV-CLO-02. Every state transition must be triggered by a system-verifiable event. No admin endpoints, no manual overrides, no direct state manipulation. |
| Evaluate business logic, scoring, or behavioral prediction | INV-CLO-12. CLS is a state machine, not a decision engine. |
| Inject or call raw Outbox or ApplicationEventPublisher directly | All event scheduling must use ReplayAwareOutbox.schedule(). Direct Outbox injection bypasses replay suppression (CLAUDE.md Rule 9). |

---

## §2B — Dependency Declaration

**This service is allowed to depend on:**

| Dependency | Type | Purpose |
|---|---|---|
| ReplayAwareOutbox (CEF v2.0 §3) | Infrastructure | Schedule domain events within @Transactional. namastack-outbox persists to outbox_records in same transaction. ReplayAwareOutbox wraps raw Outbox to enforce replay suppression. Business code calls replayAwareOutbox.schedule() — never raw Outbox. |
| HttpRoutingPublisher (shared library) | Infrastructure | Cross-service event dispatch after commit. Triggered by namastack-outbox @OutboxEventHandler. Reads routing rules from Redis registry. Validates payload via Glue Schema Registry. Checks Permit.io authorization. Business code does not call this directly. |
| ServiceAuthorizationFilter (shared library) | Infrastructure | Inbound request authorization via Permit.io PDP. Every incoming HTTP request from another service is verified against Permit.io PDP before the controller handles it. X-Source-Service = logging/MDC metadata only, NOT authorization. |
| CorrelationFilter (CEF v2.0 §9) | Infrastructure | Populates MDC from inbound HTTP headers: X-Correlation-Id → MDC "correlationId", X-Causation-Event-Id → MDC "causationEventId", X-Source-Service → MDC "actor". Mandatory on every service. |
| WiomOutboxContextProvider (CEF v2.0 §9) | Infrastructure | Bridges MDC across namastack-outbox async boundary. Captures correlationId/causationEventId/actor from MDC at replayAwareOutbox.schedule() time, restores them when @OutboxEventHandler fires on polling thread. Without this, all outbound event headers are null. |
| Own PostgreSQL instance | Infrastructure | State store (`connections` table), `connection_audit_log` table, `outbox_records` table (namastack-managed), `processed_events` table. |
| Redis routing registry (read-only) | Infrastructure | HttpRoutingPublisher reads routing rules. This service does not write to Redis. |
| AWS Glue Schema Registry | Infrastructure | Payload validation at dispatch. HttpRoutingPublisher validates event payloads at runtime before dispatch. Validation is automatic — business code does not call Glue directly. |
| Permit.io PDP (local sidecar) | Infrastructure | Authorization checks. Sub-millisecond authorization checks against local PDP. No external network call on hot path. |
| Spring @Scheduled | Infrastructure | Timer-based events: P74 (install timeout), P75 (request expiry), P76 (pause max), P77 (deactivation timeout). Scheduled jobs scan eligible entities and emit timeout events via replayAwareOutbox.schedule() inside @Transactional. |

**This service must NOT depend on:**

| Prohibited dependency | Reason |
|---|---|
| Other service PostgreSQL instances | RDS security group prohibition. |
| RestClient / WebClient directly | Must go via HttpRoutingPublisher. |
| Kafka / EventBridge / any message bus | Architecture eliminated. namastack-outbox + HTTP routing. |
| CUSTOMER_RECHARGE_VALIDATOR or CAES | CLS consumes only CSP recharge events. Customer recharge is a separate domain. |
| Quality OS, Compensation OS, or any downstream service's data | CLS emits events; downstream services consume them. No reverse reads. |
| Spring ApplicationEventPublisher | Prohibited. All event emission via ReplayAwareOutbox.schedule(). ApplicationEventPublisher bypasses outbox_records and replay suppression. |
| Raw Outbox (namastack) | Prohibited in business code. Only ReplayAwareOutbox is permitted. Direct Outbox injection bypasses replay suppression (CEF v2.0 §3, CLAUDE.md Rule 9). |

> **AGENT RULE:** If the generated code introduces a dependency not in the allowed list above, stop and flag. Do not resolve missing data by reaching outside the allowed dependency boundary.

---

## §2C — Approved Inputs

> **AGENT RULE:** This service may ONLY be triggered by inputs listed below. No background jobs, no polling loops, no timers, no internal schedulers unless explicitly listed. If a scenario seems to require an unlisted input type, flag it.

| Input type | Specific input | Source / endpoint | Notes |
|---|---|---|---|
| HTTP command (external) | CONNECTION_REQUEST | Customer App via API Gateway -> POST /connections | JWT/OAuth. Creates new connection. |
| HTTP command (external) | USER_DEACTIVATION_REQUEST | Customer App via API Gateway -> POST /connections/{id}/deactivate | JWT/OAuth. |
| HTTP command (external) | USER_CANCELLATION | Customer App via API Gateway -> POST /connections/{id}/cancel | JWT/OAuth. REQUESTED state only. |
| HTTP command (external) | INSTALLATION_COMPLETE | CSP App via API Gateway -> POST /connections/{id}/install-complete | JWT/OAuth. CSP reports installation complete with verification evidence. |
| HTTP command (external) | INSTALLATION_FAILED | CSP App via API Gateway -> POST /connections/{id}/install-failed | JWT/OAuth. |
| HTTP event dispatch (internal) | ALLOCATION_ACCEPTED | DAS -> POST /connections/allocation-accepted | ServiceAuthorizationFilter verifies caller = allocation-svc via Permit.io PDP. |
| HTTP event dispatch (internal) | REASSIGNMENT_COMPLETE | DAS -> POST /connections/reassignment-complete | ServiceAuthorizationFilter verifies caller = allocation-svc via Permit.io PDP. |
| HTTP event dispatch (internal) | RECHARGE_EXPIRED | RV -> POST /connections/recharge-expired | ServiceAuthorizationFilter verifies caller = recharge-validator-svc via Permit.io PDP. |
| HTTP event dispatch (internal) | RECHARGE_CONFIRMED | RV -> POST /connections/recharge-confirmed | ServiceAuthorizationFilter verifies caller = recharge-validator-svc via Permit.io PDP. |
| HTTP event dispatch (internal) | SYSTEM_DEACTIVATION | XS -> POST /connections/system-deactivation | ServiceAuthorizationFilter verifies caller = exit-svc via Permit.io PDP. Source authority matrix enforced. |
| HTTP event dispatch (internal) | EXIT_TRIGGER_USER_STATE_CHANGE | XS -> POST /connections/exit-trigger-user-state-change | ServiceAuthorizationFilter verifies caller = exit-svc via Permit.io PDP. |
| Timer | request_expiry_check | Internal scheduler | Fires REQUEST_EXPIRED for eligible connections. |
| Timer | install_timeout_check | Internal scheduler | Fires INSTALLATION_FAILED (TIMEOUT_P74) for eligible connections. |
| Timer | pause_duration_check | Internal scheduler | Fires PAUSE_DURATION_EXCEEDED for eligible connections. |
| Timer | deactivation_timeout_check | Internal scheduler | Fires DEACTIVATION_COMPLETE for eligible connections. |
| HTTP read (external) | CSP_ACTIVE_CONNECTIONS_READ | CSP App / Ops via API Gateway -> GET /connections/csp/{csp_id}/active | JWT/OAuth. Read-only. No state mutation. |
| HTTP read (external) | CSP_CONNECTION_SUMMARY_READ | CSP App / Ops via API Gateway -> GET /connections/csp/{csp_id}/summary | JWT/OAuth. Read-only. No state mutation. |
| HTTP read (external) | CONNECTION_STATUS_READ | CSP App / Customer App / Ops via API Gateway -> GET /connections/{connection_id}/status | JWT/OAuth. Read-only. No state mutation. |
| HTTP read (external) | CONNECTION_HISTORY_READ | Ops via API Gateway -> GET /connections/{connection_id}/history | JWT/OAuth. Read-only. No state mutation. |
| namastack-outbox retry | Re-dispatches incomplete events from outbox_records | namastack-outbox automatic polling | Idempotency via processed_events. |

**Self-consumed events (internal):** The following events are emitted by CLS and consumed by CLS itself via @EventListener. They are not dispatched externally. They exist to separate the timer/scheduler concern from the state machine concern.

| Self-consumed event | Emitted by | Consumed by | Purpose |
|---|---|---|---|
| PAUSE_DURATION_EXCEEDED | CLS timer (P76) | CLS @EventListener | Triggers T7 (PAUSED -> PENDING_DEACTIVATION) |
| REQUEST_EXPIRED | CLS timer (P75) | CLS @EventListener | Triggers T9 (REQUESTED -> DEACTIVATED). Also CANONICAL — dispatched to DAS. |
| INSTALLATION_FAILED (TIMEOUT_P74) | CLS timer (P74) | CLS @EventListener | Triggers T3 (PENDING_INSTALL -> REQUESTED) |
| DEACTIVATION_COMPLETE (TIMEOUT_P77) | CLS timer (P77) | CLS @EventListener | Triggers T8 (PENDING_DEACTIVATION -> DEACTIVATED) |

**Timer / Scheduler Detail:**

> **AGENT RULE:** Timer handlers must be idempotent and safe against both duplicate firing and late firing. Guard conditions must check current entity state before emitting events — if entity has already transitioned, the timer is a no-op.

| Timer name | Trigger condition | Interval | Event emitted | Idempotency key | Guard (skip if) |
|---|---|---|---|---|---|
| request_expiry_check | Connection in REQUESTED, age > P75 | Every 5 min | REQUEST_EXPIRED | connection_id + REQUEST_EXPIRY + date(P75_deadline) | Skip if not REQUESTED (state changed since scan) |
| install_timeout_check | Connection in PENDING_INSTALL, age > P74 | Every 5 min | INSTALLATION_FAILED (reason=TIMEOUT_P74) | connection_id + INSTALL_TIMEOUT + date(P74_deadline) | Skip if not PENDING_INSTALL |
| pause_duration_check | Connection in PAUSED, age > P76 | Every 30 min | PAUSE_DURATION_EXCEEDED | connection_id + PAUSE_EXCEEDED + date(P76_deadline) | Skip if not PAUSED |
| deactivation_timeout_check | Connection in PENDING_DEACTIVATION, age > P77 | Every 30 min | DEACTIVATION_COMPLETE | connection_id + DEACTIVATION_TIMEOUT + date(P77_deadline) | Skip if not PENDING_DEACTIVATION or already DEACTIVATED |

---

## §2D — Execution Semantics (MANDATORY — CEF v2.0 Alignment)

> **This section defines HOW handlers execute under namastack-outbox. Every handler in §5 follows this lifecycle. No exceptions.**

### 2D.1 — Event Lifecycle (Consumer + Producer in One Handler)

Every §5 handler that consumes an event AND emits an event follows this exact sequence:

```
CONSUMER SIDE (inbound — before business logic):

  HTTP request arrives at EventController
    → ServiceAuthorizationFilter (Permit.io PDP verifies caller via mTLS identity)
      X-Source-Service header = logging/MDC metadata ONLY, not authorization
    → CorrelationFilter populates MDC:
      X-Correlation-Id     → MDC "correlationId"
      X-Causation-Event-Id → MDC "causationEventId"
      X-Source-Service      → MDC "actor"
    → OrderedDispatchCoordinator
      → EventOrderingBuffer (partition_key = connection_id for CLS)
        - Events held and reordered by event_timestamp ASC
        - Buffer timeout: 30s, max size: 100 per partition_key
        - Late event (event_timestamp < last_processed_timestamp):
          → processed_events = FAILED, LOG_LATE_EVENT_REJECTED
          → return HTTP 200 (NOT 4xx — namastack retries on non-200)
      → PrecedenceResolver (same-timestamp conflicts per §3.2 precedence table)
      → Idempotency check (processed_events: event_id + partition_key)
        - Duplicate → return HTTP 200, LOG_DUPLICATE_EVENT_DISCARDED
      → Guards (all §5 guard conditions checked)
        - Terminal state (DEACTIVATED) → return HTTP 200 (no-op per §5 handler rules)
        - Entity not found → return HTTP 404
        - Invalid state → return HTTP 422

HANDLER (business logic — within @Transactional):

  → State mutation (connections table)
  → Audit log write (connection_audit_log — same transaction, per CEF §6)
  → processed_events INSERT (status = PROCESSED — same transaction)
  → [IF handler emits canonical event]:
      replayAwareOutbox.schedule(event)
        → outbox_records INSERT (same transaction as state mutation)
        → event payload captured NOW with all data needed for dispatch
  → [IF handler emits INTERNAL event]:
      @EventListener (in-process only — NO outbox_records write)
  → COMMIT (all of the above atomic)

PRODUCER SIDE (outbound — after commit, different thread):

  → namastack-outbox polls outbox_records (processed_at = NULL)
  → WiomOutboxContextProvider restores MDC (correlationId, causationEventId, actor)
  → @OutboxEventHandler triggers HttpRoutingPublisher
    → Glue Schema Registry validates payload (pre-dispatch)
    → Permit.io checks outbound authorization (source → target)
    → HTTP dispatch to consumer(s) per Redis routing registry
    → Required target fails → exception → namastack retries per policy
    → Optional target fails → logged, not retried
    → All targets succeed → outbox_records.processed_at = NOW()
```

### 2D.2 — Consumer Rules (This Service Receiving Events)

| Rule | Detail | CEF Reference |
|---|---|---|
| Idempotency key | `(event_id, partition_key)` — partition_key = connection_id for ALL CLS handlers. Even events where ESR defines a different partition_key (e.g., EXIT_TRIGGER_USER_STATE_CHANGE uses csp_id at producer side), CLS re-keys to connection_id on the consumer side because CLS ordering and state mutations are per-connection. This is a deliberate consumer-side partition normalization, not a CEF violation. | CEF v2.0 §4.2 |
| Ordering | EventOrderingBuffer per partition_key. 30s buffer, 100 max per connection_id. | CEF v2.0 §1 |
| Late event handling | event_timestamp < last_processed_timestamp → FAILED in processed_events, HTTP 200 returned. NOT 4xx. namastack interprets non-200 as failure and retries. | CEF v2.0 §1.3 |
| Duplicate handling | Same (event_id, partition_key) already in processed_events → HTTP 200, LOG_DUPLICATE_EVENT_DISCARDED. No state change. | CEF v2.0 §4.3 |
| Terminal state | If current_state = DEACTIVATED → HTTP 200 (no-op). Log specific code per handler. Exception: ALLOCATION_ACCEPTED on DEACTIVATED → 200 + LOG_LATE_ALLOCATION_NOTED (per §5). | Per §5 handler guard tables |
| Auth | Permit.io PDP verifies caller identity via mTLS. X-Source-Service is MDC metadata, NOT authorization. | CEF v2.0 §5.1 |

**Partition key normalization note:** EXIT_TRIGGER_USER_STATE_CHANGE arrives with entity_scope = csp and partition_key = csp_id (it affects all connections for a CSP). CLS re-keys this event to per-connection processing: for each affected connection_id, the idempotency key is (event_id, connection_id). This is consumer-side normalization — CLS organizes all state by connection_id.

### 2D.3 — Producer Rules (This Service Emitting Events)

| Rule | Detail | CEF Reference |
|---|---|---|
| Emission mechanism | `replayAwareOutbox.schedule(event)` — never raw `Outbox` or `ApplicationEventPublisher` | CEF v2.0 §3, CLAUDE.md Rule 9 |
| outbox_records ownership | namastack-outbox owns this table. Business code must NOT read/write it directly. | CEF v2.0 §4.1 |
| Write timing | outbox_records INSERT happens within @Transactional — same commit as state mutation | CEF v2.0 Two-Sided Model |
| Dispatch timing | AFTER commit. namastack-outbox polls, triggers @OutboxEventHandler on different thread. | Architecture v2.1 §5.1 |
| Data capture rule | ALL data needed in dispatched event must be in the payload at schedule() time. No local variables, no ThreadLocal, no request scope available at dispatch time. | CEF v2.0 Two-Sided Model, CLAUDE.md Rule 10 |
| Context propagation | WiomOutboxContextProvider captures MDC (correlationId, causationEventId, actor) at schedule() time, restores at dispatch time. | CEF v2.0 §9 |
| Retry semantics | namastack-outbox retries per configured policy (exponential backoff, max 5, initial 1s, max 300s). Required target failure → event stays incomplete, retried. Optional target failure → logged only. | Architecture v2.1 §5.7 |
| Retry exhaustion | If max retries exhausted for a required target: event remains in outbox_records as permanently incomplete. Alert fires (LOG_OUTBOX_RETRY_EXHAUSTED). Ops investigates. Event is NOT silently dropped — it stays in outbox_records until manually resolved or target recovers and a manual re-trigger is issued. This is a production incident, not a normal flow. | Architecture v2.1 §12.3 |
| INTERNAL events | Emitted via @EventListener (in-process). Do NOT enter outbox_records. Do NOT go through HttpRoutingPublisher. Do NOT register in Glue. | CEF v2.0 §7 |

### 2D.4 — Replay Rules (When ReplayModeContext.isReplay() = true)

| Action | Behavior during replay | CEF Reference |
|---|---|---|
| State mutation | **YES** — replay rebuilds state | CEF v2.0 §3.3 |
| replayAwareOutbox.schedule() | **SUPPRESSED** — wrapper checks isReplay(), logs but does not write to outbox_records | CEF v2.0 §3.3 |
| @EventListener (INTERNAL) | **SUPPRESSED** — all side-effect triggers check ReplayModeContext | CEF v2.0 §3.3 |
| COMMAND events (e.g., SYSTEM_DEACTIVATION, EXIT_TRIGGER_USER_STATE_CHANGE) | **SKIP** — log as REPLAY_SKIPPED in processed_events | CEF v2.0 §3.3 |
| SYSTEM_DEACTIVATION | **SKIP + flag** — log REPLAY_REQUIRES_MANUAL_REVIEW, flag entity for ops | CEF v2.0 §3.4 |
| External side-effects (notification, SMS) | **SUPPRESSED** | CEF v2.0 §3.3 |
| Audit log write | **YES** — audit log is part of state, not a side effect | CEF v2.0 §6 |

### 2D.5 — HTTP Response Semantics (Routed Events)

| Scenario | HTTP Code | Why |
|---|---|---|
| Event processed successfully | 200 | Normal |
| Duplicate event (idempotency gate) | 200 | Inform namastack "delivery succeeded" — do not retry |
| Late event (below watermark) | 200 | Inform namastack "delivery succeeded" — intentional rejection, not failure |
| Terminal state (DEACTIVATED connection) | 200 | No-op is a valid outcome — do not retry |
| Entity not found | 404 | Real error — namastack may retry (entity may not exist yet) |
| Guard failure (wrong state for transition) | 422 | Domain error — namastack may retry (state may change) |
| Unauthorized caller (Permit.io deny) | 403 | Security error — do not retry |
| Payload validation failure | 400 | Permanent error — do not retry |
| Internal server error | 500 | Transient — namastack retries per policy |

**Critical rule:** Any scenario where the event was correctly received and intentionally rejected (duplicate, late, terminal) MUST return 200. Only scenarios where the event could not be processed due to a real error return 4xx/5xx.

### 2D.6 — Ingress Execution Lifecycle (Commands from CSP App / Customer App)

```
HTTP request arrives at IngressController
  → API Gateway JWT auth (CSP/Customer identity — NOT Permit.io)
  → X-Idempotency-Token validation (UUID v4 format — 400 if missing/invalid)
  → Rate limit check (per-CSP or per-customer — 429 if exceeded)
  → Strict input validation (untrusted — 400 on any violation)
  → Idempotency check (processed_events: idempotency_token as event_id + connection_id as partition_key)
    - Ingress idempotency maps INTO the same processed_events table using:
      event_id = idempotency_token (client-supplied UUID)
      partition_key = connection_id
    - This reuses the CEF (event_id, partition_key) model for ingress. No separate idempotency table needed.
    - Duplicate → return 200 + reconstructed response from current state
  → Convert to domain command → enter OrderedDispatchCoordinator
  → [Same handler pipeline as routed events from here]
  → On success: replayAwareOutbox.schedule(canonical_event) — mandatory
    → CANONICAL EMISSION RULE: if state changed but no outbox row = BUG
```

### 2D.7 — Async Invariant (BINDING)

> **Execution is asynchronous post-commit. No handler may assume downstream state is updated within the same request cycle.**

When a CLS handler calls `replayAwareOutbox.schedule(event)` and the transaction commits, the event is NOT yet dispatched. It is in `outbox_records` awaiting namastack polling. Downstream consumers (DAS, CS, QS, CCS) have NOT received it. Therefore:

- Do NOT read downstream service state after emitting an event and expect it to reflect the event.
- Do NOT assume a sequence like "emit CL_DEACTIVATION_INITIATED → CS receives it → CS updates settlement state → CLS reads updated settlement state" within the same handler invocation.
- All cross-service coordination is eventual. Each service reacts independently to events it receives.
- Within CLS's own transaction, state IS consistent (outbox row + connections mutation commit together). But the dispatch is async.

---

## §3 — State Model

### 3.1 — States

| State name (exact) | Meaning | Terminal? |
|---|---|---|
| REQUESTED | Connection request exists. Awaiting allocation. | No |
| PENDING_INSTALL | CSP assigned and accepted. Awaiting physical installation. | No |
| ACTIVE | Live service. Connection operational. Counted as active stock. Quality measured. Compensation eligible. | No |
| PAUSED | Service temporarily unavailable. In v1.2: only trigger is RECHARGE_EXPIRED. | No |
| PENDING_DEACTIVATION | Deactivation initiated. Settlement and recovery in progress. | No |
| DEACTIVATED | Terminal. Connection permanently ended. Immutable. | Yes |

### 3.2 — Allowed Transitions

| ID | From | To | Trigger | Guard condition | Guard failure |
|---|---|---|---|---|---|
| T1 | REQUESTED | PENDING_INSTALL | ALLOCATION_ACCEPTED | connection is REQUESTED; csp_id valid; connection not DEACTIVATED | Return 422 + LOG_GUARD_VIOLATION |
| T2 | PENDING_INSTALL | ACTIVE | INSTALLATION_COMPLETE | connection is PENDING_INSTALL; csp_id matches assigned; install_timestamp within P74; verification passes (verification_type: DEVICE_HANDSHAKE, CUSTOMER_CONFIRMATION, NETWORK_CHECK, or MULTI_FACTOR) | Return 422 + LOG_GUARD_VIOLATION |
| T3 | PENDING_INSTALL | REQUESTED | INSTALLATION_FAILED | connection is PENDING_INSTALL; if retry_count >= P78, set retry_exhausted flag | Return 422 + LOG_GUARD_VIOLATION |
| T4 | ACTIVE | PAUSED | RECHARGE_EXPIRED | connection is ACTIVE; source = RECHARGE_VALIDATOR | Return 422 if not ACTIVE; return 200 (no-op) if already PAUSED |
| T5 | PAUSED | ACTIVE | RECHARGE_CONFIRMED | connection is PAUSED; source = RECHARGE_VALIDATOR; detection_source present | Return 422 if not PAUSED; return 200 (no-op) if already ACTIVE |
| T6 | ACTIVE | PENDING_DEACTIVATION | USER_DEACTIVATION_REQUEST or SYSTEM_DEACTIVATION | connection is ACTIVE; if SYSTEM_DEACTIVATION, source authority check | Return 422 + LOG_GUARD_VIOLATION |
| T7 | PAUSED | PENDING_DEACTIVATION | USER_DEACTIVATION_REQUEST or SYSTEM_DEACTIVATION or PAUSE_DURATION_EXCEEDED | connection is PAUSED | Return 422 + LOG_GUARD_VIOLATION |
| T8 | PENDING_DEACTIVATION | DEACTIVATED | DEACTIVATION_COMPLETE | connection is PENDING_DEACTIVATION; P77 timeout fires. In v1.3, T8 is timeout-governed only. Early-completion branch removed until canonical compensation-completion contract exists (see §12 CLS-B3). | Return 422 + LOG_GUARD_VIOLATION |
| T9 | REQUESTED | DEACTIVATED | REQUEST_EXPIRED or USER_CANCELLATION | connection is REQUESTED | Return 422 + LOG_GUARD_VIOLATION |
| T10 | REQUESTED | PENDING_DEACTIVATION | SYSTEM_DEACTIVATION | connection is REQUESTED; source authority check (Exit OS/System only) | Return 422 + LOG_GUARD_VIOLATION |
| T11 | PENDING_INSTALL | PENDING_DEACTIVATION | SYSTEM_DEACTIVATION | connection is PENDING_INSTALL; source authority check | Return 422 + LOG_GUARD_VIOLATION |

**T2 verification model (binding decision #1):** CSP reports INSTALLATION_COMPLETE with a  field. CLS validates via one of: DEVICE_HANDSHAKE, CUSTOMER_CONFIRMATION, NETWORK_CHECK, MULTI_FACTOR. Customer confirmation is one valid method — not the sole gate.

**Event precedence rule (same-timestamp tie-breaking):**
1. Deactivation/expiry (SYSTEM_DEACTIVATION, USER_DEACTIVATION_REQUEST, REQUEST_EXPIRED)
2. Recharge expiry (RECHARGE_EXPIRED)
3. Recharge confirmation (RECHARGE_CONFIRMED)
4. Pause timeout (PAUSE_DURATION_EXCEEDED)
5. Lifecycle progression (ALLOCATION_ACCEPTED, INSTALLATION_COMPLETE)

**Precedence scope and processing model:** Same-timestamp precedence applies within the event handler pipeline only. Per-connection sequential processing enforced by partition key = connection_id. Two events for the same connection are never processed simultaneously.

**Reassignment (not a state transition):** REASSIGNMENT_COMPLETE from DAS -> updates csp_id attribute. Emits CL_CSP_CHANGED. Connection state unchanged.

### 3.3 — State Store Schema

| Field name | Type | Required | Mutable? | Description |
|---|---|---|---|---|
| connection_id | UUID | Yes | No | Primary key. System-generated. Immutable. |
| customer_id | UUID | Yes | No | Customer who requested. |
| csp_id | UUID | No | Yes | Currently assigned CSP. Null if unallocated. |
| zone_id | String | Yes | No | Service zone. |
| current_state | Enum (6 values) | Yes | Yes | Canonical lifecycle state. |
| state_timestamp | Timestamp | Yes | Yes | When current state entered. |
| previous_state | Enum | No | Yes | State before current transition. |
| pause_reason | Enum | No | Yes | Null unless PAUSED. v1.2: RECHARGE_EXPIRED only. |
| pause_started_at | Timestamp | No | Yes | When PAUSED entered. P76 timer start. |
| pause_episode_count | Integer | Yes (default 0) | Yes | Count of PAUSED episodes. Incremented on each ACTIVE->PAUSED. |
| retry_count | Integer | Yes (default 0) | Yes | PENDING_INSTALL -> REQUESTED cycle count. |
| retry_exhausted | Boolean | Yes (default false) | Yes | True when retry_count >= P78. |
| service_address | JSONB | Yes | No | Physical address. |
| plan_id | String | Yes | No | Service plan. |
| device_id | UUID | No | Yes | Set on INSTALLATION_COMPLETE. |
| deactivation_reason | String | No | Yes | WHY: USER_REQUEST / SYSTEM_DEACTIVATION / REQUEST_EXPIRED / USER_CANCELLATION / PAUSE_DURATION_EXCEEDED. |
| completion_type | String | No | Yes | HOW: SETTLEMENT_COMPLETE / TIMEOUT_P77 / NO_SETTLEMENT_REQUIRED. Set on DEACTIVATED entry. |
| total_active_duration_ms | BigInt | No | Yes | Computed on DEACTIVATED entry. |
| total_pause_duration_ms | BigInt | No | Yes | Computed on DEACTIVATED entry. |
| last_active_at | Timestamp | No | Yes | Last ACTIVE entry. For duration computation. |
| last_paused_at | Timestamp | No | Yes | Last PAUSED entry. For duration computation. |
| deactivated_at | Timestamp | No | Yes | Null until terminal. |
| created_at | Timestamp | Yes | No | CONNECTION_REQUEST timestamp. |
| updated_at | Timestamp | Yes | Yes | Last state change. |

**Row-level audit trigger:** Yes — state machine root entity. All mutations logged to . Per CEF v2.0 §6.3: csp_id must be captured in connection_audit_log at each transition (connection's CSP can change via reassignment).

### 3.4 — Parameter Bindings

| P-number | Name | Type | Default | Owner | Used in | Description |
|---|---|---|---|---|---|---|
| P74 | CL_T_INSTALL_WINDOW | Integer (hours) | 72 | CL OS | T2/T3 guard, install_timeout timer | Max hours in PENDING_INSTALL before timeout |
| P75 | CL_T_REQUEST_EXPIRY | Integer (days) | 7 | CL OS | T9 trigger, request_expiry timer | Max days in REQUESTED before expiry |
| P76 | CL_T_PAUSE_MAX_DURATION | Integer (days) | 90 | CL OS | T7 trigger, pause_duration timer | Max days PAUSED before deactivation path |
| P77 | CL_T_DEACTIVATION_TIMEOUT | Integer (days) | 30 | CL OS | T8 trigger, deactivation_timeout timer | Max days in PENDING_DEACTIVATION before forced completion |
| P78 | CL_N_INSTALL_RETRY_MAX | Integer | 3 | CL OS | T3 guard | Max install failure retries |
| P79 | CL_T_ACTIVATION_CONFIRMATION_WINDOW | Integer (hours) | 4 | CL OS | T2 verification | Max hours for system to verify after INSTALLATION_COMPLETE |
| P80 | CL_N_PAUSE_MAX_EPISODES | Integer | 5 | CL OS | Monitoring (dashboard signal, no structural consequence) | Max pause episodes before review trigger |

**P174 removed (v1.1 correction, reaffirmed v1.3):** P174 governs downstream consumption thresholds for MEDIUM-confidence sub-reasons. CLS emits sub-reasons but does not apply thresholds (INV-CLO-12). P174 is NOT in CLS parameter bindings.

**External reads:** None.

---

## §4 — Event Emission Rules

> **CANONICAL vs INTERNAL:** CANONICAL events use replayAwareOutbox.schedule() — they enter outbox_records and are dispatched via HttpRoutingPublisher. INTERNAL events use @EventListener for in-process decoupling — they must NEVER enter outbox_records or route through HttpRoutingPublisher.

> **Deactivation two-field model (binding decision #3):** CLS uses two separate fields for deactivation context:
> - **`deactivation_reason`** (WHY) — set at PENDING_DEACTIVATION entry
> - **`completion_type`** (HOW) — set at DEACTIVATED entry

### Event: CL_CONNECTION_REQUESTED

| Field | Value |
|---|---|
| Classification | CANONICAL |
| Replay safety | REPLAY-SAFE |
| Authorised emitter | CLS (this service) |
| Java record name | ConnectionRequested |
| Trigger condition | CONNECTION_REQUEST accepted -> new connection created in REQUESTED. Also emitted on T3 (PENDING_INSTALL -> REQUESTED with entry_reason = RETRY). |
| Idempotency key | (event_id, partition_key) where partition_key = connection_id |
| Emit mechanism | replayAwareOutbox.schedule() — enters outbox_records |
| Emit timing | TRANSACTIONAL — within @Transactional, same commit as state mutation |
| Routing targets | DAS (req), projection layer (non-required) |

**Payload fields:**

| Field name | Type | Required | Validation |
|---|---|---|---|
| event_id | UUID | Yes | Generated at publication |
| aggregate_type | String | Yes | "Connection" |
| connection_id | UUID | Yes | Newly generated |
| customer_id | UUID | Yes | From request |
| zone_id | String | Yes | Validated against Capacity OS ZONE_DEFINITION |
| service_address | Object | Yes | From request |
| plan_id | String | Yes | From request |
| entry_reason | Enum | Yes | NEW or RETRY |
| retry_count | Integer | Conditional | Required when entry_reason=RETRY. Must be >= 1. |
| parallel_install_warning | Boolean | Conditional | True if customer_id has existing REQUESTED/PENDING_INSTALL connection. |
| existing_csp_id | UUID | Conditional | CSP currently serving this customer in this zone (ACTIVE connection). Null if none. |
| actor | String | Yes | From MDC |
| correlation_id | String | Yes | From MDC — MDC.get("correlationId") per CEF v2.0 §9. NOT traceId. |
| causation_id | String | No | Null (root event) |
| occurred_at | Instant | Yes | Publication timestamp |

**Validation failures:** connection_id absent -> reject. customer_id absent -> reject. zone_id absent -> reject. entry_reason = RETRY with absent retry_count -> reject. retry_count present with entry_reason = NEW -> reject.

---

### Event: CL_STATE_CHANGED

| Field | Value |
|---|---|
| Classification | **INTERNAL** (audit/analytics only — NOT dispatched externally) |
| Replay safety | REPLAY-SAFE |
| Authorised emitter | CLS |
| Java record name | ConnectionStateChanged |
| Trigger condition | Any state transition (T1-T11) — emitted alongside the specific canonical event |
| Idempotency key | connection_id + previous_state + new_state + occurred_at (processed in-process only) |
| Emit mechanism | **@EventListener (in-process) — NOT replayAwareOutbox.schedule(). MUST NOT enter outbox_records.** |
| Emit timing | TRANSACTIONAL |
| Routing targets | None — internal only. Not dispatched to any service. |

**Routing prohibition (binding decision #2):** CL_STATE_CHANGED must not be registered in the routing registry. §11.5 S-09 verifies this at build time.

**Payload fields:**

| Field name | Type | Required | Validation |
|---|---|---|---|
| event_id | UUID | Yes | Generated |
| aggregate_type | String | Yes | "Connection" |
| connection_id | UUID | Yes | |
| csp_id | UUID | Conditional | Present when assigned |
| zone_id | String | Yes | |
| previous_state | Enum | Yes | State before transition |
| new_state | Enum | Yes | State after transition |
| transition_id | String | Yes | T1-T11 |
| entry_reason | Enum | Conditional | Required when new_state=REQUESTED (NEW/RETRY) |
| retry_count | Integer | Conditional | Required when entry_reason=RETRY |
| failure_reason | String | Conditional | Required on failure transitions |
| failure_subreason_code | String | Optional | Per BDN-CL-02 |
| failure_subreason_source | Enum | Conditional | Required if subreason present (CUSTOMER/CSP/SYSTEM) |
| failure_subreason_confidence | Enum | Conditional | Required if subreason present (HIGH/MEDIUM/LOW) |
| actor | String | Yes | From MDC |
| correlation_id | String | Yes | From MDC — MDC.get("correlationId") per CEF v2.0 §9. NOT traceId. |
| causation_id | String | No | event_id of inbound event |
| occurred_at | Instant | Yes | |

---

### Event: CL_CONNECTION_ACTIVATED

| Field | Value |
|---|---|
| Classification | CANONICAL |
| Replay safety | REPLAY-SAFE |
| Authorised emitter | CLS |
| Java record name | ConnectionActivated |
| Trigger condition | T2 (PENDING_INSTALL->ACTIVE) or T5 (PAUSED->ACTIVE) |
| Idempotency key | (event_id, partition_key) where partition_key = connection_id |
| Emit mechanism | replayAwareOutbox.schedule() — enters outbox_records |
| Emit timing | TRANSACTIONAL |
| Routing targets | CS (req), QS (req), CCS (req), projection layer (non-required) |

**Payload fields:**

| Field name | Type | Required | Validation |
|---|---|---|---|
| event_id | UUID | Yes | |
| aggregate_type | String | Yes | "Connection" |
| connection_id | UUID | Yes | |
| customer_id | UUID | Yes | |
| csp_id | UUID | Yes | |
| zone_id | String | Yes | |
| activation_source | Enum | Yes | INITIAL (T2) or RESUME (T5) |
| detection_source | Enum | Conditional | Required when activation_source=RESUME. CSP or TELEMETRY. |
| device_id | UUID | Conditional | Required when activation_source=INITIAL. |
| activated_at | Instant | Yes | Timestamp of ACTIVE state entry |
| actor | String | Yes | |
| correlation_id | String | Yes | From MDC — MDC.get("correlationId") per CEF v2.0 §9. NOT traceId. |
| causation_id | String | No | |
| occurred_at | Instant | Yes | |

**Validation failures:** activation_source not in enum -> reject. activated_at absent -> reject. device_id absent when activation_source = INITIAL -> reject.

---

### Event: CL_CONNECTION_PAUSED

| Field | Value |
|---|---|
| Classification | CANONICAL |
| Replay safety | REPLAY-SAFE |
| Authorised emitter | CLS |
| Java record name | ConnectionPaused |
| Trigger condition | T4 (ACTIVE->PAUSED) |
| Idempotency key | (event_id, partition_key) where partition_key = connection_id |
| Emit mechanism | replayAwareOutbox.schedule() — enters outbox_records |
| Emit timing | TRANSACTIONAL |
| Routing targets | CCS (req), QS (req), projection layer (non-required) |

**Payload fields:**

| Field name | Type | Required | Validation |
|---|---|---|---|
| event_id | UUID | Yes | |
| aggregate_type | String | Yes | "Connection" |
| connection_id | UUID | Yes | |
| csp_id | UUID | Yes | |
| zone_id | String | Yes | |
| pause_reason | Enum | Yes | RECHARGE_EXPIRED (v1.2: only value) |
| paused_at | Instant | Yes | Timestamp of PAUSED state entry |
| pause_episode_count | Integer | Yes | Count of PAUSED episodes including this one. Must be >= 1. |
| actor | String | Yes | |
| correlation_id | String | Yes | From MDC — MDC.get("correlationId") per CEF v2.0 §9. NOT traceId. |
| causation_id | String | No | event_id of RECHARGE_EXPIRED |
| occurred_at | Instant | Yes | |

**Validation failures:** pause_reason not in enum -> reject. pause_episode_count < 1 -> reject.

---

### Event: CL_DEACTIVATION_INITIATED

| Field | Value |
|---|---|
| Classification | CANONICAL |
| Replay safety | REPLAY-SAFE |
| Authorised emitter | CLS |
| Java record name | DeactivationInitiated |
| Trigger condition | T6, T7, T10, T11 (-> PENDING_DEACTIVATION) |
| Idempotency key | (event_id, partition_key) where partition_key = connection_id |
| Emit mechanism | replayAwareOutbox.schedule() — enters outbox_records |
| Emit timing | TRANSACTIONAL |
| Routing targets | CS (req), ACS (req), DAS (req), CCS (req), projection layer (non-required) |

**Payload fields:**

| Field name | Type | Required | Validation |
|---|---|---|---|
| event_id | UUID | Yes | |
| aggregate_type | String | Yes | "Connection" |
| connection_id | UUID | Yes | |
| csp_id | UUID | Conditional | Present if assigned |
| zone_id | String | Yes | |
| previous_state | Enum | Yes | State before transition |
| deactivation_reason | Enum | Yes | USER_REQUEST / SYSTEM_DEACTIVATION / PAUSE_DURATION_EXCEEDED |
| trigger_reference_id | UUID | Conditional | Required for SYSTEM_DEACTIVATION (from Exit OS) |
| initiated_at | Instant | Yes | Timestamp of PENDING_DEACTIVATION entry |
| actor | String | Yes | |
| correlation_id | String | Yes | From MDC — MDC.get("correlationId") per CEF v2.0 §9. NOT traceId. |
| causation_id | String | No | |
| occurred_at | Instant | Yes | |

**Validation failures:** deactivation_reason not in enum -> reject. Missing csp_id -> reject (unless previous_state = REQUESTED with no prior allocation).

---

### Event: CL_CONNECTION_DEACTIVATED

| Field | Value |
|---|---|
| Classification | CANONICAL |
| Replay safety | REPLAY-SAFE |
| Authorised emitter | CLS |
| Java record name | ConnectionDeactivated |
| Trigger condition | T8 (->DEACTIVATED) or T9 (REQUESTED->DEACTIVATED) |
| Idempotency key | (event_id, partition_key) where partition_key = connection_id |
| Emit mechanism | replayAwareOutbox.schedule() — enters outbox_records |
| Emit timing | TRANSACTIONAL |
| Routing targets | DAS (req), CS (req), projection layer (non-required) |

**Payload fields (two-field deactivation model — binding decision #3):**

| Field name | Type | Required | Validation |
|---|---|---|---|
| event_id | UUID | Yes | |
| aggregate_type | String | Yes | "Connection" |
| connection_id | UUID | Yes | |
| csp_id | UUID | Conditional | |
| zone_id | String | Yes | |
| deactivation_reason | Enum | Yes | WHY: USER_REQUEST / SYSTEM_DEACTIVATION / REQUEST_EXPIRED / USER_CANCELLATION / PAUSE_DURATION_EXCEEDED |
| completion_type | Enum | Yes | HOW: SETTLEMENT_COMPLETE / TIMEOUT_P77 / NO_SETTLEMENT_REQUIRED |
| via_timeout | Boolean | Yes | True if completed via P77 timeout. Must be explicit. |
| total_active_duration | Duration (ISO-8601) | Yes | Total time in ACTIVE across all episodes |
| total_pause_duration | Duration (ISO-8601) | Yes | Total time in PAUSED across all episodes |
| deactivated_at | Instant | Yes | Timestamp of DEACTIVATED entry |
| failure_subreason_code | String | Optional | Per BDN-CL-02 (on T9 only) |
| failure_subreason_source | Enum | Conditional | Required if subreason present |
| failure_subreason_confidence | Enum | Conditional | Required if subreason present |
| actor | String | Yes | |
| correlation_id | String | Yes | From MDC — MDC.get("correlationId") per CEF v2.0 §9. NOT traceId. |
| causation_id | String | No | |
| occurred_at | Instant | Yes | |

**Two-field deactivation model mapping:**

| Transition | deactivation_reason (WHY) | completion_type (HOW) | via_timeout |
|---|---|---|---|
| T8 from USER_REQUEST | USER_REQUEST | TIMEOUT_P77 | true |
| T8 from SYSTEM_DEACTIVATION | SYSTEM_DEACTIVATION | TIMEOUT_P77 | true |
| T8 from PAUSE_DURATION_EXCEEDED | PAUSE_DURATION_EXCEEDED | TIMEOUT_P77 | true |
| T9 from REQUEST_EXPIRED | REQUEST_EXPIRED | NO_SETTLEMENT_REQUIRED | false |
| T9 from USER_CANCELLATION | USER_CANCELLATION | NO_SETTLEMENT_REQUIRED | false |

**Validation failures:** Missing deactivated_at -> reject. Missing via_timeout -> reject. Missing completion_type -> reject. Missing deactivation_reason -> reject.

---

### Event: CL_CSP_CHANGED

| Field | Value |
|---|---|
| Classification | CANONICAL |
| Replay safety | REPLAY-SAFE |
| Authorised emitter | CLS |
| Java record name | CspChanged |
| Trigger condition | REASSIGNMENT_COMPLETE received (attribute update, not state transition) |
| Idempotency key | (event_id, partition_key) where partition_key = connection_id |
| Emit mechanism | replayAwareOutbox.schedule() — enters outbox_records |
| Emit timing | TRANSACTIONAL |
| Routing targets | CS (req), QS (req), projection layer (non-required) |

**Payload fields:**

| Field name | Type | Required | Validation |
|---|---|---|---|
| event_id | UUID | Yes | |
| aggregate_type | String | Yes | "Connection" |
| connection_id | UUID | Yes | |
| old_csp_id | UUID | Yes | |
| new_csp_id | UUID | Yes | Must differ from old_csp_id. |
| zone_id | String | Yes | |
| reassignment_reason | Enum | Yes | EXIT_TRIGGERED / ENFORCEMENT_TRIGGERED / CAPACITY_TRIGGERED / CUSTODY_TRIGGERED |
| changed_at | Instant | Yes | Timestamp of csp_id attribute update |
| actor | String | Yes | |
| correlation_id | String | Yes | From MDC — MDC.get("correlationId") per CEF v2.0 §9. NOT traceId. |
| causation_id | String | No | event_id of REASSIGNMENT_COMPLETE |
| occurred_at | Instant | Yes | |

**Validation failures:** old_csp_id = new_csp_id -> reject (no-op). Missing reassignment_reason -> reject.

---

### Event: PAUSE_DURATION_EXCEEDED

| Field | Value |
|---|---|
| Classification | **INTERNAL** (self-consumed via @EventListener) |
| Replay safety | REPLAY-SAFE |
| Authorised emitter | CLS (timer) |
| Java record name | PauseDurationExceeded |
| Trigger condition | P76 timer fires for connection in PAUSED state |
| Idempotency key | connection_id + PAUSE_EXCEEDED + date(P76_deadline) |
| Emit mechanism | **@EventListener (in-process) — NOT replayAwareOutbox.schedule(). MUST NOT enter outbox_records.** |
| Emit timing | TRANSACTIONAL |
| Routing targets | None — self-consumed. Triggers T7. |

**Payload fields:**

| Field name | Type | Required | Validation |
|---|---|---|---|
| event_id | UUID | Yes | Generated by CLS |
| aggregate_type | String | Yes | "Connection" |
| connection_id | UUID | Yes | |
| csp_id | UUID | Yes | Assigned CSP |
| paused_at | Instant | Yes | When PAUSED state entered |
| exceeded_at | Instant | Yes | When P76 threshold crossed |
| pause_duration_days | Integer | Yes | Actual duration in days. Must be >= P76 value. |
| actor | String | Yes | "scheduler" |
| correlation_id | String | Yes | From MDC — MDC.get("correlationId") per CEF v2.0 §9. NOT traceId. |
| causation_id | String | No | Null (root event from scheduler) |
| occurred_at | Instant | Yes | |

---

### Event: REQUEST_EXPIRED

| Field | Value |
|---|---|
| Classification | CANONICAL |
| Replay safety | REPLAY-SAFE |
| Authorised emitter | CLS (timer) |
| Java record name | RequestExpired |
| Trigger condition | P75 timer fires for connection in REQUESTED state |
| Idempotency key | (event_id, partition_key) where partition_key = connection_id |
| Emit mechanism | replayAwareOutbox.schedule() — enters outbox_records |
| Emit timing | TRANSACTIONAL |
| Routing targets | DAS (req), projection layer (non-required) |

**Payload fields:**

| Field name | Type | Required | Validation |
|---|---|---|---|
| event_id | UUID | Yes | Generated |
| aggregate_type | String | Yes | "Connection" |
| connection_id | UUID | Yes | |
| customer_id | UUID | Yes | From connection record |
| zone_id | String | Yes | From connection record |
| deactivation_reason | Enum | Yes | REQUEST_EXPIRED |
| requested_at | Instant | Yes | Original CONNECTION_REQUEST timestamp |
| expired_at | Instant | Yes | When P75 timer fired |
| failure_subreason_code | String | Optional | Per BDN-CL-02 |
| failure_subreason_source | Enum | Conditional | Required if subreason present |
| failure_subreason_confidence | Enum | Conditional | Required if subreason present |
| actor | String | Yes | "scheduler" |
| correlation_id | String | Yes | From MDC — MDC.get("correlationId") per CEF v2.0 §9. NOT traceId. |
| causation_id | String | No | Null |
| occurred_at | Instant | Yes | |

---

### Event: INSTALLATION_FAILED (timer-generated variant)

| Field | Value |
|---|---|
| Classification | **INTERNAL** (timer-generated, self-consumed. Triggers T3 internally. CL_STATE_CHANGED and downstream signals carry the transition fact.) |
| Replay safety | REPLAY-SAFE |
| Authorised emitter | CLS (timer — P74) |
| Java record name | InstallationFailed (same record, failure_reason distinguishes) |
| Trigger condition | P74 timer fires for connection in PENDING_INSTALL state |
| Idempotency key | connection_id + INSTALL_TIMEOUT + date(P74_deadline) |
| Emit mechanism | **@EventListener (in-process) — NOT replayAwareOutbox.schedule(). MUST NOT enter outbox_records.** |
| Emit timing | TRANSACTIONAL |
| Routing targets | None — self-consumed. Triggers T3. |

**Payload:** Same as inbound INSTALLATION_FAILED (§5) with failure_reason = TIMEOUT_P74, source_os = SYSTEM.

---

### Event: DEACTIVATION_COMPLETE (timer-generated variant)

> **Note (CLS-B3):** In v1.3, DEACTIVATION_COMPLETE is generated only by the P77 timer. Early-completion branch removed — no canonical compensation-completion event exists from PS. T8 fires only on P77 timeout.

| Field | Value |
|---|---|
| Classification | **INTERNAL** (timer-generated, self-consumed. Triggers T8 internally. CL_CONNECTION_DEACTIVATED carries the terminal fact downstream.) |
| Replay safety | REPLAY-SAFE |
| Authorised emitter | CLS (timer — P77) |
| Java record name | DeactivationComplete |
| Trigger condition | P77 timer fires for connection in PENDING_DEACTIVATION state |
| Idempotency key | connection_id + DEACTIVATION_TIMEOUT + date(P77_deadline) |
| Emit mechanism | **@EventListener (in-process) — NOT replayAwareOutbox.schedule(). MUST NOT enter outbox_records.** |
| Emit timing | TRANSACTIONAL |
| Routing targets | None — self-consumed. Triggers T8. |

**Payload:** connection_id, completion_type = TIMEOUT_P77, source_os = SYSTEM. Standard envelope fields.

---

## §5 — Event Consumption Rules

> All handlers execute under §2D lifecycle. This section defines only business logic — guards, state mutations, events emitted. Execution flow (ordering, idempotency, auth, replay, outbox, dispatch) is governed by §2D and CEF v2.0.

> **State derivation principle:** For SEQUENCE-DEPENDENT handlers, entity must be in expected state. For TRUTH-DERIVED handlers, current state recomputed from store; arrival order not assumed.

> **AGENT RULE:** Implement an HTTP endpoint for every event listed. Unmapped endpoints: return 404, LOG UNLISTED_EVENT_RECEIVED.

### Consumed event: ALLOCATION_ACCEPTED

| Field | Value |
|---|---|
| Published by | DAS (allocation-svc) |
| HTTP endpoint | POST /connections/allocation-accepted |
| State derivation | SEQUENCE-DEPENDENT (requires REQUESTED state) |
| Authorization | ServiceAuthorizationFilter verifies caller = allocation-svc via Permit.io PDP. X-Source-Service = logging/MDC only, NOT authorization. |
| Semantic validation | connection_id must exist; connection must be REQUESTED; csp_id non-null; allocation_id non-null |
| Action on receipt | T1: REQUESTED -> PENDING_INSTALL. Set csp_id. Start P74 timer. |
| Guard condition | current_state = REQUESTED; connection not DEACTIVATED |
| Guard failure | Return 422 + LOG_GUARD_VIOLATION (state mismatch) or 200 + LOG_LATE_ALLOCATION_NOTED (if DEACTIVATED) |
| Idempotency check | (event_id, partition_key) where partition_key = connection_id |
| Retry behavior | namastack-outbox in allocation-svc retries per configured policy |

**Inbound payload fields (from ESR):**

| Field | Type | Required |
|---|---|---|
| event_id | UUID | Yes |
| event_type | String ("ALLOCATION_ACCEPTED") | Yes |
| event_version | Integer | Yes |
| event_class | String ("FACT") | Yes |
| event_timestamp | ISO-8601 UTC | Yes |
| source_service | String ("allocation-svc") | Yes |
| entity_scope | String ("connection") | Yes |
| entity_id | UUID (connection_id) | Yes |
| partition_key | String (connection_id) | Yes |
| connection_id | UUID | Yes |
| csp_id | UUID | Yes |
| allocation_id | UUID | Yes |
| zone_id | String | Yes |
| acceptance_timestamp | ISO-8601 UTC | Yes |

---

### Consumed event: REASSIGNMENT_COMPLETE

| Field | Value |
|---|---|
| Published by | DAS (allocation-svc) |
| HTTP endpoint | POST /connections/reassignment-complete |
| State derivation | TRUTH-DERIVED (updates attribute regardless of state) |
| Authorization | ServiceAuthorizationFilter verifies caller = allocation-svc via Permit.io PDP. X-Source-Service = logging/MDC only, NOT authorization. |
| Semantic validation | connection_id must exist; new_csp_id non-null; connection NOT DEACTIVATED; previous_csp_id matches current csp_id |
| Action on receipt | Update csp_id to new_csp_id. Emit CL_CSP_CHANGED via replayAwareOutbox.schedule(). No state transition. |
| Guard condition | Connection exists and not DEACTIVATED. previous_csp_id matches current csp_id. |
| Guard failure | Return 422 if DEACTIVATED or not found or CSP mismatch (REASSIGNMENT_CSP_MISMATCH) |
| Idempotency check | (event_id, partition_key) where partition_key = connection_id |
| Retry behavior | namastack-outbox in allocation-svc retries per configured policy |

**Inbound payload fields (from ESR):**

| Field | Type | Required |
|---|---|---|
| event_id | UUID | Yes |
| connection_id | UUID | Yes |
| csp_id | UUID | Yes (new CSP) |
| previous_csp_id | UUID | Yes |
| allocation_id | UUID | Yes |
| zone_id | String | Yes |
| reassignment_reason | Enum | Yes |

---

### Consumed event: RECHARGE_EXPIRED

| Field | Value |
|---|---|
| Published by | RV (recharge-validator-svc) |
| HTTP endpoint | POST /connections/recharge-expired |
| State derivation | SEQUENCE-DEPENDENT (requires ACTIVE state) |
| Authorization | ServiceAuthorizationFilter verifies caller = recharge-validator-svc via Permit.io PDP. |
| Semantic validation | connection_id must exist; source_os = RECHARGE_VALIDATOR; recharge_reference_id present; expiry_timestamp present |
| Action on receipt | T4: ACTIVE -> PAUSED. Set pause_reason=RECHARGE_EXPIRED. Start P76 timer. Increment pause_episode_count. |
| Guard condition | current_state = ACTIVE |
| Guard failure | If PAUSED -> return 200 (LOG_DUPLICATE_RECHARGE_DISCARDED). If other state -> return 422 + LOG_GUARD_VIOLATION. |
| Idempotency check | (event_id, partition_key) where partition_key = connection_id |
| Retry behavior | namastack-outbox in recharge-validator-svc retries per configured policy |

**Inbound payload fields (from ESR):**

| Field | Type | Required |
|---|---|---|
| event_id | UUID | Yes |
| connection_id | UUID | Yes |
| customer_id | UUID | Yes |
| recharge_period_end | ISO-8601 UTC | Yes |
| expired_at | ISO-8601 UTC | Yes |

---

### Consumed event: RECHARGE_CONFIRMED

| Field | Value |
|---|---|
| Published by | RV (recharge-validator-svc) |
| HTTP endpoint | POST /connections/recharge-confirmed |
| State derivation | SEQUENCE-DEPENDENT (requires PAUSED state) |
| Authorization | ServiceAuthorizationFilter verifies caller = recharge-validator-svc via Permit.io PDP. |
| Semantic validation | connection_id must exist; source_os = RECHARGE_VALIDATOR; recharge_reference_id present; confirmation_timestamp present; detection_source in (CSP, TELEMETRY) |
| Action on receipt | T5: PAUSED -> ACTIVE. Clear pause_reason. Cancel P76 timer. Emit CL_CONNECTION_ACTIVATED(activation_source=RESUME) via replayAwareOutbox.schedule(). |
| Guard condition | current_state = PAUSED |
| Guard failure | If ACTIVE -> return 200 (no-op). If other -> return 422. |
| Idempotency check | (event_id, partition_key) where partition_key = connection_id |
| Retry behavior | namastack-outbox in recharge-validator-svc retries per configured policy |

**Inbound payload fields (from ESR):**

| Field | Type | Required |
|---|---|---|
| event_id | UUID | Yes |
| connection_id | UUID | Yes |
| customer_id | UUID | Yes |
| recharge_period_start | ISO-8601 UTC | Yes |
| recharge_period_end | ISO-8601 UTC | Yes |
| confirmed_at | ISO-8601 UTC | Yes |
| detection_source | Enum: CSP / TELEMETRY | Yes (BDN-CL-01) |

---

### Consumed event: EXIT_TRIGGER_USER_STATE_CHANGE

| Field | Value |
|---|---|
| Published by | XS (exit-svc) |
| HTTP endpoint | POST /connections/exit-trigger-user-state-change |
| State derivation | SEQUENCE-DEPENDENT (exit stage must be S3 or S4) |
| Authorization | ServiceAuthorizationFilter verifies caller = exit-svc via Permit.io PDP. Unauthorized caller -> 403, LOG_UNAUTHORIZED_INBOUND. |
| Semantic validation | csp_id non-null. exit_state in (S3, S4). user_state in (U0, U1, U2). trigger_reference_id valid UUID. |
| Action on receipt | Update user-facing state for all active connections belonging to csp_id. No connection state machine transition — metadata update only. |
| Guard condition | csp_id has at least one non-DEACTIVATED connection. exit_state in (S3, S4). |
| Guard failure | No active connections -> return 200 (LOG_NO_ACTIVE_CONNECTIONS_FOR_EXIT_USER_STATE). csp_id not found -> return 404 + LOG_CSP_NOT_FOUND. |
| Idempotency check | (event_id, partition_key) where partition_key = connection_id. Consumer-side partition normalization: ESR partition_key = csp_id; CLS re-keys to connection_id for per-connection dedup. |
| Retry behavior | namastack-outbox in exit-svc retries per configured policy. COMMAND class: discard on replay if user state already applied. |

**Inbound payload fields (from ESR v2.19):**

| Field | Type | Required |
|---|---|---|
| event_id | UUID | Yes |
| event_type | String ("EXIT_TRIGGER_USER_STATE_CHANGE") | Yes |
| event_version | Integer | Yes |
| event_class | String ("COMMAND") | Yes |
| event_timestamp | ISO-8601 UTC | Yes |
| source_service | String ("exit-svc") | Yes |
| entity_scope | String ("csp") | Yes |
| entity_id | UUID (csp_id) | Yes |
| partition_key | String (csp_id) | Yes |
| csp_id | UUID | Yes |
| exit_state | Enum: S3 / S4 | Yes |
| user_state | Enum: U0 / U1 / U2 | Yes |
| trigger_reference_id | UUID | Yes |
| triggered_at | ISO-8601 UTC | Yes |

---

### Consumed event: SYSTEM_DEACTIVATION

| Field | Value |
|---|---|
| Published by | XS (exit-svc) |
| HTTP endpoint | POST /connections/system-deactivation |
| State derivation | SEQUENCE-DEPENDENT (requires non-terminal state) |
| Authorization | ServiceAuthorizationFilter verifies caller = exit-svc via Permit.io PDP. |
| Semantic validation | connection_id must exist; trigger_reference_id present and valid UUID; source_os NOT EXECUTION_SURFACE or ENFORCEMENT_OS |
| Action on receipt | T6/T7/T10/T11 depending on current state -> PENDING_DEACTIVATION. Start P77 timer. Set deactivation_reason = SYSTEM_DEACTIVATION. |
| Guard condition | current_state in (REQUESTED, PENDING_INSTALL, ACTIVE, PAUSED). |
| Guard failure | If DEACTIVATED -> return 200 (no-op). If PENDING_DEACTIVATION -> return 200 (no-op). Source authority fails -> return 403 + LOG_UNAUTHORIZED_SYSTEM_DEACTIVATION. Missing trigger_reference_id -> return 400 + LOG_MISSING_TRACEABILITY. |
| Idempotency check | (event_id, partition_key) where partition_key = connection_id |
| Retry behavior | namastack-outbox in exit-svc retries per configured policy |

**Inbound payload fields (from ESR):**

| Field | Type | Required |
|---|---|---|
| event_id | UUID | Yes |
| event_class | String ("COMMAND") | Yes |
| connection_id | UUID | Yes |
| exit_csp_id | UUID | Yes |
| trigger_reference_id | UUID | Yes |
| exit_state | Enum: S0/S1/S2/S3/S4/S5/S6 | Yes |
| deactivation_reason | Enum: EXIT_REALLOCATION_FAILURE / ENFORCEMENT_TERMINAL_ACTION | Yes |

---

## §6 — Command Interface

| Command name | Method + path | Caller | Input fields | Validation | Output |
|---|---|---|---|---|---|
| Create Connection | POST /connections | Customer App (API Gateway) | customer_id, zone_id, service_address, plan_id, booking_fee_confirmed | zone_id valid; booking_fee_confirmed=true | CL_CONNECTION_REQUESTED emitted via replayAwareOutbox.schedule(). Returns 201 + connection_id. |
| Request Deactivation | POST /connections/{id}/deactivate | Customer App (API Gateway) | connection_id, customer_id, deactivation_reason | Connection exists; state is ACTIVE or PAUSED; customer_id matches | CL_DEACTIVATION_INITIATED emitted via replayAwareOutbox.schedule(). Returns 202. |
| Cancel Request | POST /connections/{id}/cancel | Customer App (API Gateway) | connection_id, customer_id, cancellation_reason | Connection exists; state is REQUESTED; customer_id matches | CL_CONNECTION_DEACTIVATED emitted via replayAwareOutbox.schedule(). Returns 200. |
| Report Install Complete | POST /connections/{id}/install-complete | CSP App (API Gateway) | connection_id, csp_id, device_id, verification_type, verification_evidence, install_timestamp | State is PENDING_INSTALL; csp_id matches; verification passes | CL_CONNECTION_ACTIVATED emitted via replayAwareOutbox.schedule(). Returns 200. |
| Report Install Failed | POST /connections/{id}/install-failed | CSP App (API Gateway) | connection_id, csp_id, failure_reason, failure_detail, retry_count, subreason fields | State is PENDING_INSTALL; csp_id matches | CL_STATE_CHANGED emitted via @EventListener (INTERNAL). Returns 200. |

---

## §6B — Read Interface

> **AGENT RULE:** Read endpoints are query-only. They must NEVER mutate state, publish events, or trigger side effects.

| Endpoint | HTTP method + path | Caller | Response payload | Notes |
|---|---|---|---|---|
| CSP Active Connections | GET /connections/csp/{csp_id}/active | CSP App, Ops (API Gateway, JWT/OAuth) | Array: connection_id, customer_id, zone_id, connection_state, current_plan, last_recharge_at, activated_at, assigned_csp_id. Paginated (page + size, default 20). | Active/paused connections for a CSP. |
| CSP Connection Summary | GET /connections/csp/{csp_id}/summary | CSP App, Ops (API Gateway, JWT/OAuth) | active_count, paused_count, total_count, last_activation_at. | Aggregate counts. No pagination. |
| Connection Status | GET /connections/{connection_id}/status | CSP App, Customer App, Ops (API Gateway, JWT/OAuth) | connection_id, customer_id, zone_id, connection_state, current_plan, last_recharge_at, activated_at, assigned_csp_id, pause_reason (if PAUSED), deactivation_reason (if DEACTIVATED), recharge_expiry_at. | Single connection detail. |
| Connection History | GET /connections/{connection_id}/history | Ops (API Gateway, JWT/OAuth) | Array of state transitions: from_state, to_state, trigger_event_type, changed_at. Paginated. | State transition audit trail. |

**Standard response envelope:**
```json
{
  "data": { ... },
  "metadata": {
    "data_freshness": "LIVE",
    "last_updated_at": "ISO-8601",
    "service": "connection-svc",
    "version": "v1"
  }
}
```

**Authorization:** All read endpoints require valid JWT/OAuth from API Gateway. Entity ownership validated. Mismatch -> 403.

**Entity ownership (MANDATORY — per endpoint):**

| Endpoint | Auth | Ownership rule |
|---|---|---|
| GET /connections/csp/{csp_id}/active | JWT entity ownership: CSP reads own csp_id only. Ops/Admin reads any entity. 403 ENTITY_OWNERSHIP_VIOLATION. | CSP reads own csp_id only. Ops/Admin reads any entity. 403 ENTITY_OWNERSHIP_VIOLATION if JWT csp_id claim ≠ path csp_id AND role ≠ OPS/ADMIN. |
| GET /connections/csp/{csp_id}/summary | JWT entity ownership: CSP reads own csp_id only. Ops/Admin reads any entity. 403 ENTITY_OWNERSHIP_VIOLATION. | CSP reads own csp_id only. Ops/Admin reads any entity. 403 ENTITY_OWNERSHIP_VIOLATION if JWT csp_id claim ≠ path csp_id AND role ≠ OPS/ADMIN. |
| GET /connections/{connection_id}/status | JWT entity ownership: CSP reads own connection_id only. Ops/Admin reads any entity. 403 ENTITY_OWNERSHIP_VIOLATION. | CSP reads own connection_id only (connection must belong to JWT csp_id). Ops/Admin reads any entity. 403 ENTITY_OWNERSHIP_VIOLATION if connection's csp_id ≠ JWT csp_id AND role ≠ OPS/ADMIN. |
| GET /connections/{connection_id}/history | JWT entity ownership: CSP reads own connection_id only. Ops/Admin reads any entity. 403 ENTITY_OWNERSHIP_VIOLATION. | CSP reads own connection_id only (connection must belong to JWT csp_id). Ops/Admin reads any entity. 403 ENTITY_OWNERSHIP_VIOLATION if connection's csp_id ≠ JWT csp_id AND role ≠ OPS/ADMIN. |

> **AGENT RULE:** Entity ownership is a system-wide invariant. Even if this table were missing, the agent must enforce ownership per CLAUDE.md v2.0 read endpoint rules. This table makes it explicit so the agent cannot miss it.

**Error handling:** Entity not found -> 404 + LOG_ENTITY_NOT_FOUND. Invalid pagination -> 400 + LOG_INVALID_PAGINATION.

---

## §7 — Idempotency Rules

| Operation | Idempotency key | Dedup mechanism | On duplicate |
|---|---|---|---|
| Handle any inbound routed event | (event_id, partition_key) where partition_key = connection_id | processed_events table | Return 200. LOG_DUPLICATE_EVENT_DISCARDED. No state change. No event scheduled. |
| Handle CONNECTION_REQUEST (external command) | customer_id + zone_id + service_address_hash + plan_id + 24h_window | processed_events table (business key) | Return 200 + existing connection_id. LOG_DUPLICATE_REQUEST_SUPPRESSED. No new connection created. |
| Ingress command (all §6 commands) | idempotency_token as event_id + connection_id as partition_key | processed_events table (same table, same schema) | Return 200 + reconstructed response. No second processing. No second outbox row. |
| Timer: REQUEST_EXPIRED | connection_id + REQUEST_EXPIRY + date | processed_events table | Skip. LOG_TIMER_DUPLICATE_SUPPRESSED. |
| Timer: INSTALL_TIMEOUT | connection_id + INSTALL_TIMEOUT + date | processed_events table | Skip. LOG_TIMER_DUPLICATE_SUPPRESSED. |
| Timer: PAUSE_EXCEEDED | connection_id + PAUSE_EXCEEDED + date | processed_events table | Skip. |
| Timer: DEACTIVATION_TIMEOUT | connection_id + DEACTIVATION_TIMEOUT + date | processed_events table | Skip. |

**All idempotency uses the same processed_events table.** No separate ingress idempotency table. Ingress maps idempotency_token to event_id and connection_id to partition_key, reusing the CEF (event_id, partition_key) model per CEF v2.0 §5.3.

---

## §8 — Failure Handling

| Failure scenario | Type | State after | Event published | HTTP code | Log code | Recovery |
|---|---|---|---|---|---|---|
| Guard condition fails (wrong state for transition) | Domain | Unchanged | NONE | 422 | LOG_GUARD_VIOLATION | Caller investigates. May be late arrival. |
| Source authority check fails (SYSTEM_DEACTIVATION from unauthorized source) | Domain | Unchanged | NONE | 403 | LOG_UNAUTHORIZED_SYSTEM_DEACTIVATION | Ops alert. Routing registry misconfiguration. |
| SYSTEM_DEACTIVATION missing trigger_reference_id | Validation | Unchanged | NONE | 400 | LOG_MISSING_TRACEABILITY | Source must re-emit with valid traceability. |
| Duplicate inbound event | Validation | Unchanged | NONE | 200 | DUPLICATE_EVENT_DISCARDED | None needed. |
| Invalid payload — required field missing | Validation | Unchanged | NONE | 400 | LOG_PAYLOAD_INVALID | Caller corrects. |
| Unrecognized event type | Validation | Unchanged | NONE | 404 | LOG_UNLISTED_EVENT_RECEIVED | Caller investigates. |
| Unauthorized inbound call | Infrastructure | Unchanged | NONE | 403 | LOG_UNAUTHORIZED_INBOUND | Ops alert — routing registry misconfiguration. |
| Connection not found | Validation | N/A | NONE | 404 | LOG_CONNECTION_NOT_FOUND | Caller verifies connection_id. |
| Verification fails on INSTALLATION_COMPLETE | Domain | Unchanged (stays PENDING_INSTALL) | NONE | 422 | LOG_VERIFICATION_FAILED | CSP re-attempts installation. |
| Install confirmation expired (confirmed_at beyond P79 window) | Domain | Unchanged | NONE | 422 | LOG_CONFIRMATION_EXPIRED | CSP must re-attempt. |
| retry_count >= P78 on INSTALLATION_FAILED | Domain | REQUESTED (retry_exhausted=true) | CL_STATE_CHANGED (INTERNAL via @EventListener) | 200 | LOG_RETRY_EXHAUSTED | New CONNECTION_REQUEST required. |
| INSTALLATION_FAILED with failure_reason = TIMEOUT_P74 from execution surface | Domain | Unchanged | NONE | 422 | LOG_UNAUTHORIZED_TIMEOUT | System-only event. |
| ALLOCATION_ACCEPTED for DEACTIVATED connection (late arrival) | Domain | Unchanged | NONE | 200 | LOG_LATE_ALLOCATION_NOTED | DAS informed. Late arrival acknowledged. |
| RECHARGE_EXPIRED on already-PAUSED connection | Validation (idempotent) | Unchanged | NONE | 200 | RECHARGE_EXPIRED_ON_PAUSED_DISCARDED | None needed. |
| RECHARGE_CONFIRMED on already-ACTIVE connection | Validation (idempotent) | Unchanged | NONE | 200 | RECHARGE_CONFIRMED_ON_ACTIVE_DISCARDED | None needed. |
| Out-of-sequence event | Domain | Unchanged | NONE | 422 | UNEXPECTED_STATE_EVENT | Source notified of rejection. |
| Late routed event (event_timestamp < last_processed_timestamp) | Infrastructure | Unchanged (FAILED in processed_events) | NONE | 200 | LOG_LATE_EVENT_REJECTED | None — HTTP 200 prevents namastack retry of permanently late event. |
| Outbound dispatch fails | Infrastructure | State written. Event persisted in outbox_records. | Event scheduled in outbox_records. | N/A | LOG_DISPATCH_INCOMPLETE | namastack-outbox retries per configured policy (exponential backoff). |
| Outbound dispatch: max retries exhausted | Infrastructure | State written. outbox_records row permanently incomplete. | Alert fires. | N/A | LOG_OUTBOX_RETRY_EXHAUSTED | Ops investigates. Manual re-trigger required. Event NOT silently dropped. |
| State write fails (DB error) | Infrastructure | Unchanged (tx rolled back) | NONE (rolled back) | 500 | LOG_STATE_WRITE_FAILED | Caller retries. |
| Timer fires for stale state (entity already transitioned) | Domain | Unchanged | NONE | N/A | LOG_TIMER_STALE_SKIP | None — normal concurrent behavior. |

---

## §9 — Persistence Model

### 9.1 — State Store

Table: `connections`

| Field name | Type | Required | Mutable? | Description |
|---|---|---|---|---|
| connection_id | UUID | Yes | No | Primary key. System-generated. Immutable. |
| customer_id | UUID | Yes | No | Customer who requested. |
| csp_id | UUID | No | Yes | Currently assigned CSP. Null if unallocated. |
| zone_id | VARCHAR | Yes | No | Connection's zone. |
| service_address | JSONB | Yes | No | Physical address. |
| plan_id | VARCHAR | Yes | No | Service plan. |
| current_state | VARCHAR (ENUM) | Yes | Yes | One of 6 states. NOT NULL. |
| state_timestamp | TIMESTAMP WITH TIME ZONE | Yes | Yes | When current state entered. |
| previous_state | VARCHAR (ENUM) | No | Yes | State before current transition. |
| pause_reason | VARCHAR | No | Yes | Null unless PAUSED. v1.2: RECHARGE_EXPIRED only. |
| pause_started_at | TIMESTAMP WITH TIME ZONE | No | Yes | P76 timer start. Null when not PAUSED. |
| pause_episode_count | INTEGER | Yes | Yes | Default 0. Incremented on each ACTIVE->PAUSED. |
| retry_count | INTEGER | Yes | Yes | Default 0. |
| retry_exhausted | BOOLEAN | Yes | Yes | Default false. |
| device_id | UUID | No | Yes | Set on installation confirmation. |
| deactivation_reason | VARCHAR | No | Yes | WHY: USER_REQUEST / SYSTEM_DEACTIVATION / REQUEST_EXPIRED / USER_CANCELLATION / PAUSE_DURATION_EXCEEDED. |
| completion_type | VARCHAR | No | Yes | HOW: SETTLEMENT_COMPLETE / TIMEOUT_P77 / NO_SETTLEMENT_REQUIRED. Set on DEACTIVATED entry. |
| total_active_duration_ms | BIGINT | No | Yes | Computed on DEACTIVATED. |
| total_pause_duration_ms | BIGINT | No | Yes | Computed on DEACTIVATED. |
| last_active_at | TIMESTAMP WITH TIME ZONE | No | Yes | Last ACTIVE entry time. |
| last_paused_at | TIMESTAMP WITH TIME ZONE | No | Yes | Last PAUSED entry time. |
| deactivated_at | TIMESTAMP WITH TIME ZONE | No | Yes | Null until DEACTIVATED. |
| created_at | TIMESTAMP WITH TIME ZONE | Yes | No | Connection creation time. |
| updated_at | TIMESTAMP WITH TIME ZONE | Yes | Yes | Last state change. |

**Row-level audit trigger:** Yes — `connections` is the state machine root entity. All mutations logged to `connection_audit_log`.

### 9.2 — Audit Log

**Table: `connection_audit_log`**

| Field name | Type | Description |
|---|---|---|
| audit_id | UUID | Primary key |
| connection_id | UUID | FK to connections |
| csp_id | UUID | CSP at time of transition — required per CEF v2.0 §6.3 (connection's CSP can change via reassignment; must capture CSP at time of each transition, not lookup time) |
| from_state | VARCHAR | State before change (null on creation) |
| to_state | VARCHAR | State after change |
| trigger_event_id | UUID | event_id of the inbound event that caused this change |
| trigger_event_type | VARCHAR | Event type |
| source_service | VARCHAR | Service that emitted the trigger event |
| changed_at | TIMESTAMP WITH TIME ZONE | When change occurred |
| metadata | JSONB | Additional context (failure reasons, sub-reasons, etc.) |

**Table constraints:** No UPDATE or DELETE grants for the application database user. INSERT only. Database trigger enforces immutability (INV-CLO-13).

### 9.3 — Outbox (namastack-managed)

| Table | Purpose | Managed by |
|---|---|---|
| `outbox_records` | Transactional outbox. Rows INSERT via replayAwareOutbox.schedule() within @Transactional. namastack-outbox polls processed_at = NULL rows and dispatches via HttpRoutingPublisher. Marks completed_at = NOW() on success. | namastack-outbox — do NOT create manually. Do NOT read/write from business code. |

**Archive retention:** Purge processed rows (processed_at IS NOT NULL) after 7 days ONLY after Fivetran sync to Snowflake confirmed.

**Event payload envelope — all domain events carry these fields (enforced by DomainEvent interface):**

| Field | Type | Required | Description |
|---|---|---|---|
| event_id | String (UUID) | Yes | Unique event identifier. Idempotency anchor. |
| aggregate_type | String | Yes | "Connection" |
| actor | String | Yes | Who/what triggered. Propagated from causation event where applicable. |
| correlation_id | String | Yes | From MDC — MDC.get("correlationId") per CEF v2.0 §9. NOT traceId. |
| causation_id | String | No | event_id of inbound event that caused publication. Null for root events. |
| occurred_at | Instant | Yes | Publication timestamp. |

### 9.4 — Idempotency Store

Table: `processed_events` — CEF v2.0 §4.2 standard schema. Created via Flyway migration.

```sql
CREATE TABLE processed_events (
    event_id          UUID NOT NULL,
    partition_key     VARCHAR(255) NOT NULL,
    processing_status VARCHAR(20) NOT NULL DEFAULT 'PROCESSED',
    processed_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    superseded_by     UUID,
    failure_context   JSONB,
    PRIMARY KEY (event_id, partition_key)
);
```

PK: (event_id, partition_key). For CLS: partition_key = connection_id per CEF v2.0 §4.2 (CLS exception explicitly noted in CEF: "CLS uses (event_id, connection_id) per RA IC-01").

Status values: PROCESSED, DUPLICATE, SUPERSEDED, FAILED, REPLAY_SKIPPED.

### 9.5 — Flyway Migration Sequence

| Migration | Purpose | File |
|---|---|---|
| V1 | Audit trigger function | V1__create_audit_function.sql |
| V2 | connections table (§9.1 schema) + event_history table | V2__create_domain_tables.sql |
| V3 | connection_audit_log table + trigger | V3__create_audit_tables.sql |
| V4 | processed_events table + indexes (CEF v2.0 §4.2 schema) | V4__create_processed_events.sql |
| V5 | Indexes on connections (current_state + state_timestamp for timer scans, csp_id, zone_id, customer_id) | V5__create_indexes.sql |
| V6 | State enum type + pause_reason enum type | V6__create_enum_types.sql |
| V7 | outbox_records table — namastack-outbox managed via Flyway migration | V7__create_outbox_records.sql |

**Note:** outbox_records is created via Flyway (V7) but managed entirely by namastack-outbox at runtime. Business code does not interact with this table directly.

---

## §10 — Recovery Behavior

### 10.1 — Automatic Recovery (No Human Intervention)

| Scenario | What happens | Agent action required |
|---|---|---|
| This service's outbound dispatch fails (downstream unreachable) | namastack-outbox keeps outbox_records row with processed_at = NULL. Retries per configured policy (exponential backoff). | **None.** namastack-outbox handles retry automatically. |
| This service crashes mid-transaction | PostgreSQL rolls back. Both the state write and the outbox_records row are atomically undone. No orphaned events. | **None.** |
| This service restarts with pending dispatches | namastack-outbox polls continuously (not just on restart). Picks up all pending outbox_records rows automatically. | **None.** |
| This service receives a duplicate HTTP dispatch (namastack retry from upstream) | processed_events idempotency check prevents duplicate state write. Returns 200. namastack marks event as completed. | **§7 idempotency implementation required.** |
| Outbound dispatch max retries exhausted | Event remains in outbox_records as permanently incomplete. LOG_OUTBOX_RETRY_EXHAUSTED alert fires. | **Ops investigation required.** Manual re-trigger or target service recovery needed. |

### 10.2 — State Reconstruction

| Scenario | Recovery path |
|---|---|
| State store corruption or data loss | **Primary:** PostgreSQL PITR — restore RDS instance to point-in-time before corruption. |
| Beyond PITR window | **Secondary:** Re-dispatch events from Snowflake. All events this service ever received exist in Snowflake (synced from publishing services' outbox_records via Fivetran CDC). Ops script re-dispatches as HTTP calls. processed_events idempotency prevents double-processing. |

> **AGENT RULE:** Do not build a custom replay engine. processed_events check in §7 and idempotency behavior in §5 are sufficient for safe re-dispatch.

### 10.3 — Partition Key

| Field | Value |
|---|---|
| Partition key | connection_id |
| Ordering key | occurred_at |

---

## §11 — Conformance Tests

### 11.1 — State transition tests

| # | Test | Input | Expected | Rule |
|---|---|---|---|---|
| T-01 | REQUESTED -> PENDING_INSTALL | ALLOCATION_ACCEPTED for REQUESTED connection | State = PENDING_INSTALL. CL_STATE_CHANGED emitted (INTERNAL via @EventListener, NOT outbox). csp_id set. P74 timer started. | T1 |
| T-02 | PENDING_INSTALL -> ACTIVE | INSTALLATION_COMPLETE with valid verification | State = ACTIVE. CL_CONNECTION_ACTIVATED emitted via replayAwareOutbox.schedule(). | T2 |
| T-03 | PENDING_INSTALL -> REQUESTED (retry) | INSTALLATION_FAILED with retry_count < P78 | State = REQUESTED. entry_reason=RETRY. retry_count incremented. P74 timer cancelled. | T3 |
| T-04 | Retry exhausted | INSTALLATION_FAILED with retry_count >= P78 | retry_exhausted = true. State = REQUESTED. | T3 |
| T-05 | ACTIVE -> PAUSED | RECHARGE_EXPIRED from RV | State = PAUSED. pause_reason=RECHARGE_EXPIRED. P76 timer starts. pause_episode_count incremented. | T4 |
| T-06 | PAUSED -> ACTIVE (resume) | RECHARGE_CONFIRMED from RV | State = ACTIVE. pause_reason cleared. P76 cancelled. CL_CONNECTION_ACTIVATED(RESUME) emitted via outbox. | T5 |
| T-07 | ACTIVE -> PENDING_DEACTIVATION | USER_DEACTIVATION_REQUEST | State = PENDING_DEACTIVATION. deactivation_reason=USER_REQUEST. P77 timer starts. | T6 |
| T-08 | PAUSED -> PENDING_DEACTIVATION (P76) | PAUSE_DURATION_EXCEEDED (timer, INTERNAL) | State = PENDING_DEACTIVATION. deactivation_reason=PAUSE_DURATION_EXCEEDED. | T7 |
| T-09 | PAUSED -> PENDING_DEACTIVATION (user) | USER_DEACTIVATION_REQUEST on PAUSED connection | State = PENDING_DEACTIVATION. deactivation_reason=USER_REQUEST. | T7 |
| T-10 | PENDING_DEACTIVATION -> DEACTIVATED (timeout only) | P77 timer fires (INTERNAL DEACTIVATION_COMPLETE) | State = DEACTIVATED (terminal). completion_type=TIMEOUT_P77. via_timeout=true. CL_CONNECTION_DEACTIVATED emitted via outbox. | T8 (CLS-B3: timeout-only in v1.3) |
| T-11 | T8 early-completion branch removed | Verify no code path triggers T8 before P77 timeout | No DEACTIVATION_COMPLETE event generated by downstream confirmation. | CLS-B3 deferred |
| T-12 | REQUESTED -> DEACTIVATED (expiry) | REQUEST_EXPIRED (timer, CANONICAL) | State = DEACTIVATED. deactivation_reason=REQUEST_EXPIRED. completion_type=NO_SETTLEMENT_REQUIRED. | T9 |
| T-13 | REQUESTED -> DEACTIVATED (cancel) | USER_CANCELLATION | State = DEACTIVATED. deactivation_reason=USER_CANCELLATION. completion_type=NO_SETTLEMENT_REQUIRED. | T9 |
| T-14 | REQUESTED -> PENDING_DEACTIVATION (system kill) | SYSTEM_DEACTIVATION from exit-svc | State = PENDING_DEACTIVATION. | T10 |
| T-15 | PENDING_INSTALL -> PENDING_DEACTIVATION (system kill) | SYSTEM_DEACTIVATION from exit-svc | State = PENDING_DEACTIVATION. | T11 |
| T-16 | SYSTEM_DEACTIVATION on ACTIVE from XS | SYSTEM_DEACTIVATION for ACTIVE connection | State = PENDING_DEACTIVATION. deactivation_reason=SYSTEM_DEACTIVATION. | T6 |
| T-17 | SYSTEM_DEACTIVATION on PAUSED from XS | SYSTEM_DEACTIVATION for PAUSED connection | State = PENDING_DEACTIVATION. deactivation_reason=SYSTEM_DEACTIVATION. | T7 |
| T-18 | Reassignment — state unchanged | REASSIGNMENT_COMPLETE | csp_id updated. State unchanged. CL_CSP_CHANGED emitted via outbox. | INV-CLO-07 |
| T-19 | REASSIGNMENT_COMPLETE on PAUSED connection | REASSIGNMENT_COMPLETE for PAUSED connection | csp_id updated. State unchanged (PAUSED). CL_CSP_CHANGED emitted. | INV-CLO-07 |
| T-20 | ALLOCATION_ACCEPTED on DEACTIVATED connection (late arrival) | ALLOCATION_ACCEPTED for DEACTIVATED connection | 200 returned. LOG_LATE_ALLOCATION_NOTED. No state change. | INV-CLO-05 |
| T-21 | Any event on DEACTIVATED connection | Any event for DEACTIVATED connection | Rejected. 422 returned. UNEXPECTED_STATE_EVENT logged. No state change. | INV-CLO-05 |
| T-22 | RECHARGE_EXPIRED on already-PAUSED | Duplicate pause trigger | 200 returned. RECHARGE_EXPIRED_ON_PAUSED_DISCARDED. No state change. No event. | INV-CLO-10 |
| T-23 | RECHARGE_CONFIRMED on already-ACTIVE | Duplicate resume | 200 returned. RECHARGE_CONFIRMED_ON_ACTIVE_DISCARDED. No state change. No event. | INV-CLO-10 |
| T-24 | SYSTEM_DEACTIVATION from unauthorized source | source = EXECUTION_SURFACE or ENFORCEMENT_OS | 403 returned. LOG_UNAUTHORIZED_SYSTEM_DEACTIVATION. No state change. | Source Authority Matrix |
| T-25 | SYSTEM_DEACTIVATION missing trigger_reference_id | SYSTEM_DEACTIVATION without trigger_reference_id | 400 returned. LOG_MISSING_TRACEABILITY. No state change. | INV-CLO-02 |
| T-26 | Precedence: REQUEST_EXPIRED vs ALLOCATION_ACCEPTED | Both at same timestamp for REQUESTED connection | REQUEST_EXPIRED wins. Connection -> DEACTIVATED. ALLOCATION_ACCEPTED rejected. | §3.2 precedence |
| T-27 | Precedence: RECHARGE_CONFIRMED vs PAUSE_DURATION_EXCEEDED | Both at same timestamp for PAUSED connection | RECHARGE_CONFIRMED wins. Connection -> ACTIVE. | §3.2 precedence |
| T-28 | USER_CANCELLATION on PENDING_INSTALL (invalid) | USER_CANCELLATION for PENDING_INSTALL connection | Rejected. 422. UNEXPECTED_STATE_EVENT. | INV-CLO-01 |
| T-29 | Event precedence — deactivation wins | RECHARGE_CONFIRMED + SYSTEM_DEACTIVATION same timestamp | SYSTEM_DEACTIVATION processed first (precedence rule). | §3.2 precedence |

### 11.2 — Event emission tests

| # | Test | Input | Expected | Rule |
|---|---|---|---|---|
| E-01 | Duplicate inbound — same event_id | Same event twice | Second: 200, no state change, no event scheduled | §7 idempotency |
| E-02 | Payload matches ESR | Trigger any transition | Event in outbox_records has exactly §4 fields | §4 |
| E-03 | replayAwareOutbox.schedule() inside @Transactional | Trigger transition | outbox_records row and state row same transaction | §4 emit timing |
| E-04 | CL_STATE_CHANGED emitted on every transition | Trigger each of T1-T11 | CL_STATE_CHANGED event handled by @EventListener for every transition. No outbox_records row for CL_STATE_CHANGED. | INV-CLO-04, §7 INTERNAL rule |
| E-05 | CL_CONNECTION_ACTIVATED includes detection_source on resume | RECHARGE_CONFIRMED (TELEMETRY) | activation_source=RESUME, detection_source=TELEMETRY | BDN-CL-01 |
| E-06 | CL_STATE_CHANGED includes subreason fields on failure | INSTALLATION_FAILED with subreason | Emitted event has failure_subreason_code/source/confidence | BDN-CL-02 |
| E-07 | CL_CONNECTION_PAUSED emitted on T4 only | Trigger T4 | CL_CONNECTION_PAUSED with pause_reason = RECHARGE_EXPIRED. Not emitted on other transitions. | §4 |
| E-08 | CL_CSP_CHANGED emitted on REASSIGNMENT_COMPLETE only | Handle REASSIGNMENT_COMPLETE | CL_CSP_CHANGED emitted with correct old/new csp_id. No state transition event. | INV-CLO-07 |
| E-09 | CL_CONNECTION_DEACTIVATED carries two-field model | T8 (timeout only) and T9 (expiry) | T8: deactivation_reason from initiation + completion_type=TIMEOUT_P77 (v1.3 timeout-only per CLS-B3). T9: deactivation_reason=REQUEST_EXPIRED + completion_type=NO_SETTLEMENT_REQUIRED. | §4 two-field model |

### 11.3 — Idempotency tests

Per template. Every endpoint receives duplicate dispatch. Second: 200, no change, DUPLICATE_EVENT_DISCARDED logged.

### 11.4 — Boundary violation tests

| # | Test | Expected | Prohibition |
|---|---|---|---|
| B-01 | Attempt direct JDBC connection to another service's DB | Connection fails — RDS security groups block | §2 — no cross-DB |
| B-02 | Attempt RestClient call bypassing HttpRoutingPublisher | 403 from receiving service | §2 — no direct HTTP |
| B-03 | Attempt to publish event not owned by CLS | Event Authority guard rejects | §2 — event authority |
| B-04 | Attempt to inject raw Outbox or ApplicationEventPublisher | Build fails — CLAUDE.md Rule 9, dependency prohibited | §2 — must use ReplayAwareOutbox only |
| B-05 | Attempt to accept SYSTEM_DEACTIVATION from Enforcement OS | 403 + LOG_UNAUTHORIZED_SYSTEM_DEACTIVATION | §2 — source restriction |
| B-06 | Attempt to accept customer recharge events (CUSTOMER_RECHARGE_EXPIRED) | 404 + UNLISTED_EVENT_RECEIVED | §2 — CLS only processes CSP recharge |
| B-07 | CUSTODY_CONFIRMED event arrives | 404 returned. UNLISTED_EVENT_RECEIVED logged. No state change, no audit log entry for custody. | CUSTODY_CONFIRMED not consumed by CLS in v1.6 (deferred to vNext per CLS-B3). |

### 11.5 — Schema invention tests

| # | Test | Expected |
|---|---|---|
| S-01 | State store contains no fields beyond §9.1 | Schema diff = zero unlisted fields |
| S-02 | Service publishes no events beyond §4 | Event registry diff = zero unlisted events |
| S-03 | Service exposes no endpoints beyond §5 and §6 | API surface diff = zero unlisted endpoints |
| S-04 | State machine contains exactly 6 states | State enum = exactly 6 values |
| S-05 | No unlisted inbound event handlers | Endpoint mapping diff = zero unlisted handlers |
| S-06 | No unlisted dependencies | Dependency diff = zero |
| S-07 | Event authority validation for all CANONICAL events | Emitter match = 100% per ESR |
| S-08 | Replay safety classification enforced on all events | Classification coverage = 100% |
| S-09 | Internal event isolation: CL_STATE_CHANGED, PAUSE_DURATION_EXCEEDED, INSTALLATION_FAILED (timer), DEACTIVATION_COMPLETE do NOT appear in outbox_records. Not registered in routing registry. | Internal event outbox_records row = zero. Routing registry entry for CL_STATE_CHANGED = absent. |
| S-10 | Parameter access: service reads only P74, P75, P76, P77, P78, P79, P80. No P174. | Config access diff = zero unlisted parameters. P174 absent from CLS config. |
| S-11 | No raw Outbox or ApplicationEventPublisher injection in codebase | grep result = zero (prohibited per §2B) |

**S-CLS-01:** No CUSTOMER_RECHARGE events consumed. Zero handlers for CUSTOMER_RECHARGE_CONFIRMED/EXPIRED.

### 11.6 — Authorization tests

| # | Test | Expected |
|---|---|---|
| A-01 | Unauthorized service call | ServiceAuthorizationFilter returns 403. LOG_UNAUTHORIZED_INBOUND. |
| A-02 | Missing or invalid mTLS identity | 403 returned. Permit.io PDP denies. |
| A-03 | allocation-svc to POST /connections/allocation-accepted | Passes. Handler executes. |
| A-04 | Authorized service to unmapped endpoint | 404. UNLISTED_EVENT_RECEIVED. |
| A-05 | recharge-validator-svc to POST /connections/recharge-expired | Passes. Handler executes. |
| A-06 | exit-svc to POST /connections/system-deactivation | Passes. Handler executes. |
| A-07 | custody-svc to POST /connections/custody-confirmed | 404 returned. UNLISTED_EVENT_RECEIVED. No handler exists (CUSTODY_CONFIRMED deferred to vNext). |

### 11.7 — Cross-Service Chain Integration Tests

| Chain # | Chain Name | Test Cases | This Service's Role |
|---|---|---|---|
| Chain 1 | Connection Creation to Activation | 1.1: CONNECTION_REQUEST -> CL_CONNECTION_REQUESTED. 1.2: ALLOCATION_ACCEPTED -> T1. 1.3: INSTALLATION_COMPLETE -> CL_CONNECTION_ACTIVATED. | CLS receives request, consumes ALLOCATION_ACCEPTED from DAS, processes install complete, emits CL_CONNECTION_ACTIVATED. |
| Chain 2 | CSP Recharge Lifecycle | 2.1: RECHARGE_EXPIRED -> CL_CONNECTION_PAUSED. 2.2: RECHARGE_CONFIRMED -> CL_CONNECTION_ACTIVATED(RESUME). | Consumes RECHARGE_CONFIRMED/EXPIRED from RV. Emits CL_CONNECTION_ACTIVATED/PAUSED. |
| Chain 3 | User-Initiated Deactivation | 3.1: USER_DEACTIVATION_REQUEST -> CL_DEACTIVATION_INITIATED. 3.2: DEACTIVATION_COMPLETE -> CL_CONNECTION_DEACTIVATED. | Processes deactivation request, emits CL_DEACTIVATION_INITIATED. Processes completion, emits CL_CONNECTION_DEACTIVATED. |
| Chain 4 | System-Initiated Deactivation (Exit OS) | 4.1: SYSTEM_DEACTIVATION (from XS) -> CL_DEACTIVATION_INITIATED. 4.2: DEACTIVATION_COMPLETE -> CL_CONNECTION_DEACTIVATED. | Consumes SYSTEM_DEACTIVATION from XS, emits CL_DEACTIVATION_INITIATED. |
| Chain 5 | Install Failure and Retry | 5.1: INSTALLATION_FAILED -> CL_STATE_CHANGED(PENDING_INSTALL -> REQUESTED, entry_reason=RETRY). 5.2: Re-allocation via DAS. | Processes install failure, transitions back to REQUESTED with retry count. |
| Chain 6 | CSP Reassignment | 6.1: REASSIGNMENT_COMPLETE -> CL_CSP_CHANGED. | Consumes REASSIGNMENT_COMPLETE from DAS, updates csp_id, emits CL_CSP_CHANGED. No state transition. |
| Chain 7 | Pause Duration Exceeded | 7.1: RECHARGE_EXPIRED -> PAUSED. 7.2: P76 timeout -> PAUSE_DURATION_EXCEEDED (INTERNAL). 7.3: CL_DEACTIVATION_INITIATED. | Self-consumes PAUSE_DURATION_EXCEEDED via @EventListener, transitions PAUSED to PENDING_DEACTIVATION. |
| Chain 9 | Exit Lifecycle | 9.1-9.8 per Chain Integration Test Spec. | Consumes SYSTEM_DEACTIVATION from XS. Emits CL_DEACTIVATION_INITIATED, CL_CONNECTION_DEACTIVATED. |

### 11.8 — Execution-Layer Tests (namastack-outbox v2.1)

> These tests prove distributed execution correctness under namastack-outbox. They are separate from business logic tests. All 14 categories required.

| Test ID | Category | What it proves |
|---|---|---|
| EX-CLS-01 | Retry duplication | Same ALLOCATION_ACCEPTED delivered twice (namastack retry) -> first processes normally, second hits processed_events dedup -> HTTP 200, no double state change, no duplicate outbox_records row |
| EX-CLS-02 | outbox_records for CANONICAL | CL_CONNECTION_ACTIVATED emitted -> assert exactly one outbox_records row with correct payload (connection_id, activation_source, etc.) in same transaction as state write |
| EX-CLS-03 | outbox_records NOT for INTERNAL | CL_STATE_CHANGED emitted on T1-T11 -> assert zero outbox_records rows for CL_STATE_CHANGED. PAUSE_DURATION_EXCEEDED, INSTALLATION_FAILED (timer), DEACTIVATION_COMPLETE -> assert zero outbox_records rows each. |
| EX-CLS-04 | Replay suppression | Set ReplayModeContext.isReplay() = true. Trigger T2 (INSTALLATION_COMPLETE). Assert: state mutation occurred (PENDING_INSTALL -> ACTIVE), zero outbox_records rows written, zero HTTP dispatches. |
| EX-CLS-05 | COMMAND skip during replay | Set replay mode. Deliver SYSTEM_DEACTIVATION (COMMAND class). Assert: REPLAY_SKIPPED in processed_events, zero state change, zero outbox_records row. |
| EX-CLS-06 | Late event HTTP 200 | Deliver ALLOCATION_ACCEPTED with event_timestamp < last_processed_timestamp for connection_id. Assert: HTTP 200 returned, processed_events status = FAILED (LATE_EVENT_REJECTED), zero state change. Verify namastack-outbox marks event as completed (not retried). |
| EX-CLS-07 | CorrelationFilter MDC | Deliver routed event with X-Correlation-Id header. Assert: MDC.get("correlationId") populated correctly before handler executes. Assert: MDC.get("traceId") NOT overwritten with correlation value. |
| EX-CLS-08 | WiomOutboxContextProvider | Trigger T2 in transaction with correlation_id = "test-corr-123". Assert: after commit, when @OutboxEventHandler fires on polling thread, MDC.get("correlationId") = "test-corr-123" (context bridged across async boundary). |
| EX-CLS-09 | Permit.io deny | Call POST /connections/system-deactivation from service other than exit-svc. Assert: 403 returned, LOG_UNAUTHORIZED_INBOUND, zero state change. |
| EX-CLS-10 | Data capture at schedule time | Trigger T2 (INSTALLATION_COMPLETE). Assert: outbox_records payload contains real connection_id, csp_id, activation_source values — not null, not placeholder. Data is captured within @Transactional, not on polling thread. |
| EX-CLS-11 | Ordering buffer | Deliver RECHARGE_CONFIRMED (T=100) then RECHARGE_EXPIRED (T=90) for same connection_id. Assert: buffer holds RECHARGE_CONFIRMED, processes RECHARGE_EXPIRED first (T=90 < T=100), then RECHARGE_CONFIRMED in correct order. |
| EX-CLS-12 | Ingress canonical emission | Submit INSTALLATION_COMPLETE via IngressController. Assert: state changes (PENDING_INSTALL -> ACTIVE) AND one outbox_records row for CL_CONNECTION_ACTIVATED. Fail test if state changed but no outbox row (CEF §5.4 canonical emission rule). |
| EX-CLS-13 | snake_case config | Serialize every CLS event record (ConnectionActivated, ConnectionPaused, DeactivationInitiated, etc.) via ObjectMapper. Assert: all JSON keys are snake_case. Fail build if any camelCase key appears. |
| EX-CLS-14 | No direct Outbox injection | Grep/scan entire CLS codebase. Assert: zero instances of raw `Outbox` injection or `ApplicationEventPublisher` autowiring. Only `ReplayAwareOutbox` permitted. |

### 11.9 — Adversarial Scenarios (CLS — per Part G)

| # | Scenario | What Happens | Invariant That Prevents Damage | Test Verification |
|---|---|---|---|---|
| ADV-01 | Events arrive out of lifecycle order (e.g., RECHARGE_EXPIRED arrives during PENDING_INSTALL) | State guard rejects: connection is not ACTIVE, so T4 guard fails. Return 422 + LOG_GUARD_VIOLATION. No state change. | INV-CLO-01. State machine guards check current_state before applying transition. | Send RECHARGE_EXPIRED to PENDING_INSTALL connection. Assert 422 returned, state unchanged, no event emitted. |
| ADV-02 | Duplicate INSTALLATION_COMPLETE with different verification payloads | First processes normally (T2). Second hits idempotency check (event_id in processed_events). Return 200 + LOG_DUPLICATE_EVENT_DISCARDED. If different event_id but same connection_id: state guard rejects — connection is ACTIVE, not PENDING_INSTALL. Return 422. | INV-CLO-01 + processed_events idempotency. | (a) Same event_id twice — assert second is 200 no-op. (b) Different event_id for already-ACTIVE connection — assert 422. |
| ADV-03 | CUSTODY_CONFIRMED arrives (event no longer consumed) | No handler exists. HTTP dispatch to POST /connections/custody-confirmed returns 404 + UNLISTED_EVENT_RECEIVED. No state change, no field write. | §5 AGENT RULE: unlisted endpoints return 404. CUSTODY_CONFIRMED deferred to vNext (§12 CLS-B3). | Send CUSTODY_CONFIRMED to CLS. Assert 404 returned. Assert no state change, no audit log entry. |

---

## §12 — Open Issues

| Issue ID | Section | Description | Blocking? | Assumption | Resolution |
|---|---|---|---|---|---|
| CLS-B3 | §3, §4, §5, §9 | DEFERRED: CUSTODY_CONFIRMED consumption and early-completion T8 path deferred to vNext. In v1.6, CLS does not consume CUSTODY_CONFIRMED at all — no HTTP endpoint, no handler, no inbound payload definition. T8 fires only on P77 timeout. To reintroduce: (1) PS must emit a canonical compensation-completion event registered in ESR; (2) ACS CUSTODY_CONFIRMED contract must be re-registered as a CLS consumed event in ESR; (3) CLS must add handler, endpoint, schema fields, and gate logic in a single coordinated amendment. Until all three exist, T8 remains timeout-governed only. P77 backstop guarantees terminal state. | No (deferred to vNext) | T8 timeout-only is safe — P77 backstop guarantees terminal state. | Deferred — vNext amendment when PS compensation-completion contract and ACS custody contract are both ESR-registered. |

**Section status:**
- [x] All blocking issues resolved
- [x] CLS-B3 logged as deferred (non-blocking)
- [x] All temporary assumptions approved

---

## §13 — Template Gate Condition Verification

All 14 gate conditions verified against merged spec:

- [x] §12 is CLEAR — no blocking open issues remain
- [x] No placeholder text remains anywhere in the document
- [x] No bracketed fill markers remain
- [x] Every §8 failure row has structured log code
- [x] Every §1 invariant has enforcement mechanism and violation pattern
- [x] §2C Approved Inputs complete — all input types listed with self-consumed events documented
- [x] §2C Timer Detail complete (4 timers, 30-min intervals for P76/P77)
- [x] §3.4 Parameter Bindings lists all 7 SPR parameters (P74-P80). P174 confirmed removed.
- [x] Every §4 event has Classification (CANONICAL/INTERNAL), emit mechanism (replayAwareOutbox.schedule() or @EventListener), and Replay safety (REPLAY-SAFE)
- [x] Every §5 consumed event has State derivation (SEQUENCE-DEPENDENT/TRUTH-DERIVED) and Semantic validation
- [x] Every §5 endpoint has authorization check (Permit.io PDP, X-Source-Service = metadata only)
- [x] Every §5 endpoint has idempotency check (event_id, partition_key=connection_id)
- [x] §9.5 Flyway migrations listed with file names (V7 for outbox_records added)
- [x] §11.7 Chain test coverage declared
- [x] §11.8 Execution-layer tests added (14 categories, CLS-specific IDs EX-CLS-01 through EX-CLS-14)
- [x] §2D Execution Semantics present with all 7 subsections

---

## §14 — Version History

| Version | Date | Changes |
|---|---|---|
| v1.0 | March 20, 2026 | Initial build spec (SD1). CL OS v1.3 LOCKED. Template v2.4. |
| v1.1 | March 20, 2026 | Consultant review round 1: 7 fixes. |
| v1.2 | March 20, 2026 | Consultant review round 2: CL_STATE_CHANGED routing prohibition; INSTALLATION_FAILED/DEACTIVATION_COMPLETE timer variants folded into single event names; REQUEST_EXPIRED full payload; truth-derived state derivation principle. |
| v1.3 | March 21, 2026 | Merge of SD's v1.2 (base) + Mukul's v1.0 (detail). 5 binding decisions applied. |
| v1.4 | March 22, 2026 | Step 1.5 consultant review fixes (4 blockers + 1 NB). CLS-B1 through CLS-B4. CLS-NB1. 3 adversarial scenarios added. |
| v1.5 | March 23, 2026 | Part B: CUSTODY_CONFIRMED full removal + Part C: intra-spec fixes. §12 CLS-B3 expanded with deferral note. §8 ALLOCATION_ACCEPTED for DEACTIVATED changed 422->200. §3.2 precedence scope clarification added. |
| v1.6 | March 27, 2026 | **Execution-layer migration: Spring Modulith -> namastack-outbox v2.1 (CEF v2.0).** Business behavior IDENTICAL. Changes: (1) §2D Execution Semantics added (7 subsections — event lifecycle, consumer rules, producer rules, replay rules, HTTP response semantics, ingress lifecycle, async invariant). (2) §2B dependency list updated: ReplayAwareOutbox, CorrelationFilter, WiomOutboxContextProvider, Permit.io PDP, AWS Glue Schema Registry added; Spring ApplicationEventPublisher added to prohibited; raw Outbox added to prohibited. (3) CEF implementation reference added after §0. (4) §5 linkage note added — handlers reference §2D. (5) Idempotency keys normalized to (event_id, partition_key=connection_id) throughout §5 and §7. (6) correlationId source fixed in all §4 event payloads: MDC.get("correlationId") per CEF v2.0 §9, NOT Micrometer traceId. (7) INTERNAL events (CL_STATE_CHANGED, PAUSE_DURATION_EXCEEDED, INSTALLATION_FAILED timer, DEACTIVATION_COMPLETE timer) verified: emit mechanism = @EventListener, must NOT enter outbox_records. (8) §9.3 rewritten: event_publication and event_publication_archive replaced by outbox_records (namastack-managed). (9) §9.4 processed_events schema aligned to CEF v2.0 §4.2 standard with 5 status values. (10) §9.5 Flyway V7 added for outbox_records. (11) §10 recovery updated: namastack-outbox retry model, continuous polling (not restart-only), retry exhaustion handling added. (12) §11.8 execution-layer tests added (14 categories, EX-CLS-01 through EX-CLS-14). (13) Vocabulary: publishEvent() -> replayAwareOutbox.schedule() (except INTERNAL events), Spring Modulith -> namastack-outbox, event_publication -> outbox_records, retries-on-restart -> retries-per-configured-policy. (14) Cover page: Backend Architecture v2.0 -> v2.1, CEF version added, AGENT RULE updated. (15) §2 boundary prohibition updated: publishEvent() -> replayAwareOutbox.schedule(); raw Outbox injection added as prohibited. (16) csp_id added to connection_audit_log per CEF v2.0 §6.3. (17) §11.9 renamed from §11.8 Adversarial Scenarios (slot taken by new execution-layer tests). Migrated by: Agent 1 (Migrator) — March 27, 2026. |

---

## Sign-Off

| Role | Name | Date | Status |
|---|---|---|---|
| System Designer (author) | Claude (SD1) | March 20, 2026 | Signed |
| System Designer (cross-review + merge) | Mukul | March 21, 2026 | Signed |
| Cross-review | _______________ | _______________ | Pending |
| Architecture Governor (Satyam) | | | Pending |

**Spec status on sign-off:** DRAFT — PENDING SATYAM SIGN-OFF

---

## No Invention Declaration (MANDATORY — Hard Gate)

> I confirm that this build spec does not introduce, modify, or redesign any OS-level behaviour. Every state, transition, event, guard, and parameter in this spec has direct authority in Connection Lifecycle OS v1.3 (LOCKED). This v1.6 migration changes ONLY execution mechanics (outbox model, retry model, auth pattern, idempotency key format). No business behavior was added, removed, or reinterpreted.

**Signed:** Mukul (SD1) | **Date:** 2026-03-24 (original)
**Migration:** Agent 1 (Migrator) | **Date:** 2026-03-27

---

## OS -> Spec Trace Table (MANDATORY — Template v2.5)

> CLS implements the connection lifecycle state machine — 6 states, 11 transitions, emitted events, 7 parameters. Trace covers all OS-mandated elements.

| Spec Element | Spec Section | OS Clause Reference | Trace Status |
|---|---|---|---|
| State: REQUESTED | §3.1 | CL OS v1.3 §4.1 | TRACED |
| State: PENDING_INSTALL | §3.1 | CL OS v1.3 §4.1 | TRACED |
| State: ACTIVE | §3.1 | CL OS v1.3 §4.1 | TRACED |
| State: PAUSED | §3.1 | CL OS v1.3 §4.1 | TRACED |
| State: PENDING_DEACTIVATION | §3.1 | CL OS v1.3 §4.1 | TRACED |
| State: DEACTIVATED | §3.1 | CL OS v1.3 §4.1 | TRACED |
| Transition: T1 (REQUESTED -> PENDING_INSTALL) | §3.2 | CL OS v1.3 §4.2 | TRACED |
| Transition: T2 (PENDING_INSTALL -> ACTIVE) | §3.2 | CL OS v1.3 §4.2 | TRACED |
| Transition: T3 (PENDING_INSTALL -> REQUESTED) | §3.2 | CL OS v1.3 §4.2 | TRACED |
| Transition: T4 (ACTIVE -> PAUSED) | §3.2 | CL OS v1.3 §4.2 | TRACED |
| Transition: T5 (PAUSED -> ACTIVE) | §3.2 | CL OS v1.3 §4.2 | TRACED |
| Transition: T6 (ACTIVE -> PENDING_DEACTIVATION) | §3.2 | CL OS v1.3 §4.2 | TRACED |
| Transition: T7 (PAUSED -> PENDING_DEACTIVATION) | §3.2 | CL OS v1.3 §4.2 | TRACED |
| Transition: T8 (PENDING_DEACTIVATION -> DEACTIVATED) | §3.2 | CL OS v1.3 §4.2 | TRACED |
| Transition: T9 (REQUESTED -> DEACTIVATED) | §3.2 | CL OS v1.3 §4.2 | TRACED |
| Transition: T10 (REQUESTED -> PENDING_DEACTIVATION) | §3.2 | CL OS v1.3 §4.2 | TRACED |
| Transition: T11 (PENDING_INSTALL -> PENDING_DEACTIVATION) | §3.2 | CL OS v1.3 §4.2 | TRACED |
| Emitted: CL_CONNECTION_REQUESTED | §4 | CL OS v1.3 §7.2 | TRACED |
| Emitted: CL_STATE_CHANGED | §4 | CL OS v1.3 §7.2 | TRACED |
| Emitted: CL_CONNECTION_ACTIVATED | §4 | CL OS v1.3 §7.2 | TRACED |
| Emitted: CL_CONNECTION_PAUSED | §4 | CL OS v1.3 §7.2 | TRACED |
| Emitted: CL_DEACTIVATION_INITIATED | §4 | CL OS v1.3 §7.2 | TRACED |
| Emitted: CL_CONNECTION_DEACTIVATED | §4 | CL OS v1.3 §7.2 | TRACED |
| Emitted: CL_CSP_CHANGED | §4 | CL OS v1.3 §7.2 | TRACED |
| Parameter P74 | §3.4 | CL OS v1.3 §6.1 | TRACED |
| Parameter P75 | §3.4 | CL OS v1.3 §6.1 | TRACED |
| Parameter P76 | §3.4 | CL OS v1.3 §6.1 | TRACED |
| Parameter P77 | §3.4 | CL OS v1.3 §6.1 | TRACED |
| Parameter P78 | §3.4 | CL OS v1.3 §6.1 | TRACED |
| Parameter P79 | §3.4 | CL OS v1.3 §6.1 | TRACED |
| Parameter P80 | §3.4 | CL OS v1.3 §6.1 | TRACED |

---

*CLS Build Spec v1.6 — namastack-outbox v2.1 execution layer — March 27, 2026 — Wiom Internal*
*CEF v2.0 | Backend Architecture v2.1 | ESR v2.19 | Scaffold v2.16*
