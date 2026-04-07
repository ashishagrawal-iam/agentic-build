# Master Registry-OS Discrepancy Log
## Full ESR-OS (RC-01→RC-07) + SPR-OS (PC-01→PC-05) — All 13 OSes
### ESR v2.23 + SPR v1.19

**Date:** April 7, 2026
**Total checks executed:** 13 OSes × 12 checks = 156
**Total discrepancies found:** 57

---

## Summary by OS

| OS | ESR (RC) | SPR (PC) | Total | S1 | S2 | S3 |
|---|---|---|---|---|---|---|
| Quality v1.12 | 1 | 5 | 6 | 1 | 2 | 3 |
| Compensation v2.3 | 1 | 3 | 4 | 0 | 2 | 2 |
| Enforcement v1.9 | 3 | 2 | 5 | 0 | 3 | 2 |
| Exit v1.10 | 3 | 2 | 5 | 0 | 3 | 2 |
| Payment v3.3 | 2 | 1 | 3 | 0 | 2 | 1 |
| CL v1.5 | 3 | 1 | 4 | 0 | 3 | 1 |
| SR v1.4 | 5 | 2 | 7 | 0 | 4 | 3 |
| Visibility v1.4 | 1 | 2 | 3 | 0 | 2 | 1 |
| D&A v1.7 | 5 | 4 | 9 | 0 | 5 | 4 |
| ACS v1.8 | 2 | 1 | 3 | 0 | 1 | 2 |
| CC v1.6 | 3 | 1 | 4 | 0 | 2 | 2 |
| CI v1.6 | 1 | 0 | 1 | 0 | 1 | 0 |
| CAEO v1.2 | 2 | 1 | 3 | 0 | 1 | 2 |
| **TOTAL** | **32** | **25** | **57** | **1** | **31** | **25** |

---

## S1 FINDING (1 — Critical)

### S1-QU-01: Quality OS P-number collision with SPR

Quality OS uses internal P02-P09 for its own domain threshold parameters. SPR assigns P06-P08 to Enforcement OS. When code resolves "P06" it gets different parameters depending on whether it reads Quality OS (SR breach count) or SPR (EO_PATTERN_FREQ_THRESHOLD).

**Impact:** Any shared tooling, parameter service, or cross-OS lookup will return wrong values.
**Fix:** Quality OS must use SPR-registered P-numbers (P122-P131, P177-P186) for its domain parameters, not local P02-P16. This is a documentation convention issue — the local numbering was never meant to be global, but it creates confusion.
**Decision needed:** Formally acknowledge that Quality OS P01-P18 are OS-local shorthand, NOT SPR global IDs. Add a mapping table to Quality OS that explicitly maps C-style local IDs to SPR P-numbers.

---

## S2 FINDINGS (31) — Grouped by Pattern

### Pattern 1: ESR camelCase violations (2 events)

| # | OS | Event | Fields | Action |
|---|---|---|---|---|
| 1 | CL v1.5 | RECHARGE_CONFIRMED | `detectionSource` → `detection_source` | Fix in ESR |
| 2 | SR v1.4 | COMPLAINT_RESOLUTION_SIGNAL | `lineageId`, `isReopen`, `reopenCount` | Fix in ESR |

### Pattern 2: Unregistered events in ESR (3 OSes, ~20 events)

| # | OS | Events Missing from ESR | Nature |
|---|---|---|---|
| 3 | D&A v1.7 | 11 signals: ALLOC_STOCK_CHANGE, EXPOSURE_STATE, ZONE_CONCENTRATION_ALERT, ZONE_DEMAND_PRESSURE, ZONE_SUPPLY_DEFICIT_SIGNAL, P46_BREACH_BY_CONTINUITY, SINGLE_PROVIDER_CONTINUITY_ACTIVE, EMERGENCY_OVERRIDE_*, LOW_CONVERSION_PATTERN_DETECTED | Mix of projection/internal signals — need classification |
| 4 | SR v1.4 | SRS_HEALTHY_WINDOW_CONFIRMED, ALLOCATION_UPDATED | Missing ESR registration |
| 5 | ACS v1.8 | REALLOCATION_INITIATED (consumed, not in ESR) | Missing registration |
| 6 | CC v1.6 | P46_BREACH_BY_CONTINUITY, ZONE_SUPPLY_DEFICIT_SIGNAL (consumed) | Missing registration |
| 7 | Quality v1.12 | TELEMETRY_RELIABILITY_BREACH, COMPLAINT_VOLUME_ANOMALY_FLAG, EVALUATION_CYCLE_CLOSED | Missing standalone ESR schemas (some registered, some not) |

### Pattern 3: Trigger events without ESR schemas (2 OSes)

| # | OS | Events | Nature |
|---|---|---|---|
| 8 | Enforcement v1.9 | 9 ENFORCE_TRIGGER_* events | OS contract language, routed via ENFORCEMENT_POSTURE_UPDATED |
| 9 | Exit v1.10 | 7+ EXIT_TRIGGER_* events | OS contract language, some routed via EXIT_STAGE_CHANGED |

### Pattern 4: ESR source_ref stale (5 OSes)

| # | OS | ESR Says | Should Be |
|---|---|---|---|
| 10 | CL v1.5 | CL OS v1.2 | v1.5 |
| 11 | SR v1.4 | SR OS v1.0 | v1.4 |
| 12 | Enforcement v1.9 | v1.5 (per-event) | v1.9 |
| 13 | Exit v1.10 | v1.6 (per-event) | v1.10 |
| 14 | CAEO v1.2 | CAEO v1.0 | v1.2 |

### Pattern 5: Enum value mismatches (2 events)

| # | OS | Event | OS Values | ESR Values |
|---|---|---|---|---|
| 15 | Exit v1.10 | EXIT_ABORTED.abort_reason | B1_VIABILITY_RESTORED, CSP_WITHDRAWAL | ENFORCEMENT_CLEARED, CSP_REQUESTED |
| 16 | CI v1.6 | CI_EXIT_RECOMMENDED.exit_reason | 5 values (incl AT_RISK_PERSISTENCE_EXCEEDED, INTERVENTION_DURATION_EXCEEDED, QUALITY_SIGNAL_TIMEOUT) | 3 values (uses INTERVENTION_FAILED instead) |

### Pattern 6: ESR consumer list gaps (3 OSes)

| # | OS | Event | Issue |
|---|---|---|---|
| 17 | SR v1.4 | CL_CONNECTION_DEACTIVATED | SRS not in consumer list |
| 18 | CAEO v1.2 | CL_DEACTIVATION_INITIATED | CAES not in consumer list |
| 19 | CL v1.5 | DEVICE_DEPLOYED | Not registered as named ESR event |

### Pattern 7: SPR parameter orphans/gaps (5 OSes)

| # | OS | Parameter | Issue |
|---|---|---|---|
| 20 | Quality v1.12 | P10-P14, P16 | In OS parameter table but not in SPR under Quality OS |
| 21 | Compensation v2.3 | C07 (Rate Card Version) | In OS but not in SPR |
| 22 | Exit v1.10 | Workflow Evasion grace (72h) | No dedicated SPR parameter |
| 23 | Visibility v1.4 | P88, P164 | In OS body text but missing from OS §5 parameter table |
| 24 | D&A v1.7 | P187, P191 | In SPR but missing from D&A OS §5 parameter table |

### Pattern 8: D&A P55-P58 collision (still in OS text)

| # | OS | Issue |
|---|---|---|
| 25 | D&A v1.7 | OS §5 still uses P55-P58 for its own params. SPR reassigned to P193-P196. OS text not updated. |

### Pattern 9: SPR default mismatches (2)

| # | OS | Param | OS Default | SPR Default |
|---|---|---|---|---|
| 26 | SR v1.4 | P100 | 3 | 2 |
| 27 | Payment v3.3 | P202 | 02:00 IST | 00:00 UTC |

### Pattern 10: Payload field name mismatches (3)

| # | OS | Event | OS Field | ESR Field |
|---|---|---|---|---|
| 28 | Payment v3.3 | BANK_ACCOUNT_ADDED | state | account_state |
| 29 | Payment v3.3 | BANK_ACCOUNT_DEACTIVATED | reason | deactivation_reason |
| 30 | CAEO v1.2 | CAEO_ACCESS_STATE_CHANGED | transition_id | transition_reason |

### Remaining individual findings

| # | OS | Check | Severity | Detail |
|---|---|---|---|---|
| 31 | CC v1.6 | RC-02 | S2 | OS §2.8 attributes ZONE_REDUNDANCY_PRESSURE/CRITICAL to "D&A OS emits" but CCS is the authoritative emitter |

---

## S3 FINDINGS (25) — Summary

| Pattern | Count | Detail |
|---|---|---|
| OS-local parameter keys differ from SPR canonical keys (no prefix) | 5 | CL, SR, Compensation, Enforcement, Exit all use short-form keys |
| Stale ESR per-event source_ref (historical, acceptable per ESR-01) | 5 | ACS, CC, D&A, Enforcement, Exit |
| P47/P48 retired but still in D&A parameter table | 1 | Strikethrough, consistent |
| Visibility stale settlement signal refs (self-annotated) | 1 | Properly annotated as superseded |
| COMP_POSTURE_CHANGED forward-references ESR for payload | 1 | Minor hygiene |
| Various minor naming/default wording differences | 12 | Non-functional |

---

## Systemic Patterns (cross-cutting)

### 1. OS-local vs SPR parameter numbering
Quality, Compensation, CL, SR, Enforcement, Exit — all use OS-local parameter IDs (C01-C09, E01-E07, P01-P18) that differ from SPR's global P-numbering. This is a documentation convention issue, not a collision (except Quality P06-P08 which genuinely overlaps with Enforcement in SPR).

**Recommendation:** Each OS should include a "Parameter Cross-Reference" appendix mapping OS-local names to SPR P-numbers.

### 2. Trigger events without ESR schemas
Enforcement (9 ENFORCE_TRIGGER_*) and Exit (7+ EXIT_TRIGGER_*) declare trigger events in their Writes-To that are OS contract language, not canonical bus events. These are consumed via consolidated events (ENFORCEMENT_POSTURE_UPDATED, EXIT_STAGE_CHANGED) or direct service calls.

**Recommendation:** Each OS should include a "Signal-to-Event Mapping" clarifying which OS-level signals map to which ESR canonical events.

### 3. ESR source_ref staleness
Per-event Source OS fields in ESR cite the version that introduced the event, not the current version. This is acceptable per ESR-01 (traceability) but creates noise in conformance checks.

**Recommendation:** Accept as-is. ESR section headers carry current versions. Per-event refs are historical provenance.

---

## Action Summary

| Priority | Count | Action |
|---|---|---|
| **S1 (must fix)** | 1 | Quality OS P-number convention — add mapping table |
| **S2 (should fix)** | 31 | ESR camelCase (2), unregistered events (classify + register ~10), enum mismatches (2), consumer lists (3), P55-P58 in D&A (1), defaults (2), field names (3), source_refs (5), trigger schemas (note), orphan params (5) |
| **S3 (can defer)** | 25 | Naming conventions, historical refs, hygiene |
| **Total** | **57** | |

---

*Master Registry-OS Discrepancy Log — 13 OSes × 12 checks = 156 executions. 57 discrepancies found. 1 S1, 31 S2, 25 S3.*
