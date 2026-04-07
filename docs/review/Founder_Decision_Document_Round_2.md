# Founder Decision Document — Round 2 OS Reconciliation
## All 13 OS Documents

**Date:** April 6, 2026
**Source:** Per-OS Reconciliation Protocol v1.4 across 13 OS documents (5 CONDITIONAL PASS, 8 FAIL)
**Total findings:** 260 (21 S1, 134 S2, 105 S3)
**Status:** JUDGMENT items require founder decisions before mechanical fixes proceed.

---

## How to Use This Document

1. **Part A** — Systemic findings that repeat across OSes. One decision fixes many findings.
2. **Part B** — Per-OS JUDGMENT items that require individual decisions.
3. **Part C** — Execution sequence after decisions are locked.

Estimated resolution: ~40% of findings are systemic (Part A decisions fix them in batch). ~35% are MECHANICAL (agent applies after JUDGMENT decisions). ~25% require individual JUDGMENT.

---

## PART A: SYSTEMIC FINDINGS (one decision, many fixes)

---

### A1: Stale Version References (~40 findings, ALL MECHANICAL)

**Pattern:** Nearly every OS has §6.2 dependency tables, §6.3 downstream tables, and body references pointing to older OS versions while headers reference current versions. Example: Visibility OS header says "Quality OS v1.10" but §6.2 says "Quality OS v1.6".

**Affected:** All 13 OSes except Payment OS v3.0 (freshly written).

**Decision needed:** None. Agent will batch-update all version references to match current locked versions during the amendment pass.

**Action:** MECHANICAL. No founder input required.

---

### A2: Missing Event Payload Specifications (~30 findings, MECHANICAL)

**Pattern:** OSes declare emitted signals in §7.2 Writes-To using prose descriptions but no formal field-level payload schemas. Engineers cannot implement emission or consumption without schemas.

**Affected signals (by OS):**

| OS | Signals Missing Payload | Count |
|---|---|---|
| Exit OS v1.7 | EXIT_TRIGGER_USER_STATE_CHANGE, EXIT_ABORTED, REALLOCATION_TIMEOUT_REACHED, CSP_REENTRY_EVALUATED/APPROVED/DENIED, EXIT_COMPLETED (partial) | 6 |
| D&A OS v1.4 | DECLINE_PATTERN, ALLOC_STOCK_CHANGE, ZONE_DEMAND_PRESSURE, ZONE_REDUNDANCY_PRESSURE, EXPOSURE_STATE | 5 |
| Asset Custody OS v1.5 | CUSTODY_STATE_CHANGED, CUSTODY_PATTERN_UPDATED, carry-fee accrual (unnamed), deposit eligibility (unnamed), custody confirmation (unnamed), pattern breach/clear (unnamed) | 6 |
| Capacity & Coverage v1.4 | ZONE_SUPPLY_ACTION_REQUIRED, STRUCTURAL_NON_COMPLIANCE, ZONE_SUPPLY_DEFICIT_PERSISTING | 3 |
| Quality OS v1.10 | EVALUATION_CYCLE_CLOSED (partially defined in ESR but not in OS) | 1 |

**Decision needed:** None. Per Cluster 2 locked decision: "Each OS states event name and direction. All payload schemas defined exclusively in ESR." Agent will create ESR entries for each unnamed signal and add payload schemas.

**Pre-condition:** Signals without canonical event names (ACS carry-fee, deposit eligibility, custody confirmation, pattern signals) need names assigned before ESR entries can be created.

**JUDGMENT — Signal Naming (ACS only):**

| Current Description | Proposed Canonical Name | Founder Approve? |
|---|---|---|
| Carry-fee accrual units | CUSTODY_CARRY_FEE_ACCRUED | Already exists in ESR |
| Deposit eligibility | DEPOSIT_ELIGIBILITY_UPDATED | Y/N |
| Custody confirmation | CUSTODY_CONFIRMED | Y/N |
| Pattern breach signal | CUSTODY_PATTERN_BREACH | Y/N |
| Pattern clear signal | CUSTODY_PATTERN_CLEAR | Y/N |

---

### A3: Quality OS Section 8 Phantom Triggers (7 findings, JUDGMENT)

**Pattern:** Quality OS Section 8 declares 12 named triggers written to 6 downstream OSes. **None of these triggers are consumed by any downstream OS.** All downstream OSes (Compensation, Enforcement, D&A, Exit) consume Quality truth via state subscriptions (QUAL_STATE_COMPLIANT, QUAL_STATE_AT_RISK, etc.), not named triggers.

**Phantom triggers (all dead signals):**
- To Compensation: QUAL_TRIGGER_BONUS_REVIEW, QUAL_TRIGGER_BONUS_PAUSE, QUAL_TRIGGER_BONUS_RESUME
- To Enforcement: QUAL_TRIGGER_PATTERN_WATCH, QUAL_TRIGGER_ENFORCE_EVAL, QUAL_TRIGGER_PATTERN_HOLD, QUAL_TRIGGER_PATTERN_CLEAR
- To D&A: QUAL_TRIGGER_ROUTING_SIGNAL, QUAL_TRIGGER_ROUTING_HOLD, QUAL_TRIGGER_ROUTING_RESTORE
- To Exit: QUAL_TRIGGER_B1_SIGNAL
- To Capability Dev: QUAL_TRIGGER_ENABLEMENT_MANDATORY

**Decision required:**

> **Option A:** Remove all phantom triggers from Quality OS Section 8. Replace with a clear statement: "Quality OS emits composite and domain states via QUAL_STATE_* events. Downstream OSes subscribe to these states and derive their own consequences. Quality OS does not emit named action triggers."

> **Option B:** Keep triggers but amend all downstream OSes to consume them (massive cross-OS change with no clear benefit since state subscriptions already work).

**Recommendation:** Option A. The state subscription model is how the system actually works.

---

### A4: Exit OS Cross-OS Signal Gaps (6 findings, MIXED)

**Pattern:** Exit OS emits signals to downstream OSes that don't acknowledge them, and downstream OSes (CI, Enforcement) declare contracts with Exit OS that Exit doesn't acknowledge.

| Signal | Direction | Gap |
|---|---|---|
| EXIT_TRIGGER_ASSET_RECONCILE | Exit → ACS | ACS v1.5 doesn't list it as consumed |
| EXIT_TRIGGER_SUPPLY_REMOVE | Exit → CC OS | CC OS v1.4 doesn't list it |
| EXIT_TRIGGER_VISIBILITY_RESTRICT | Exit → Visibility | Visibility OS doesn't list it |
| EXIT_TRIGGER_SETTLEMENT | Exit → Comp | Comp OS doesn't list it (uses EXIT_TRIGGER_UPSIDE_PAUSE instead) |
| ENFORCE_TRIGGER_PRE_EXIT | Enforcement → Exit | Exit OS doesn't list it as input |
| ENFORCE_STATE_FPV_VERIFIED | Exit reads | Doesn't exist in Enforcement OS (phantom) |
| EXIT_INITIATED | CI → Exit (expects) | Exit doesn't emit to CI |
| CI_EXIT_RECOMMENDED | CI → Exit (declares) | Exit doesn't consume it |

**Decision required:**

> For each orphaned signal, founder must decide: (a) register in target OS (bilateral contract), (b) rename to match existing signal, or (c) remove as phantom.

**Recommendation per signal:**
1. EXIT_TRIGGER_ASSET_RECONCILE → register in ACS (real dependency)
2. EXIT_TRIGGER_SUPPLY_REMOVE → register in CC OS (real dependency)
3. EXIT_TRIGGER_VISIBILITY_RESTRICT → register in Visibility OS (real dependency)
4. EXIT_TRIGGER_SETTLEMENT → clarify relationship to EXIT_TRIGGER_UPSIDE_PAUSE (may be same event or sequential)
5. ENFORCE_TRIGGER_PRE_EXIT → register in Exit OS as B1 input (real dependency, Enforcement v1.6 added it)
6. ENFORCE_STATE_FPV_VERIFIED → remove from Exit OS (phantom, replace with correct signal)
7. EXIT_INITIATED → Exit OS must emit to CI OS or CI must consume EXIT_DECLARED
8. CI_EXIT_RECOMMENDED / CI_TERMINATED_BY_EXIT → Exit OS must register as consumed

---

### A5: Settlement Terminology Stale (5 findings, MECHANICAL after decision)

**Pattern:** Payment OS v3.0 removed regular settlement. Three OSes still reference settlement concepts:

| OS | Stale References |
|---|---|
| Asset Custody OS v1.5 | "Per settlement cycle (twice-weekly)" for carry-fee emission cadence (3 locations) |
| Visibility OS v1.3 | "settlement status" in CSP_EARNINGS_VIEW, "settlement failure rate" signal, stub interface |
| Compensation OS v2.0 | COMP_SETTLEMENT_STATUS_UPDATED event still emitted (projection-only) |

**Decision required:**

> **ACS carry-fee emission cadence:** ACS needs its own parameter (P_ACO_EMISSION_CADENCE). What cadence: daily (matches carry-fee accrual clock) or twice-weekly (legacy)?

**Recommendation:** Daily. Carry fee accrues daily. Emit daily. Clean alignment.

---

### A6: "U2 Path" / P_U2_MAX_DAYS Phantom (3 findings, JUDGMENT)

**Pattern:** D&A OS §4.5 and CC OS §2.12 reference "U2 path", "P_U2_MAX_DAYS", and "ZONE_SUPPLY_EXHAUSTED" — none are defined in either OS or any other OS.

**Decision required:**

> Is U2/ZONE_SUPPLY_EXHAUSTED a real escalation path or dead text? If real: define the parameter, state, and signal in the owning OS (D&A or CC). If dead: remove from both documents.

---

### A7: CL OS Writes-To Doesn't List CAEO (2 findings, MECHANICAL)

**Pattern:** CAEO v1.0 consumes CL_CONNECTION_ACTIVATED and CL_CONNECTION_PAUSED, but CL OS v1.3 writes-to table doesn't list CAEO as a consumer.

**Action:** MECHANICAL. Add CAEO to CL OS writes-to table during amendment pass.

---

## PART B: PER-OS JUDGMENT ITEMS

---

### Payment OS v3.0 (CONDITIONAL PASS — 0 S1)

No JUDGMENT items remaining after consultant review fixes.

---

### Compensation OS v2.0 (CONDITIONAL PASS — 3 S1)

| # | Finding | Decision Needed |
|---|---|---|
| B-CO-1 | EXIT_TRIGGER_UPSIDE_PAUSE consumed but not in §5 Event Universe or §8.1 | Add to §5/§8.1, or remove from §8.3 COMP_ENTITLEMENT_UPDATED payload. Which? |
| B-CO-2 | `upside_status` field in COMP_ENTITLEMENT_UPDATED has no governing logic. ACTIVE/PAUSED/INELIGIBLE/EARNED enum with no definition of what drives transitions. | Define upside logic, or remove field from payload? |
| B-CO-3 | COMP_POSTURE_CHANGED in §8.2 but no canonical event definition in §8.3 | Add full event spec to §8.3 (mechanical), or confirm it's already in ESR and cross-ref? |
| B-CO-4 | Over-payment correction during POSTURE_UNVERIFIED blocked by amount > 0 rule | Allow signed amounts in COMP_CONNECTION_CREDIT_ISSUED, create separate debit event, or forward-effective netting? |
| B-CO-5 | No POSTURE_UNVERIFIED timeout parameter | Define max unverified duration or accept the external liveness assumption? |

---

### Quality OS v1.10 (CONDITIONAL PASS — 4 S1)

| # | Finding | Decision Needed |
|---|---|---|
| B-QU-1 | **Complaint Experience (CE) domain has no transition thresholds.** P17-CE is structurally inert. | Define CE domain AT_RISK/NON_COMPLIANT thresholds, or defer CE to v2 and remove from combining rules? |
| B-QU-2 | P17 counter behavior during INSUFFICIENT_DATA undefined | Pause counters (like ZERO_BASE), continue, or reset? |
| B-QU-3 | Mixed evaluation outcomes across domains (INSUFFICIENT_DATA + ZERO_BASE simultaneously) — composite derivation undefined | Define composite rule for partial evaluation? |
| B-QU-4 | EVALUATION_CYCLE_CLOSED elevated to "sole economically authoritative signal" in build spec but OS doesn't define it | Add to OS as canonical event with emission rules? |

---

### Enforcement OS v1.6 (CONDITIONAL PASS — 3 S1)

| # | Finding | Decision Needed |
|---|---|---|
| B-EN-1 | EVS v1.0 (FPV classification authority) referenced but document doesn't exist | Create EVS v1.0 or inline FPV classification rules into Enforcement OS? |
| B-EN-2 | Concurrent FPV events (e.g., DEVICE_DAMAGE + FRAUD on same CSP) — single-track state machine, no merge rule | One investigation per CSP (higher severity wins), or parallel investigations? |
| B-EN-3 | ENFORCEMENT_POSTURE_UPDATED posture_state enum doesn't map all internal states to external values | Define explicit mapping table (8 internal → 4 external)? |

---

### Exit OS v1.7 (CONDITIONAL PASS — 0 S1)

| # | Finding | Decision Needed |
|---|---|---|
| B-EX-1 | EXIT_ABORTED from S3 — does it unpause upside (EXIT_TRIGGER_UPSIDE_PAUSE was sent at S3)? | Abort reverses all downstream signals, or only routing/capacity? |
| B-EX-2 | Concurrent B1 + Voluntary (same severity) — which type is recorded? (exit_type is immutable) | First-write-wins, or Voluntary always takes precedence? |

---

### Connection Lifecycle OS v1.3 (FAIL — 3 S1)

| # | Finding | Decision Needed |
|---|---|---|
| B-CL-1 | **OI-CLS-02: CUSTOMER_INSTALLATION_CONFIRMED vs INSTALLATION_COMPLETE.** Appendix B (DRAFT) says T2 trigger changed, locked body wasn't amended. | Formally amend body to adopt OI-CLS-02, or reject and keep INSTALLATION_COMPLETE? |
| B-CL-2 | **Stuck connection after P78 retry exhaustion.** D&A can still route, putting connection in PENDING_INSTALL with no exit. | (a) CL OS signals D&A on retry exhaustion, (b) P74 timeout exempt from P78 rejection, or (c) auto-trigger deactivation on exhaustion? |

---

### Visibility OS v1.3 (FAIL — 2 S1)

| # | Finding | Decision Needed |
|---|---|---|
| B-VI-1 | **P84 contradicts itself** — "universal threshold" vs "3x tier max" (180s for L1, 3hr for L3) | Single universal value, or tier-relative formula? |
| B-VI-2 | **CUSTOMER_ACCESS_VIEW assigns "R3 (Customer)"** but Customer is not a defined principal and is explicitly out of scope | Add R5 (Customer) principal, move to execution-layer, or remove read model? |

---

### D&A OS v1.4 (FAIL — 1 S1)

| # | Finding | Decision Needed |
|---|---|---|
| B-DA-1 | **P_U2_MAX_DAYS + ZONE_SUPPLY_EXHAUSTED** — undefined parameter and phantom state/signal | Real path (define it) or dead text (remove it)? Same as A6. |
| B-DA-2 | Exposure State multi-writer merge rule implicit | Canonically state "most restrictive band wins"? |
| B-DA-3 | Emergency override expiration fail-safe | Add watchdog timer or secondary expiration path? |
| B-DA-4 | REALLOCATION_PENDING has no max dwell time parameter | Add P_XX cap or rely on retry mechanism (P50)? |

---

### Asset Custody OS v1.5 (FAIL — 1 S1)

| # | Finding | Decision Needed |
|---|---|---|
| B-AC-1 | **`deposit_held` used in T_WRITEOFF but ACS has no read dependency on Payment OS.** | (a) ACS reads deposit from Payment OS, (b) ACS emits liability only + Payment OS applies deposit offset, or (c) move T_WRITEOFF entirely to Payment OS? |
| B-AC-2 | ACS carry-fee emission cadence — "settlement cycle" is dead. | Own parameter, daily cadence? Same as A5. |
| B-AC-3 | P_ACO_WRITE_OFF_WINDOW = "30-60 days" range, not deterministic value | Pick a value. |
| B-AC-4 | REASSIGNED state has no inbound transition defined | Define "X → REASSIGNED" or is REASSIGNED always transient (set by Allocation OS)? |

---

### Capacity & Coverage OS v1.4 (FAIL — 0 S1, 14 S2)

| # | Finding | Decision Needed |
|---|---|---|
| B-CC-1 | ZONE_REACTIVATION_POOL — undefined concept | Define or remove? |
| B-CC-2 | PROPOSED → ACTIVE trigger ambiguous (zero-CSP zones can be ACTIVE) | Define explicit trigger or merge PROPOSED into ACTIVE? |
| B-CC-3 | ZONE_INACTIVE reversal target state undefined | Goes to PROPOSED, ACTIVE, or SUPPLY_CONSTRAINED? |
| B-CC-4 | PENDING CSP evaluation failure — no terminal state | Add rejection path or route to REVOKED? |
| B-CC-5 | RETIRING vs ZONE_INACTIVE collision — no priority rule | Which takes precedence? |
| B-CC-6 | P_CONTINUITY_MAX_DURATION — belongs here or in D&A OS? | Ownership decision. |

---

### CI OS v1.3 (FAIL — 0 S1, 6 S2)

| # | Finding | Decision Needed |
|---|---|---|
| B-CI-1 | P_CI_RELAPSE_MEMORY_WINDOW TBD + ambiguous unit (time vs cycles) | Set value + confirm unit = cycles. |
| B-CI-2 | P105 orphaned after v1.2 architectural change | Remove or retain with new function? |
| B-CI-3 | INV-CI-13 depends on Quality OS signal liveness — no wall-clock fallback | Add wall-clock fallback timer or accept + document assumption? |

---

### SR OS v1.2 (FAIL — 2 S1)

| # | Finding | Decision Needed |
|---|---|---|
| B-SR-1 | RECLASSIFIED_TO_PLATFORM outbound transition — goes to what state? | ASSIGNED (platform executor), or stays in RECLASSIFIED_TO_PLATFORM as working state? |
| B-SR-2 | CLASSIFIED → UNRESOLVABLE missing for connection deactivation during gap | Add transition? |
| B-SR-3 | Auto-handoff resulting complaint state undefined | Remains ESCALATED or returns to ASSIGNED? |
| B-SR-4 | 4 parameters with ranges instead of deterministic values | Set single values for P_SR_RECLASS_WINDOW, P_SR_REOPEN_WINDOW, P_SR_RESPONSE_WINDOW, P_SR_ESCALATION_WINDOW. |
| B-SR-5 | CAEO classification context uses "may" — violates deterministic rule | Replace with deterministic IF-THEN for BLOCKED/BLOCKED_BY_SUPPLY. |
| B-SR-6 | Enforcement OS lists "Support OS" as direct input — contradicts INV-SR-18 | Remove from Enforcement reads-from (Quality mediates), or amend INV-SR-18? |

---

### CAEO v1.0 (FAIL — 2 S1)

| # | Finding | Decision Needed |
|---|---|---|
| B-CA-1 | **INV-CAEO-11 invariant failure** — payment reversal during BLOCKED_BY_SUPPLY has no transition path. prior_access_state goes stale. | (a) Extend T6 to BLOCKED_BY_SUPPLY, (b) re-verify entitlement from payment truth at T5a/T5b, or (c) new transition T8? |
| B-CA-2 | No CAEO record termination when connection deactivates | Consume CL_DEACTIVATION_INITIATED and archive, or implicit archival? |

---

## PART C: EXECUTION SEQUENCE

After all JUDGMENT decisions are locked:

| Step | Action | Owner | Scope |
|---|---|---|---|
| 1 | Lock all Part A + Part B decisions | Founder | This document |
| 2 | Batch-fix stale version references (A1) across all 12 OSes | Agent | MECHANICAL, ~40 findings |
| 3 | Apply Part A systemic decisions (A2-A7) | Agent | Per decision |
| 4 | Apply Part B per-OS JUDGMENT fixes | Agent | Per OS |
| 5 | Apply remaining MECHANICAL fixes per OS | Agent | ~90 findings |
| 6 | Create ESR entries for unnamed signals (A2) | Agent | ESR v2.21 |
| 7 | Re-run Per-OS Reconciliation on all amended OSes | Agent | 13 OSes |
| 8 | Q5 Gate: Check 6 + 7 at resource level | Agent | Per OS |
| 9 | Cross-OS Consistency Audit | Agent + Founder | All OSes |

---

## Decision Count Summary

| Category | Count | Type |
|---|---|---|
| Part A systemic decisions | 6 | 1 auto (A1), 3 JUDGMENT (A3, A4, A6), 2 light JUDGMENT (A2 naming, A5 cadence) |
| Part B per-OS JUDGMENT items | 37 | Individual decisions across 12 OSes |
| Total decisions needed | ~43 | Before agent can proceed |
| MECHANICAL fixes (no decision needed) | ~130 | Agent applies after decisions |
| DEFERRED_TO_CROSS_OS | ~15 | Resolved in Step 9 |

---

*Founder Decision Document — Round 2 OS Reconciliation*
*13 OSes. 260 findings. 21 S1. 43 decisions needed.*
*5 CONDITIONAL PASS, 8 FAIL.*
