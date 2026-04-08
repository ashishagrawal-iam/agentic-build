# RC-08 / RC-09 Dry Run Report — All 13 OSes
## Step 1: Find All Mismatches

**Date:** April 8, 2026
**Protocol:** Registry Update & Conformance Protocol v2.0
**ESR:** v2.25 LOCKED
**SPR:** v1.21 LOCKED

---

## Results Summary

| OS | RC-08 FAILs | RC-09 FAILs | Total |
|---|---|---|---|
| Compensation OS v2.3 | 7 | 0 | 7 |
| Enforcement OS v1.9 | 0 | 1 | 1 |
| Exit OS v1.10 | 4 | 4 | 8 |
| Quality OS v1.13 | 3 | 0 | 3 |
| Payment Settlement OS v3.3 | 2 | 1 | 3 |
| Connection Lifecycle OS v1.5 | 0 | 0 | 0 |
| Demand & Allocation OS v1.8 | 8 | 0 | 8 |
| Asset Custody OS v1.8 | 1 | 0 | 1 |
| Support Resolution OS v1.4 | 6 | 0 | 6 |
| Visibility OS v1.4 | 0 | 3 | 3 |
| Capacity Coverage OS v1.7 | 5 | 0 | 5 |
| Capability Intervention OS v1.6 | 0 | 1 | 1 |
| CAEO v1.2 | 0 | 0 | 0 |
| **TOTAL** | **36** | **10** | **46** |

**Clean OSes (zero findings): CL v1.5, CAEO v1.2**

---

## RC-08 FINDINGS: Event Names Not in ESR (36)

### Pattern 1: OS-level ENFORCE_TRIGGER_* signal names in interface tables (8 findings)

| # | OS | Event Name | Section | ESR Canonical Event |
|---|---|---|---|---|
| 1 | Compensation v2.3 | ENFORCE_TRIGGER_RESTRICTION | §8.1 | ENFORCEMENT_POSTURE_UPDATED |
| 2 | Compensation v2.3 | ENFORCE_TRIGGER_RESTRICTION_LIFTED | §8.1 | ENFORCEMENT_POSTURE_UPDATED |
| 3 | Compensation v2.3 | ENFORCE_TRIGGER_FPV | §8.1 | ENFORCEMENT_POSTURE_UPDATED |
| 4 | Compensation v2.3 | ENFORCE_TRIGGER_FPV_CLEARED | §8.1 | ENFORCEMENT_POSTURE_UPDATED |
| 5 | Compensation v2.3 | ENFORCE_TRIGGER_SUSPENSION | §8.1 | ENFORCEMENT_POSTURE_UPDATED |
| 6 | Compensation v2.3 | ENFORCE_TRIGGER_REINSTATEMENT | §8.1 | ENFORCEMENT_POSTURE_UPDATED |
| 7 | Compensation v2.3 | ENFORCE_TRIGGER_TERMINATION | §8.1 | ENFORCEMENT_POSTURE_UPDATED |
| 8 | Exit v1.10 | ENFORCE_TRIGGER_PRE_EXIT | §7.1 | ENFORCEMENT_POSTURE_UPDATED |

**Classification: MECHANICAL.** Replace with ENFORCEMENT_POSTURE_UPDATED + inline derivation note per Signal-to-Event Mapping (Enforcement OS v1.9 line 215).

### Pattern 2: OS-level EXIT_TRIGGER_* signal names not in ESR (2 findings)

| # | OS | Event Name | Section | ESR Canonical Event |
|---|---|---|---|---|
| 9 | Exit v1.10 | EXIT_TRIGGER_TRANCHE_1 | §7.2 | EXIT_TRIGGER_SETTLEMENT (settlement_type discriminator) |
| 10 | Exit v1.10 | EXIT_TRIGGER_TRANCHE_2 | §7.2 | EXIT_TRIGGER_SETTLEMENT (settlement_type discriminator) |

**Classification: MECHANICAL.** Replace with EXIT_TRIGGER_SETTLEMENT + settlement_type enum note.

Note: Payment OS v3.3 also consumes EXIT_TRIGGER_TRANCHE_1/2 — same fix applies:

| 11 | Payment v3.3 | EXIT_TRIGGER_TRANCHE_1 | §7.1 | EXIT_TRIGGER_SETTLEMENT |
| 12 | Payment v3.3 | EXIT_TRIGGER_TRANCHE_2 | §7.1 | EXIT_TRIGGER_SETTLEMENT |

### Pattern 3: OS-level state labels used as event names in interface tables (10 findings)

| # | OS | Signal Name | Section | ESR Canonical Event(s) |
|---|---|---|---|---|
| 13 | D&A v1.8 | SLA_STATE_{CSP_ID} | §7.1 | QUAL_STATE_* events (COMPLIANT, AT_RISK, NON_COMPLIANT, etc.) |
| 14 | D&A v1.8 | SLA_PATTERN_{CSP_ID} | §7.1 | QUAL_STATE_* events or EVALUATION_CYCLE_CLOSED |
| 15 | D&A v1.8 | EXIT_STATE_{CSP_ID} | §7.1 | EXIT_STAGE_CHANGED |
| 16 | D&A v1.8 | EXIT_RISK_{CSP_ID} | §7.1 | EXIT_STAGE_CHANGED or EXIT_INITIATED |
| 17 | D&A v1.8 | DEVICE_AVAILABILITY_{CSP_ID} | §7.1 | CUSTODY_STATE_CHANGED (TBD — ACS event) |
| 18 | CC v1.7 | SLA_STATE | §7.1 | QUAL_STATE_* events |
| 19 | CC v1.7 | SLA_PATTERN | §7.1 | QUAL_STATE_* events or EVALUATION_CYCLE_CLOSED |
| 20 | CC v1.7 | ENFORCEMENT_STATE | §7.1 | ENFORCEMENT_POSTURE_UPDATED |
| 21 | CC v1.7 | EXIT_STATE | §7.1 | EXIT_STAGE_CHANGED |
| 22 | CC v1.7 | CUSTODY_STATE | §7.1 | CUSTODY_STATE_CHANGED |

**Classification: JUDGMENT for D&A items 13–17 (mapping to specific ESR events needs verification). MECHANICAL for CC items 18–22 (mappings are straightforward).**

### Pattern 4: Event name mismatch — OS uses different name than ESR (2 findings)

| # | OS | OS Event Name | Section | ESR Canonical Name |
|---|---|---|---|---|
| 23 | ACS v1.8 | DEPOSIT_ELIGIBILITY_UPDATED | §7.2 emitted | CUSTODY_CONDITION_CLASSIFIED |
| 24 | SR v1.4 | ALLOCATION_UPDATED | §7.1 consumed | REALLOCATION_INITIATED (different semantics — verify) |

**Classification: MECHANICAL for #23 (ESR cross-ref exists). JUDGMENT for #24 (ALLOCATION_UPDATED may be a different event than REALLOCATION_INITIATED).**

### Pattern 5: Unregistered events — not in ESR at all (10 findings)

| # | OS | Event Name | Section | Direction | Nature |
|---|---|---|---|---|---|
| 25 | Exit v1.10 | COMP_STATE_CONTRIBUTION_MARGIN | §7.1 | Consumed | Not registered in ESR. Source unclear. |
| 26 | Quality v1.13 | INSTALL_EVENT_COMPLETE | §9.1 | Consumed | Not in ESR. Installation lifecycle event. |
| 27 | Quality v1.13 | INSTALL_EVENT_REWORK | §9.1 | Consumed | Not in ESR. Installation lifecycle event. |
| 28 | Quality v1.13 | ALLOC_STATE_CONNECTION_COUNT | §9.1 | Consumed | Not in ESR. D&A allocation state signal. |
| 29 | D&A v1.8 | ALLOC_STOCK_CHANGE_{CSP_ID} | §7.2 | Emitted | Not registered in ESR. |
| 30 | D&A v1.8 | EXPOSURE_STATE_{CSP_ID}_{ZONE_ID} | §7.2 | Emitted | Not registered in ESR. |
| 31 | D&A v1.8 | ZONE_CONCENTRATION_ALERT_{ZONE_ID} | §7.2 | Emitted | Not registered in ESR. |
| 32 | SR v1.4 | COMPLAINT_SUBMITTED | §7.1 | Consumed | Not in ESR. Customer-facing input event. |
| 33 | SR v1.4 | COMPLAINT_LOGGED_BY_OPS | §7.1 | Consumed | Not in ESR. Ops input event. |
| 34 | SR v1.4 | TELEMETRY_ANOMALY_DETECTED | §7.1 | Consumed | Not in ESR. Quality/telemetry signal. |
| 35 | SR v1.4 | RESTORATION_CONFIRMED | §7.1 | Consumed | Not in ESR. Resolution lifecycle event. |
| 36 | SR v1.4 | COMPLAINT_TASK_ASSIGNED | §7.2 | Emitted (v2 deferred) | Not in ESR. Deferred to v2. |

**Classification: JUDGMENT for all.** These events are referenced in OS interface tables but have no ESR registration. Decision needed: (a) register in ESR, (b) classify as OS-internal/operational and remove from interface table, or (c) defer (v2 items).

---

## RC-09 FINDINGS: Consuming Service Not in ESR Consumer List (10)

### Pattern A: QUAL_STATE_INSUFFICIENT_DATA consumer list incomplete (3 findings)

| # | OS | Consuming Service (ESR name) | ESR Consumer List |
|---|---|---|---|
| 1 | Enforcement v1.9 | ES | "projection layer (non-required)" only |
| 2 | Exit v1.10 | XS | "projection layer (non-required)" only |
| 3 | CI v1.6 | CIS | "projection layer (non-required)" only |

**Classification: MECHANICAL.** ESR consumer list for QUAL_STATE_INSUFFICIENT_DATA needs ES, XS, CIS added. Event was registered in ESR v2.22 (S1-A fix) but consumer list was not updated when Enforcement v1.9, Exit v1.10, and CI v1.6 were amended to handle it.

### Pattern B: Exit OS consuming events where XS not in ESR consumer list (3 findings)

| # | OS | Event Consumed | ESR Consumer List | Missing |
|---|---|---|---|---|
| 4 | Exit v1.10 | QUAL_STATE_NON_COMPLIANT | ES, DAS, CIS, CCS | XS |
| 5 | Exit v1.10 | ZONE_INACTIVE_DECLARED | DAS only | XS |
| 6 | Exit v1.10 | ZONE_INACTIVE_REVERSED | DAS only | XS |

**Classification: MECHANICAL for #4 (XS clearly consumes per Exit OS §7.1). JUDGMENT for #5–6 (verify Exit OS actually needs ZONE_INACTIVE_* — may be coverage input for B1 viability).**

### Pattern C: Visibility OS consuming events with no ESR consumer list (3 findings)

| # | OS | Event Consumed | ESR Consumer List |
|---|---|---|---|
| 7 | Visibility v1.4 | SYSTEM_CHANGE_NOTICE | No consumer list in ESR entry |
| 8 | Visibility v1.4 | CHANGE_ACKNOWLEDGED | No consumer list in ESR entry |
| 9 | Visibility v1.4 | CUSTOMER_ENTITLEMENT_EXTENDED | No consumer list in ESR entry |

**Classification: MECHANICAL.** ESR entries missing consumer list field entirely. Add "projection layer (non-required)" or "RMS (required)" per Visibility OS §7.1.

### Pattern D: Payment OS consumer gap (1 finding)

| # | OS | Event Consumed | ESR Consumer List | Missing |
|---|---|---|---|---|
| 10 | Payment v3.3 | ASSET_LIABILITY_SETTLED | No explicit consumer list | PS |

**Classification: MECHANICAL.** ESR entry for ASSET_LIABILITY_SETTLED needs PS added as required consumer.

---

## Step 2 Classification Summary

| Classification | RC-08 | RC-09 | Total |
|---|---|---|---|
| **MECHANICAL** | 22 | 8 | 30 |
| **JUDGMENT** | 14 | 2 | 16 |
| **TOTAL** | 36 | 10 | 46 |

### MECHANICAL fixes (30) — can proceed without founder decision

- 8 ENFORCE_TRIGGER_* → ENFORCEMENT_POSTURE_UPDATED (Pattern 1)
- 4 EXIT_TRIGGER_TRANCHE_1/2 → EXIT_TRIGGER_SETTLEMENT (Pattern 2)
- 5 CC v1.7 state labels → ESR canonical names (Pattern 3, items 18–22)
- 1 ACS DEPOSIT_ELIGIBILITY_UPDATED → CUSTODY_CONDITION_CLASSIFIED (Pattern 4, #23)
- 1 SR COMPLAINT_TASK_ASSIGNED — deferred v2, remove from §7.2 or mark non-ESR (Pattern 5, #36)
- 3 QUAL_STATE_INSUFFICIENT_DATA ESR consumer list updates (RC-09 Pattern A)
- 1 QUAL_STATE_NON_COMPLIANT ESR consumer list: add XS (RC-09 Pattern B, #4)
- 3 Visibility OS ESR consumer list entries (RC-09 Pattern C)
- 1 ASSET_LIABILITY_SETTLED ESR consumer list: add PS (RC-09 Pattern D)
- 2 remaining MECHANICAL (SR #24 if confirmed same event, Exit TRANCHE cleanup)

### JUDGMENT items (16) — surface to founder

- 5 D&A v1.8 state labels (SLA_STATE, SLA_PATTERN, EXIT_STATE, EXIT_RISK, DEVICE_AVAILABILITY) — which ESR events do they map to?
- 3 D&A v1.8 unregistered emitted events (ALLOC_STOCK_CHANGE, EXPOSURE_STATE, ZONE_CONCENTRATION_ALERT) — register in ESR or classify as OS-internal?
- 1 Exit v1.10 COMP_STATE_CONTRIBUTION_MARGIN — not in ESR, source unclear
- 3 Quality v1.13 unregistered consumed events (INSTALL_EVENT_COMPLETE/REWORK, ALLOC_STATE_CONNECTION_COUNT) — register or classify?
- 4 SR v1.4 unregistered consumed events (COMPLAINT_SUBMITTED, COMPLAINT_LOGGED_BY_OPS, TELEMETRY_ANOMALY_DETECTED, RESTORATION_CONFIRMED) — register or operational input?
- 1 SR v1.4 ALLOCATION_UPDATED vs REALLOCATION_INITIATED — same event or different?
- 2 Exit v1.10 ZONE_INACTIVE_DECLARED/REVERSED — does Exit OS actually need these?

---

## Next Steps

Per execution sequence:
- **Step 2: DONE** — classification above (30 MECHANICAL, 16 JUDGMENT)
- **Step 3:** Amend OS §8.1/§8.2 for MECHANICAL fixes only. Do not touch JUDGMENT items.
- **Step 4:** Amend ESR consumer lists for MECHANICAL fixes.
- **Step 5:** Re-run RC-01 through RC-09.
- **Step 6:** Version bumps.

**JUDGMENT items must be surfaced to founder before any amendment.**

---

*RC-08/RC-09 Dry Run — 13 OSes. 46 findings (36 RC-08 + 10 RC-09). 30 MECHANICAL + 16 JUDGMENT.*
