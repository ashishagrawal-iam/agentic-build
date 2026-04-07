# Founder Decision Document — Round 3 (Post-Amendment Re-Reconciliation)

**Date:** April 6, 2026
**Source:** Per-OS Reconciliation Protocol v1.4 across 13 amended OSes
**Trigger:** Re-run after Round 2 amendment pass (43 decisions applied)
**Status:** JUDGMENT items require founder decisions before mechanical fixes proceed.

---

## Results Summary

| OS | Version | Result | S1 | S2 | S3 | JUDGMENT |
|---|---|---|---|---|---|---|
| Quality OS | v1.11 | **FAIL** | 1 | 11 | 5 | 4 |
| Connection Lifecycle | v1.4 | **FAIL** | 1 | 1 | 0 | 1 |
| Support & Resolution | v1.3 | **FAIL** | 1 | 1 | 0 | 1 |
| Asset Custody | v1.6 | **FAIL** | 0 | 2 | 2 | 1 |
| Exit OS | v1.8 | **FAIL** | 0 | 4 | 5 | 1 |
| Enforcement OS | v1.7 | **FAIL** | 0 | 3 | 6 | 2 |
| Compensation OS | v2.1 | CONDITIONAL PASS | 0 | 7 | 2 | 3 |
| D&A OS | v1.5 | CONDITIONAL PASS | 0 | 1 | 2 | 0 |
| CC OS | v1.5 | CONDITIONAL PASS | 0 | 2 | 1 | 0 |
| CI OS | v1.4 | CONDITIONAL PASS | 0 | 1 | 1 | 0 |
| CAEO | v1.1 | CONDITIONAL PASS | 0 | 1 | 2 | 0 |
| Visibility OS | v1.4 | **PASS** | 0 | 0 | 0 | 0 |
| Payment OS | v3.0 | **PASS** | 0 | 0 | 1 | 0 |
| **TOTAL** | | 6 FAIL, 5 CP, 2 PASS | **3** | **34** | **27** | **13** |

**Comparison to Round 2:** 260 findings → 64 findings (75% reduction). 21 S1 → 3 S1 (86% reduction). 43 decisions → 13 decisions (70% reduction).

---

## S1 FINDINGS (3 total — must resolve before any downstream work)

### S1-1: Quality OS v1.11 — Composite Derivation Conflict

**Finding:** B-QU-3 introduced "composite = max severity across evaluated domains." But the same section (§3.3) retains P13/P14 entry conditions requiring "[P13] or more domains = AT_RISK" for composite AT_RISK. These produce contradictory results: max-severity says 1 AT_RISK domain = composite AT_RISK, but P13=2 would require 2+ domains.

**Options:**
- **(A) Max-severity is canonical.** Remove P13/P14 as entry conditions (they become redundant). Simplest. Removes 2 parameters.
- **(B) P13/P14 are canonical.** Remove the max-severity sentence. Keeps thresholded approach.
- **(C) Both coexist.** Max-severity is derivation rule, P13/P14 act as minimum domain count thresholds within it.

**Recommendation:** Option A. Max-severity was the explicit founder decision (B-QU-3). P13/P14 are pre-amendment artifacts.

---

### S1-2: Connection Lifecycle OS v1.4 — T12 From-State Contradiction

**Finding:** T12 (auto-deactivation on P78 exhaustion) is defined as PENDING_INSTALL → PENDING_DEACTIVATION. But E-04 validation (Appendix) says "connection enters REQUESTED first" on install failure, then T12 fires. If the connection is already in REQUESTED (via T3), T12 cannot fire from PENDING_INSTALL.

**Options:**
- **(A) T12 fires before T3.** On P78 exhaustion, skip T3 (no return to REQUESTED). Deactivate directly from PENDING_INSTALL. Fix E-04 to match.
- **(B) Redefine T12 from-state.** T12 fires from REQUESTED (after T3). Change T12 from PENDING_INSTALL → PENDING_DEACTIVATION to REQUESTED → PENDING_DEACTIVATION.

**Recommendation:** Option A. T12 is meant to prevent stuck connections. Skipping T3 on exhaustion is cleaner — no intermediate REQUESTED state for a connection that's being abandoned.

---

### S1-3: Support & Resolution OS v1.3 — Timer Inversion

**Finding:** B-SR-4 set P_SR_RESPONSE_WINDOW = 48h. But P91 (resolution SLA) = 4h. Tier 0 escalation (first-response check) fires 44 hours AFTER Tier 1 (resolution SLA) has already escalated. This inverts the escalation ordering.

**Options:**
- **(A) Reduce P_SR_RESPONSE_WINDOW** to < P91 (e.g., 1 hour). First-response check fires before resolution SLA.
- **(B) Remove Tier 0.** Let P91/P92 govern first escalation. P_SR_RESPONSE_WINDOW becomes a soft advisory metric only.
- **(C) Accept inversion.** Redefine Tier 0 as a "non-response pattern signal" that fires independently of resolution SLA (parallel track, not sequential).

**Recommendation:** Option A with P_SR_RESPONSE_WINDOW = 1 hour. The 48h was likely a transcription error — "48h default pattern" was meant for RECLASS/REOPEN/ESCALATION windows, not the response window.

---

## JUDGMENT FINDINGS (10 additional, all S2)

### Quality OS v1.11 (3 JUDGMENT)

**QU-J1:** QUAL_STATE_INSUFFICIENT_DATA has no outbound transitions in §7.2. When domains recover, composite transition path is undefined.
> **Decide:** Add explicit transitions: INSUFFICIENT_DATA → COMPLIANT (all domains recover), INSUFFICIENT_DATA → AT_RISK (partial recovery, max-severity applies), INSUFFICIENT_DATA → NON_COMPLIANT (recovery to degraded state). All follow the max-severity rule.

**QU-J2:** CE domain field value in EVALUATION_CYCLE_CLOSED payload undefined for v1 (no CE thresholds defined, domain deferred).
> **Decide:** CE domain_state = NOT_EVALUATED in EVALUATION_CYCLE_CLOSED payload during v1. Consumers must ignore NOT_EVALUATED domains in composite derivation (already handled by B-QU-1 removing CE from combining rules).

**QU-J3:** Recovery counter behavior undefined when domain produces INSUFFICIENT_DATA during RECOVERY.
> **Decide:** INSUFFICIENT_DATA during RECOVERY = counter pauses (same treatment as B-QU-2 for P17 counters). Measurement failure should not reset recovery progress.

### Compensation OS v2.1 (3 JUDGMENT)

**CO-J1:** Are CORRECTION credits emitted as independent events on the bus, or always pre-subtracted from bonus?
> **Decide:** Two descriptions disagree. Choose one.
> - **(A) Pre-subtraction only.** No independent CORRECTION event. Remove `amount > 0` exception.
> - **(B) Independent CORRECTION events.** Update line 78 to remove "not emitted as a separate credit."

**CO-J2:** Correction amount exceeds next cycle's bonus — carry-forward rule undefined.
> **Decide:** (A) Carry forward across cycles, (B) Cap at next cycle's bonus, or (C) Apply against base payout.

**CO-J3:** Pending corrections at exit with no bonus to offset.
> **Decide:** (A) Deduct from exit settlement net, or (B) Correction waived (system absorbs).

### Exit OS v1.8 (1 JUDGMENT)

**EX-J1:** First-write-wins (§4.8) has no tie-break for identical timestamps on B1+Voluntary.
> **Decide:** (A) Voluntary wins, (B) B1 wins, or (C) Deterministic tie-break by trigger_id.

### Enforcement OS v1.7 (2 JUDGMENT)

**EN-J1:** When higher-severity FPV arrives while at FPV_FLAGGED (active investigation), state machine has no transition for investigation replacement.
> **Decide:** (A) Current investigation closed as SUPERSEDED, new starts (state stays FPV_FLAGGED), (B) Current queued (contradicts severity rule), or (C) Merge into higher-severity.

**EN-J2:** New FPV event arrives while CSP is SUSPENDED — queue or immediate escalation?
> **Decide:** (A) Queued until suspension resolves, (B) CRITICAL → immediate TERMINATED, or (C) Absorbed into existing suspension.

### Asset Custody OS v1.6 (1 JUDGMENT)

**AC-J1:** DEPLOYED → REASSIGNED requires "connection deactivated first" but no guard for REALLOCATION_INITIATED arriving before deactivation.
> **Decide:** (A) ACS buffers until deactivation signal arrives, (B) D&A must guarantee deactivation before emitting REALLOCATION_INITIATED, or (C) ACS immediately triggers deactivation.

---

## MECHANICAL FIXES (ready after JUDGMENT decisions)

Once all 13 decisions are locked, the following MECHANICAL fixes can be applied in a single amendment pass:

| OS | Fix Count | Key Fixes |
|---|---|---|
| Quality v1.11 | ~12 | Add INSUFFICIENT_DATA domain state to §3.2, add composite transitions, add emission rules, fix §9.3 stale trigger language, add QUAL_STATE_INSUFFICIENT_DATA event |
| Compensation v2.1 | 6 | Update §13 certification (version, event count, dependency status), add ENFORCEMENT_POSTURE_UPDATED to §8.1 reads-from |
| Enforcement v1.7 | 7 | Fix 3 residual EVS refs, complete 8→4 mapping table (3 missing combinations), add RESET_CLEARED to writes-to table |
| Exit v1.8 | 7 | Add payload specs for EXIT_INITIATED and EXIT_ABORTED, calibration TBDs |
| CL v1.4 | 1 | Define INSTALLATION_COMPLETE as named execution-layer event in S7.3 |
| SR v1.3 | 1 | Add SUPPLY_BLOCKED to Secondary Subtype Registry |
| ACS v1.6 | 3 | Add CUSTODY_STATE_CHANGED to §7.2, fix Enforcement version ref |
| CC v1.5 | 2 | Add PENDING → AUTHORIZED transition, add P_ZONE_INACTIVE_PERSISTENCE to parameter table |
| CI v1.4 | 1 | Add T6 wall-clock fallback transition to §4.2/4.3 |
| CAEO v1.1 | 2 | Add CLOSED to CAEO_ACCESS_STATE_CHANGED new_state enum, remove stale prior_access_state |
| D&A v1.5 | 1 | Fix Stage 3 exposure band names to match canonical §4.2 names |
| Payment v3.0 | 1 | Update upstream dependency version refs |

**Total mechanical fixes: ~44**

---

## DEFERRED TO CROSS-OS

| Finding | Source OS | Target OS | Issue |
|---|---|---|---|
| EVALUATION_CYCLE_CLOSED downstream registration | Quality v1.11 | Compensation, Enforcement | New event — verify reads-from |
| QUAL_STATE_INSUFFICIENT_DATA handling | Quality v1.11 | Enforcement, Compensation, D&A, Exit | New composite state — do consumers handle it? |
| EXIT_INITIATED bilateral | Exit v1.8 | CL OS v1.4 | Verify CL reads-from |

**These route to the Cross-OS Consistency Audit (Step 9).**

---

## Decision Count Summary

| Category | Count |
|---|---|
| S1 decisions (must resolve) | 3 |
| S2 JUDGMENT decisions | 10 |
| **Total decisions needed** | **13** |
| MECHANICAL fixes (no decision) | ~44 |
| DEFERRED_TO_CROSS_OS | 3 |

---

*Founder Decision Document — Round 3 Post-Amendment Re-Reconciliation*
*13 OSes. 64 findings. 3 S1. 13 decisions needed.*
*6 FAIL, 5 CONDITIONAL PASS, 2 PASS.*
