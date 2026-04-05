# Visibility OS v1.3 → v1.4 — Amendment Instructions

**Date:** March 23, 2026
**From:** Satyam (SD)
**To:** Mukul (SD1, primary), Adit (SD2, cross-review)
**Purpose:** Revise Visibility OS to match the final no-RMS distributed read architecture. The current OS references a centralized Read Model Service that no longer exists. This amendment corrects that.

**Priority:** Parallel with Phase 2 codegen. Does NOT block backend service codegen. Does block §6B read interface additions to service specs.

---

## Why This Is Needed

Visibility OS v1.3 says:
- "visibility is produced as read model projections"
- "served by Read Model Service (RMS)"
- "suppression is enforced in the read model layer / RMS"

The actual architecture says:
- No RMS exists
- Each service exposes its own read endpoints
- Gateway composes multi-service screens
- Gateway applies suppression

The OS is factually wrong. Every reference to RMS is now a contradictory statement. This must be fixed before any service spec can write §6B (read interface) against it.

---

## What Changes (7 Categories)

### 1. Remove All RMS References

**Search for and resolve every occurrence of:**
- "Read Model Service"
- "RMS"
- "projection layer" (when meaning RMS)
- "read model projections"
- "RMS failure"
- "RMS may now be built against this locked version"

**Replace with the correct distributed model:**

| Old concept | New concept |
|---|---|
| Read Model Service | Per-service read endpoints + gateway composition |
| "served via RMS" | "served via per-service read APIs governed by the Service Read API Standard" |
| "RMS determines projection state" | "Each service self-declares data_freshness in standard response envelope" |
| "projection layer / RMS" | "gateway composition/suppression layer" |
| "RMS spec may now be built" | "Per-service §6B read interfaces and gateway contract may now be built" |

**Zero RMS references may remain in the locked document** except in version history (documenting the change).

---

### 2. Rewrite §7.2 (Writes-To / Output Model)

**Current:** Visibility OS produces read model projections served via RMS.

**Replace with:**

> "Visibility OS emits no events to the OS event bus. Visibility OS governs:
> - What each service may expose through its read endpoints (field-level visibility matrix)
> - What freshness metadata must be declared (standard envelope contract)
> - What the gateway may compose into multi-service screens
> - What must be suppressed before reaching each actor type (role-based suppression rules)
>
> Visibility OS is a policy document. Implementation is distributed across per-service §6B read interfaces and the gateway composition/suppression contract."

---

### 3. Rewrite VM Rules (VM-01 through VM-07)

Split into two clear rule categories:

**Category A — Service Read Rules:**

| Rule | Statement |
|---|---|
| VM-SR-01 | No cross-service database reads. Each service exposes only its own data through its own read endpoints. |
| VM-SR-02 | No side effects on GET. Read endpoints must not trigger state changes, emit events, or write to any store. |
| VM-SR-03 | No business logic beyond aggregation. Read endpoints return current state. They do not compute derived values or apply transformation. |
| VM-SR-04 | Every read endpoint returns the standard response envelope: `data_freshness` (LIVE/STALE/COMPUTING), `last_updated_at`, `service`, `version`. |
| VM-SR-05 | Services return all fields they own. Services do not apply role-based suppression — that is the gateway's responsibility. |

**Category B — Gateway Visibility Rules:**

| Rule | Statement |
|---|---|
| VM-GW-01 | Gateway composes multi-service screens by calling each contributing service's read endpoint separately. |
| VM-GW-02 | Gateway applies suppression after receiving service response, before forwarding to the actor. Suppression rules are centralized in gateway config, not duplicated in each service. |
| VM-GW-03 | Gateway handles partial failure: if one contributing service is unavailable or STALE, the composed response includes available data with a degradation indicator for the missing/stale section. The gateway does not block the entire response. |
| VM-GW-04 | Gateway propagates actor role from auth token. Each suppression rule is keyed on actor role + field. |
| VM-GW-05 | Fields marked "permanent suppression" in the visibility matrix are never exposed regardless of role. (e.g., allocation routing internals, internal scoring weights) |

**Preserve the existing visibility matrix content** (which fields are exposed/suppressed for which actor) — just reclassify the enforcement location from RMS to gateway.

---

### 4. Update Freshness Semantics

**Current OS uses:**
- `projection_timestamp`
- `projection_state` = LIVE / STALE / UNAVAILABLE

**Replace with standard envelope terms:**
- `last_updated_at`
- `data_freshness` = LIVE / STALE / COMPUTING

**Mapping:**

| Old term | New term | Notes |
|---|---|---|
| projection_timestamp | last_updated_at | Timestamp of last state-changing event processed by the service for this entity |
| LIVE | LIVE | Data current within staleness threshold |
| STALE | STALE | Data behind by more than staleness threshold |
| UNAVAILABLE | Removed | Gateway handles this — if service is down, gateway returns degradation indicator, not a freshness state |
| (none) | COMPUTING | New — service is in the middle of processing a state transition. Data may be temporarily inconsistent. |

**Update all P-parameters (P81-P87)** that reference old freshness terms to use new terms. Thresholds stay the same — only the naming changes.

---

### 5. Rewrite §6.3 Downstream Dependencies

**Current:** Lists CSP App, Ops Dashboard, Strategy reporting as consumers of RMS projections.

**Replace with:**

| Consumer | How it accesses visibility data |
|---|---|
| CSP App | Via gateway → gateway calls per-service read endpoints → gateway applies CSP-role suppression → returns composed response |
| Customer App | Via gateway → gateway calls per-service read endpoints → gateway applies customer-role suppression → returns composed response |
| Ops Dashboard | Via gateway → gateway calls per-service read endpoints → gateway applies ops-role suppression (minimal suppression) → returns composed response |
| Strategy / Reporting | May call service read APIs directly for batch/analytical use. Not through gateway composition. Subject to service-level authorization. |
| Internal services | Must NOT use read endpoints for operational decisions. Services communicate via events, not by reading each other's read APIs. Read endpoints are for human-facing surfaces only. |

---

### 6. Rewrite Failure Modes

**Remove:** FM-VIS-05 "Read Model Service failure" and any RMS-specific failure modes.

**Add these distributed failure modes:**

| ID | Failure Mode | Response |
|---|---|---|
| FM-VIS-01 | Service read endpoint unavailable | Gateway returns partial response with degradation indicator for missing section. Other services' data still shown. |
| FM-VIS-02 | Service returns data_freshness = STALE | Gateway includes staleness indicator in composed response. Actor sees data with "last updated X minutes ago" notice. |
| FM-VIS-03 | Service returns data_freshness = COMPUTING | Gateway includes "updating..." indicator. Actor sees previous state with transition notice. |
| FM-VIS-04 | Gateway suppression misconfiguration | Fail closed — if suppression rules cannot be loaded, gateway returns empty response for the affected section with error indicator. Never expose unsuppressed data on config failure. |
| FM-VIS-05 | Unauthorized field leakage in gateway response | Gateway must validate that no suppressed field appears in the final response. This is a post-composition check, not just pre-composition filtering. |
| FM-VIS-06 | One contributing service stale while composed screen renders | Gateway renders available data, marks stale section, does not block. Actor can refresh individual sections. |

---

### 7. Update Lock Status and Wave Rationale

**Remove:** "RMS spec may now be built against this locked version."

**Replace with:**

> "Visibility OS v1.4 is locked as the governing policy contract for:
> - Per-service §6B read interfaces (what each service exposes)
> - Gateway suppression/composition behavior (what actors see)
> - Visibility field exposure rules (the visibility matrix)
> - Freshness declaration standard (standard envelope contract)
>
> No §6B read interface section may be written for any service spec until this OS is locked."

---

## What Does NOT Change

These stay intact — preserve them:

| Element | Status |
|---|---|
| Visibility matrix (field-level exposed/suppressed per actor) | Content unchanged. Enforcement location moves from RMS to gateway. |
| Role-based visibility rules | Content unchanged. |
| Permanent suppression principles (allocation internals, scoring weights) | Unchanged. |
| Visibility rationale and trust boundaries | Unchanged. |
| Upstream source authority declarations | Unchanged. |
| Latency thresholds P81-P87 | Values unchanged. Naming updated to new freshness terms. |

---

## Residue Check (Run Before Locking)

Search the full document for every occurrence of these strings. Each must be resolved:

- "Read Model Service" (must be removed or replaced)
- "RMS" (must be removed except in version history)
- "projection layer" when meaning RMS (replace with "gateway" or "per-service read")
- "read model projections" (replace with "service read responses" or "gateway-composed responses")
- "projection_timestamp" (replace with "last_updated_at")
- "projection_state" (replace with "data_freshness")
- "UNAVAILABLE" as a freshness state (removed — gateway handles this)

**Zero unresolved hits before lock.**

---

## Deliverables

| # | Deliverable | Owner | Depends on |
|---|---|---|---|
| 1 | Visibility OS v1.4 (amended) | Mukul drafts → Satyam signs → lock | Nothing — start now |
| 2 | Visibility Read Crosswalk | Adit creates after v1.4 locks | v1.4 locked |
| 3 | §6B per service spec | Mukul/Adit during codegen | v1.4 locked + Read Interface Instructions |
| 4 | Gateway composition/suppression contract | TBD (product + engineering) | v1.4 locked + §6B complete |

---

## Sequence

```
Now (parallel with Phase 2 codegen):
  Mukul drafts Visibility OS v1.4
  → Satyam reviews + signs
  → Lock v1.4

After v1.4 locks:
  Adit creates Visibility Read Crosswalk
  → Maps every visibility surface to owning service + endpoint + fields

During codegen (after v1.4 locks):
  Each service spec gets §6B per Read Interface Instructions
  → Cross-verified against Visibility OS v1.4 matrix

After codegen (§6B complete):
  Gateway contract drafted
  → Suppression rules, composition rules, partial failure behavior
```

**Codegen for write-side (event handlers, state machines, commands) proceeds now. §6B is added to each spec as a second pass once v1.4 is locked.**

---

## No Invention Rule

Same as all other OS work:
- §6B per service must translate Visibility OS v1.4 policy, not invent it
- If a field's visibility status is unclear in v1.4, flag as OI — do not decide at spec layer
- If a read endpoint needs data not in the service's §3.3 state store, that's a spec gap — do not add fields to serve the read endpoint

---

*Visibility OS v1.4 Amendment Instructions | March 23, 2026 | Wiom Internal*
