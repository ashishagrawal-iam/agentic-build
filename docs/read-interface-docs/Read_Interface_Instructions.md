# §6B Read Interface — Service Build Spec Addition Instructions

**Date:** March 23, 2026
**From:** Satyam (SD)
**To:** Mukul (SD1), Adit (SD2)
**Purpose:** Every service that exposes data to CSP App, Ops Dashboard, or any external consumer must add a §6B Read Interface section to its build spec. This replaces the retired RMS (Read Model Service) architecture with per-service read endpoints + gateway composition.

---

## Why This Exists

We removed the centralized Read Model Service (RMS). Previously, all read/visibility logic lived in one service. Now each service owns its own read endpoints, and the gateway composes multi-service screens.

This means every service build spec needs a new section — §6B — defining what data it exposes, to whom, and with what freshness guarantees. Without §6B, engineers will invent read endpoints ad-hoc, suppression won't be consistent, and the gateway won't know what to compose.

---

## When To Do This

**Not now. During codegen, not before.**

Phase 2 codegen starts on the write-side (event handlers, state machines, commands). §6B is added to each spec during build, referencing Visibility OS v1.4 once it's locked.

**Sequence:**
1. Visibility OS v1.3 → v1.4 revision (parallel with codegen — Satyam will assign)
2. Once v1.4 is locked → §6B added to each affected service spec
3. §6B follows the Service Read API Standard

**Do not write §6B before Visibility OS v1.4 is locked.** You'd be writing against a contradictory OS (v1.3 still references RMS). Rule 15 applies — spec follows OS, not the other way around.

---

## Which Specs Need §6B

| Service | Why it needs read endpoints | Primary consumers |
|---|---|---|
| **CLS** | Connection status, connection history per customer | CSP App (CSP view), Customer App (customer view), Ops Dashboard |
| **DAS** | Allocation status, zone supply state, CSP assignment details | Ops Dashboard, Strategy reporting |
| **PS** | Wallet balance, settlement status, withdrawal status, deposit balance | CSP App, Ops Dashboard |
| **CS** | Compensation posture, bonus entitlement, support disbursement status | CSP App, Ops Dashboard |
| **QS** | Quality state, SLA scores, evaluation history | CSP App, Ops Dashboard, Strategy reporting |
| **ES** | Enforcement posture, violation history, capability reset status | Ops Dashboard |
| **ACS** | Custody status, device assignment, liability state | Ops Dashboard |
| **SRS** | Complaint status, task status, resolution history | CSP App (CSP view), Customer App (customer view), Ops Dashboard |
| **CIS** | Intervention status, recovery progress, taper state | Ops Dashboard |
| **XS** | Exit status, exit stage, settlement progress | Ops Dashboard |
| **ONB** | Onboarding status, evaluation result, re-entry eligibility | Ops Dashboard |
| **CAES** | Customer access/entitlement state per connection | Customer App, Ops Dashboard |
| **CCS** | Zone capacity, zone health, redundancy state | Ops Dashboard, Strategy reporting |

**RV and CRV** are validators — they process and emit, they don't typically expose read endpoints. Skip unless a read need is identified.

---

## What Goes In §6B

Every §6B section must contain these subsections. No less. Use this as template.

### 6B.1 — Read Endpoints

For each endpoint:

| Field | What to specify |
|---|---|
| Path | GET /[service]/[resource] (e.g., GET /payments/wallet/{csp_id}) |
| Actor | Who can call it — CSP App, Customer App, Ops Dashboard, internal service |
| Authorization | Role-based access control. Which roles see which fields. |
| Response fields | Exhaustive list of fields returned. No undocumented fields. |
| Suppressed fields | Fields that exist in the data store but are NOT returned to this actor. Reference Visibility OS suppression rules. |
| Freshness contract | Must include `data_freshness` (LIVE / STALE / COMPUTING) and `last_updated_at` in standard envelope. |
| Pagination | If list endpoint — page size, sort order, cursor/offset. |

### 6B.2 — Suppression Rules

For each field that is suppressed for any actor:

| Field | Suppressed for | Reason | Visibility OS reference |
|---|---|---|---|
| e.g., allocation_score | CSP App | Routing internals — permanent suppression | VM-03 |
| e.g., enforcement_history | Customer App | CSP-internal governance | VM-05 |

**Rule:** Suppression is applied at the gateway layer, not in the service response. The service returns all fields it owns. The gateway strips suppressed fields based on actor role before forwarding to the app. §6B documents what the service returns and what the gateway suppresses — both sides of the contract.

### 6B.3 — Freshness Declaration

| Field | Value |
|---|---|
| Freshness source | How the service determines data_freshness (e.g., last event timestamp vs current time, configurable staleness threshold) |
| Staleness threshold | P-parameter reference — after how many seconds/minutes does data_freshness = STALE |
| COMPUTING behavior | When does the service return COMPUTING (e.g., during active state transition, during batch processing) |

### 6B.4 — Gateway Composition Notes

For each read endpoint that participates in a composed screen (e.g., CSP Dashboard pulls from PS + CS + QS + ES):

| Screen / View | Contributing services | This service's contribution | Partial failure behavior |
|---|---|---|---|
| e.g., CSP Dashboard | PS, CS, QS, ES | Wallet balance + settlement status | If PS unavailable: show "Payment data temporarily unavailable" — do not block other service data |

---

## What §6B Must NOT Do

| Rule | Rationale |
|---|---|
| No decision logic in read endpoints | GET endpoints return current state. They may derive fields from the service's own state store (e.g., aggregated status, current posture summary, next action) but must not introduce new business rules, cross-service inference, or state-changing logic. |
| No cross-service DB reads | Each service reads only its own data store. If a composed view needs data from multiple services, the gateway calls each service separately. |
| No side effects on GET | Read endpoints must not trigger state changes, emit events, or write to any store. |
| No write endpoints in §6B | Write endpoints stay in §6 (Command Interface). §6B is read-only. |
| No suppression logic in service code | Service returns all its fields. Gateway applies suppression. Service does not filter by actor role. |
| All fields traceable to §3.3 | Every field in a §6B response must be traceable to a §3.3 state store field or a clearly defined derivation from §3.3 fields. No field may originate from external service inference, cross-service joins, or undeclared data sources. If a derived field is returned, the derivation formula and source fields must be documented in §6B. |

---

## Standard Response Envelope

Every §6B read endpoint must return this standard envelope:

```json
{
  "data": { ... },
  "metadata": {
    "data_freshness": "LIVE | STALE | COMPUTING",
    "last_updated_at": "2026-03-23T14:30:00Z",
    "service": "payment-svc",
    "version": "v1"
  }
}
```

- `data_freshness`: LIVE (current), STALE (behind by more than staleness threshold), COMPUTING (active transition in progress)
- `last_updated_at`: timestamp of last state-changing event processed by this service for this entity
- `service`: Kubernetes service name
- `version`: API version

**These terms replace the old Visibility OS v1.3 terms** (projection_timestamp, projection_state = LIVE/STALE/UNAVAILABLE). Visibility OS v1.4 will adopt these terms. Do not use the old terms.

---

## Relationship to Visibility OS v1.4

| Document | What it governs |
|---|---|
| **Visibility OS v1.4** | Policy: what's visible, what's suppressed, freshness thresholds, trust boundaries, visibility matrix |
| **§6B per service** | Implementation: exact endpoints, exact fields, exact suppression mapping, exact freshness declaration |
| **Gateway contract** (future) | Composition: how gateway assembles multi-service screens, applies suppression, handles partial failure |

§6B is the per-service implementation of Visibility OS policy. It does not invent policy — it translates it.

---

## How To Write §6B (Step by Step)

When Visibility OS v1.4 is locked and you're ready to add §6B to a service:

1. **Read Visibility OS v1.4 visibility matrix** for your service's data domain
2. **List every entity your service owns** that external actors need to see
3. **For each entity, define a GET endpoint** with path, actor, fields, freshness
4. **For each field, check the visibility matrix** — is it exposed or suppressed for each actor?
5. **Map suppressed fields** to Visibility OS VM-references
6. **Define freshness** — which P-parameter governs staleness threshold for this service
7. **Note gateway composition** — which composed screens does this endpoint contribute to
8. **Cross-verify:** no field in §6B response that isn't in §3.3 state store or a documented derivation from §3.3 fields. No field in §3.3 that's actor-visible but missing from §6B. Every derived field has its formula and source fields documented.

---

## Verification (When §6B Is Complete)

| Check | Method |
|---|---|
| Every actor-visible field has an endpoint | No field in Visibility OS matrix marked "exposed" is missing from §6B |
| Every suppressed field is documented | No field marked "suppressed" in Visibility OS is returned without suppression note |
| Standard envelope present | Every endpoint returns data_freshness + last_updated_at + service + version |
| No cross-service reads | Every endpoint queries only this service's own data store |
| No side effects | Every endpoint is GET-only, no state changes |
| No decision logic or cross-service inference | Endpoints may derive from own state store but introduce no new business rules |
| All fields traceable to §3.3 | Every response field maps to a §3.3 field or a documented derivation from §3.3 fields. No external service inference. |
| Freshness threshold parameterized | Staleness threshold references a P-parameter, not hardcoded |
| Gateway composition documented | Every endpoint that contributes to a composed screen has partial failure behavior defined |

---

*§6B Read Interface Instructions | March 23, 2026 | Wiom Internal*
