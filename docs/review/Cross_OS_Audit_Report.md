# Cross-OS Consistency Audit — Report

**Protocol:** Cross-OS Consistency Audit v1.3
**Date:** April 6, 2026
**Scope:** 13 OSes (post per-OS reconciliation, all PASS or CONDITIONAL PASS)
**ESR:** v2.21

---

## Conformance Result: FAIL

**6 S1, 6 S2, 3 S3.** Total: 15 findings across 8 checks.

---

## S1 FINDINGS (6 — must resolve)

### S1-A: QUAL_STATE_INSUFFICIENT_DATA unhandled (X-1.2)
**OSes:** Quality v1.12 → Enforcement v1.8, Compensation v2.2, Exit v1.9, CI v1.5
**Issue:** Quality emits 5th composite state. 4 downstream OSes only handle 4 states. Not in ESR.
**Fix:** Each consumer adds explicit INSUFFICIENT_DATA handling (exclude from evaluation per Quality OS §5.2 guidance). ESR adds QUAL_STATE_INSUFFICIENT_DATA event.

### S1-B: EXIT_INITIATED consumer mismatch (X-1.3)
**OSes:** Exit v1.9 ↔ CL v1.5
**Issue:** Exit declares CL OS as consumer. CL explicitly rejected it (A4 decision). Exit's description says "notifies CI OS" but target says "CL OS."
**Fix:** Exit OS Writes-To: change EXIT_INITIATED target from "CL OS v1.4" to "CI OS v1.5" (ESR already lists CIS as consumer). Documentation error, not logic error.

### S1-C: ACS doesn't handle P36 forced closure (X8-1)
**OSes:** Exit v1.9 ↔ ACS v1.7
**Issue:** Exit forces S6 at P36 regardless of custody resolution. ACS has no handler for forced exit closure while devices are in RETRIEVAL_PENDING.
**Decision needed:** (A) P_ACO_WRITE_OFF_WINDOW <= P36 constraint, (B) ACS auto-writes-off on EXIT_COMPLETED, or (C) ACS continues independently post-S6.

### S1-D: Enforcement OS missing CUSTODY_PATTERN_UPDATED consumption (F-01)
**OSes:** ACS v1.7 → Enforcement v1.8
**Issue:** ACS Writes-To and ESR list Enforcement as required consumer of custody pattern signals. Enforcement OS doesn't mention custody anywhere.
**Decision needed:** Does Enforcement consume custody patterns? If yes, add to Reads-From. If no, remove from ACS Writes-To and ESR.

### S1-E: ESR amount validation contradicts signed amounts (F-06)
**OSes:** Compensation v2.2, Payment v3.1, ESR v2.21
**Issue:** ESR says COMP_CONNECTION_CREDIT_ISSUED amount "Must be > 0." Both producer and consumer implement signed amounts (CO-J1). ESR is stale.
**Fix:** ESR amendment — change validation to "Must be non-zero." Registry-only fix.

### S1-F: ESR missing correction_ref field (F-07)
**OSes:** Compensation v2.2, Payment v3.1, ESR v2.21
**Issue:** correction_ref exists in both producer and consumer but is absent from ESR payload schema.
**Fix:** ESR amendment — add correction_ref as conditional field. Registry-only fix.

---

## S2 FINDINGS (6)

| ID | Finding | OSes | Fix |
|---|---|---|---|
| S2-1 | EVALUATION_CYCLE_CLOSED missing from Enforcement + Compensation Reads-From (present in ESR + build specs) | Quality, Enforcement, Compensation | Add to both Reads-From sections |
| S2-2 | DAS uses non-canonical name + missing TERMINATED in posture enum | DAS v1.6, Enforcement v1.8 | DAS fixes to canonical name + 4-value enum |
| S2-3 | Enforcement Writes-To lists only RMS for ENFORCEMENT_POSTURE_UPDATED; ESR says CS + DAS required | Enforcement v1.8 | Update Writes-To |
| S2-4 | FPV investigation has no guaranteed terminal if E05=false | Enforcement v1.8, Compensation v2.2 | Accept if E05 always true, or add terminal path |
| S2-5 | P101 <= E02 bilateral invariant stated in Enforcement but not CI | Enforcement v1.8, CI v1.5 | CI adds constraint reference |
| S2-6 | credit_sequence ordering assumed but not explicitly guaranteed end-to-end | Compensation v2.2, Payment v3.1 | Add explicit ordering statement |

## S3 FINDINGS (3)

| ID | Finding | Fix |
|---|---|---|
| S3-1 | EXIT_INITIATED target says CL OS, should say CI OS | Exit OS Writes-To fix |
| S3-2 | CL_DEACTIVATION_INITIATED not listed by canonical name in D&A + ACS | Add canonical names |
| S3-3 | ASSET_LIABILITY_SETTLED lacks explicit event_version=2 in ESR | ESR header fix |

---

## DECISION SUMMARY

| # | Decision Needed | Type |
|---|---|---|
| 1 | S1-C: How ACS handles P36 forced closure (A/B/C) | JUDGMENT |
| 2 | S1-D: Does Enforcement consume custody patterns? | JUDGMENT |
| 3 | S2-4: Is E05=false a valid configuration? | JUDGMENT |
| 4 | S1-A, S1-B, S1-E, S1-F, all S2, all S3 | MECHANICAL (after #1-3 decided) |

**3 founder decisions + ~12 mechanical fixes.**

---

*Cross-OS Consistency Audit — 13 OSes, 15 findings, 3 decisions needed.*
