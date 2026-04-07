# Founder Decisions — Round 2 Batch Approval
## LOCKED — April 6, 2026

All 43 decisions from Founder Decision Document Round 2 are locked below.

---

## PART A — SYSTEMIC

- **A1:** Mechanical. Batch-update all stale version references.
- **A2:** Signal names approved: DEPOSIT_ELIGIBILITY_UPDATED, CUSTODY_CONFIRMED, CUSTODY_PATTERN_BREACH, CUSTODY_PATTERN_CLEAR.
- **A3:** Option A. Remove all phantom triggers from Quality OS §8.
- **A4:** All 8 Exit OS cross-OS signal recommendations approved.
- **A5:** Daily cadence for ACS carry-fee emission. ACS owns its own clock.
- **A6:** REMOVE U2/ZONE_SUPPLY_EXHAUSTED from D&A and CC OS. Dead text.
- **A7:** Mechanical. Add CAEO to CL OS writes-to.

## PART B — MECHANICAL (apply from locked cluster decisions)

- **B-CO-1:** Remove EXIT_TRIGGER_UPSIDE_PAUSE (upside concept removed)
- **B-CO-2:** Remove upside_status field (upside concept removed)
- **B-CO-3:** Check ESR, add cross-ref. Mechanical.
- **B-CO-4:** Forward-effective netting for over-payment corrections
- **B-CO-5:** Define POSTURE_UNVERIFIED timeout per Cluster 7
- **B-EN-2:** Higher severity wins. Single-track. One investigation per CSP.
- **B-EN-3:** Define explicit mapping table (8 internal → 4 external). Mechanical.
- **B-EX-1:** Exit-only restore. Upside pause not reversed (concept removed).
- **B-EX-2:** First-write-wins. Temporal ordering.
- **B-DA-2:** Most restrictive band wins. Deterministic.
- **B-DA-3:** Add watchdog timer per Cluster 7.
- **B-DA-4:** Add P_XX cap for REALLOCATION_PENDING per Cluster 7.
- **B-CI-1:** 12 cycles.
- **B-CI-3:** Document assumption + wall-clock fallback per Cluster 7.
- **B-SR-4:** Team proposes values (48h default pattern).
- **B-SR-5:** Replace "may" with IF-THEN per Cluster 9. Mechanical.
- **B-SR-6:** Remove "Support OS" from Enforcement reads-from. Quality mediates.
- **B-AC-2:** Daily cadence (same as A5).
- **B-AC-3:** Team proposes P_ACO_WRITE_OFF_WINDOW value.
- **B-CA-2:** Close CAEO record on deactivation.

## PART B — NEW DECISIONS

- **B-QU-1:** Defer CE domain to v2. Remove from combining rules.
- **B-QU-2:** Pause P17 counters during INSUFFICIENT_DATA (same as ZERO_BASE).
- **B-QU-3:** Composite = max severity across evaluated domains. Severity: NON_COMPLIANT > AT_RISK > COMPLIANT > INSUFFICIENT_DATA. INSUFFICIENT_DATA excluded. All INSUFFICIENT = composite INSUFFICIENT_DATA.
- **B-QU-4:** Add EVALUATION_CYCLE_CLOSED to OS as canonical event.
- **B-EN-1:** Inline FPV classification rules into Enforcement OS.
- **B-CL-1:** Adopt OI-CLS-02: CUSTOMER_INSTALLATION_CONFIRMED. Amend body.
- **B-CL-2:** (c) Auto-trigger deactivation on retry exhaustion.
- **B-VI-1:** Tier-relative formula for P84.
- **B-VI-2:** Remove Customer principal. Customer view is execution-layer.
- **B-DA-1:** REMOVE U2/ZONE_SUPPLY_EXHAUSTED (same as A6).
- **B-AC-1:** (b) ACS emits liability only. Payment OS applies deposit offset.
- **B-AC-4:** Define DEPLOYED → REASSIGNED on REALLOCATION_INITIATED from D&A.
- **B-CC-1:** Remove ZONE_REACTIVATION_POOL.
- **B-CC-2:** Merge PROPOSED into ACTIVE. Zero-CSP zones start ACTIVE.
- **B-CC-3:** ZONE_INACTIVE → ACTIVE on first CSP assignment.
- **B-CC-4:** Add REVOKED for PENDING evaluation failure.
- **B-CC-5:** RETIRING takes precedence over ZONE_INACTIVE.
- **B-CC-6:** P_CONTINUITY_MAX_DURATION = P152 = 240 days. Lives in CC OS.
- **B-SR-1:** RECLASSIFIED_TO_PLATFORM → ASSIGNED (platform executor).
- **B-SR-2:** Add CLASSIFIED → UNRESOLVABLE on connection deactivation.
- **B-SR-3:** Auto-handoff → returns to ASSIGNED under new executor.
- **B-CI-2:** Remove P105. Dead parameter.
- **B-CA-1:** (b) Re-verify entitlement from payment truth at T5a/T5b.

## PROCESS RULES

1. Agent must NOT resurface as JUDGMENT any item resolved by locked cluster decisions.
2. Apply all decisions above.
3. Re-run reconciliation.
4. Surface only genuine new findings.
5. **Schema change rule:** Any schema change (field add/rename/type change) must bump event_version and list consumer upgrade steps in the same amendment. No silent cross-OS breaks.
6. **Q5 gate strengthened:** Q5 must verify for each mutated resource: canonical equation exists, full priority table (non-cyclic, with evaluation moment named), and merge rules for all multi-writer states. Failures classified back to Cluster 1/3/4/7 before fix.
7. **B-QU-3 severity ordering:** NON_COMPLIANT > AT_RISK > COMPLIANT > INSUFFICIENT_DATA. Must be explicitly listed in Quality OS.

---

*Locked by founder. April 6, 2026. 43 decisions. 3 process additions.*
