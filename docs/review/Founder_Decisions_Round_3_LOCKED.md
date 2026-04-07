# Founder Decisions — Round 3 Post-Amendment Re-Reconciliation
## LOCKED — April 6, 2026

All 13 decisions from Founder Decision Document Round 3 are locked below.

---

## S1 DECISIONS

- **S1-1:** Option A. Max-severity is canonical. Remove P13/P14 as entry conditions from Quality OS §3.3. They are redundant under max-severity.
- **S1-2:** Option A. T12 fires directly from PENDING_INSTALL. Skip T3 on P78 exhaustion. Fix E-04 to match.
- **S1-3:** Option A. P_SR_RESPONSE_WINDOW = 1 hour. Restores correct Tier 0 → Tier 1 escalation ordering.

## QUALITY OS JUDGMENT

- **QU-J1:** Add composite transitions FROM INSUFFICIENT_DATA per max-severity rule. Mechanical.
- **QU-J2:** CE domain_state = NOT_EVALUATED in EVALUATION_CYCLE_CLOSED payload during v1. Consumers ignore NOT_EVALUATED domains.
- **QU-J3:** Recovery counter pauses during INSUFFICIENT_DATA (same treatment as B-QU-2 for P17 counters).

## COMPENSATION OS JUDGMENT

- **CO-J1:** REVISED. Signed amounts in COMP_CONNECTION_CREDIT_ISSUED. One canonical financial ingress.
  - amount > 0 = credit
  - amount < 0 = correction/debit
  - amount must be non-zero, signed, and immutable
  - credit_type = PROGRAM_CREDIT when correction
  - correction_ref REQUIRED when amount < 0
  - Zero amount events rejected
  - Removes the self-contradictory text about "not emitted as separate credit"
- **CO-J2:** Option A. Carry forward across cycles until fully netted.
- **CO-J3:** Option A. Deduct from exit settlement net amount / POST_EXIT_RECOVERABLE_DUE.

## EXIT OS JUDGMENT

- **EX-J1:** Option C. Deterministic tie-break by trigger_id (lexicographic ordering) when timestamps identical.

## ENFORCEMENT OS JUDGMENT

- **EN-J1:** Option A. Current investigation closed as SUPERSEDED, new higher-severity investigation starts. State stays FPV_FLAGGED, investigation subject changes.
- **EN-J2:** Combined: Default = absorbed into existing suspension context (Option C). Exception: if new event severity = CRITICAL → immediate TERMINATED (Option B).

## ASSET CUSTODY OS JUDGMENT

- **AC-J1:** Reject + log. REALLOCATION_INITIATED arriving before connection deactivation is rejected. ACS logs rejection with reason = CONNECTION_STILL_ACTIVE. D&A must guarantee deactivation before emitting REALLOCATION_INITIATED. Already resolved by B5 contract — added to "Never Do" list.

---

## GUARDRAILS (new invariants from CO-J1)

1. **Signed amount invariant:** All Compensation→Payment wallet mutations use COMP_CONNECTION_CREDIT_ISSUED with signed amount. Payment treats positive and negative identically in ordering/priorities.
2. **Ordering (verbatim for Payment OS):** "Within an execution window, apply all credits (amount > 0) first, then apply debits by priority table. Negative PROGRAM_CREDIT is treated as a debit and follows the debit priority table."
3. **Idempotency (verbatim for Payment OS):** "Every COMP_CONNECTION_CREDIT_ISSUED must carry a unique idempotency key (recharge_event_ref for credits, correction_ref for corrections). Payment OS must enforce exactly-once application. Duplicate idempotency keys are rejected and logged."

---

## PROCESS NOTES

- AC-J1 added to "Never Do" list (already resolved by B5).
- Apply all 13 decisions + ~44 mechanical fixes.
- Re-run reconciliation.

---

*Locked by founder. April 6, 2026. 13 decisions. 2 guardrails.*
