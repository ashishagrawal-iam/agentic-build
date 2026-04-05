# OS Index

Structured summaries of all 14 Operating Standards (§1–§5 only).
Generated: 2026-04-05

---

## 1. Asset Custody OS (v1.5 LOCKED)

**Objective:** Governs custody state of every Wiom-owned NetBox — from request through assignment, deployment, return, reassignment, write-off, or decommissioning. Single source of custody truth. Observes and emits — does not punish, pay, or route.

**Scope:** Manages device ordering workflow (REQUESTED→APPROVED→DISPATCHED→CUSTODIED), per-NetBox custody state machine, idle duration tracking, carry-fee accrual units, condition classification (FUNCTIONAL/DAMAGED/LOST), deposit eligibility signals, write-off with bounded liability. Does NOT compute entitlement, move money, define rates, interpret SLA, or decide routing.

**Primitives:** P4 (Risk Centralization — Wiom owns, CSP custodies), P5 (Quality-Gated Growth — cap at ordering), P6 (Pattern-Based Enforcement — aggregate signals not events), P8 (Role-Appropriate Visibility), E1 (No Retroactive Changes), E2 (No Discretionary Deductions), E3 (No Invisible Starvation), F1 (Income Predictability), F4 (Transparency).

**States:** Ordering: REQUESTED→APPROVED→DISPATCHED→CUSTODIED (or REJECTED). Custody: CUSTODIED→DEPLOYED→IDLE→RETRIEVAL_PENDING→RETURNED/DAMAGED/LOST/WRITTEN_OFF. REASSIGNED is atomic transient. CUSTODIED is idle-by-definition (no separate transition).

**Key Parameters:** P19 (idle threshold days), P20 (max retrieval window), P21/P22 (pattern threshold/window), P_ACO_WRITE_OFF_WINDOW (30-60 days auto write-off), P_ACO_MAX_CARRY_CAP (hard cap per device — mandatory), P_ACO_DEVICE_VALUE (standard device value from Rate Card), P-ACO-01 (dispatch confirmation window — 72hrs).

---

## 2. Capability Intervention OS (v1.3 LOCKED)

**Objective:** Governs structured recovery lifecycle for CSPs whose service quality deteriorates. Bridges the gap between performance measurement (Quality OS) and exit decisions (Exit OS). Produces: Intervention Plans, Recovery Lifecycle State, Routing Taper Signals, CI_RECOVERY_CONFIRMED, CI_EXIT_RECOMMENDED, CI_TERMINATED_BY_EXIT. No discretionary decisions — every transition is rule-triggered.

**Scope:** Capability reset lifecycle (trigger→recovery/exit), intervention plan assignment, zone-scoped routing taper signals to D&A OS, recovery measurement via Quality OS signals, support disbursement governance, recurrence/relapse detection. Does NOT measure quality, decide enforcement posture, terminate CSPs, or control routing directly.

**Primitives:** P5 (Quality-Gated Growth — return to normal routing only through demonstrated improvement), P6 (Pattern-Based Enforcement — triggered by patterns not individual events), P9 (Feedback Without Bargaining — system-assigned plans, no negotiation), P10 (Exit Easier Than Violation — dignified recovery path), E2 (Incentive Integrity — support capped below compliant bonus).

**States (4-state model):** INTERVENTION_ACTIVE (on trigger, taper applied, plan assigned) → RECOVERY_CONFIRMED (P106 consecutive COMPLIANT cycles) | CI_EXIT_RECOMMENDED (NON_COMPLIANT immediate, AT_RISK>P189, duration>P188, or repeated relapse) | CI_TERMINATED_BY_EXIT (voluntary exit supersedes). Precedence: NON_COMPLIANT→immediate exit; RECOVERY beats timer; T5/duration beats T4/persistence.

**Key Parameters:** P101 (AT_RISK trigger cycles=2), P102 (routing taper ratio=0.30), P103/P104 (financial support cap=0.6/max=0.7), P105 (intervention window=3 cycles), P106 (recovery cycles=2), P108 (relapse detection=3 cycles), P109 (fast-track window=1), P188 (max duration=12 cycles), P189 (AT_RISK persistence=6), P_CI_MAX_RELAPSES (2).

---

## 3. Capacity & Coverage OS (v1.4 LOCKED)

**Objective:** Single authority for where service is possible, who is authorized to serve, how much load each CSP can absorb, and whether structural redundancy exists. Two domains: Topology (zone definitions, boundaries, ZC classification — slow-changing) and Calibration (dynamic capacity caps, coverage verification, redundancy evaluation — cycle-bound). Supply topology is system-defined, not negotiated.

**Scope:** Zone creation/modification/retirement, zone classification (ZC-A/B/C), CSP-zone eligibility (AUTHORIZED/SUSPENDED/REVOKED/PENDING), dynamic P46 capacity caps (performance-derived expansion/contraction), effective coverage computation, redundancy assessment, cross-zone routing directives, supply pressure signals. Does NOT decide market entry, CSP recruitment, allocation, quality thresholds, enforcement, or compensation.

**Primitives:** P1 (System-Led Demand), P4 (Risk Centralization), P5 (Quality-Gated Growth — expansion requires sustained COMPLIANT under load), P6 (Pattern-Based — contraction follows pattern not single events), P7 (No Territory Entitlement), P8 (Role-Appropriate Visibility), P11 (Replaceability), E1 (No Retroactive Changes), E3 (No Invisible Starvation), F2 (Allocation Fairness), F4 (Transparency), S2, S3.

**States:** Zone: PROPOSED→ACTIVE→RESTRUCTURING/RETIRING/SUPPLY_CONSTRAINED/ZONE_INACTIVE→RETIRED. CSP-Zone: AUTHORIZED/SUSPENDED/REVOKED/PENDING. Redundancy: REDUNDANT/CONCENTRATED/SINGLE_CSP/NO_SUPPLY. Cap: initial(P65)→expansion(P61)/contraction(P64)/freeze(AT_RISK).

**Key Parameters:** P55/P56 (redundancy critical/pressure thresholds), P60 (expansion qualifying cycles=3), P61 (expansion increment=10%), P62 (contraction cycles=4), P63 (contraction load threshold=60%), P64 (contraction decrement=5%), P65 (initial cap=50), P66-P73 (remediation, coverage, eligibility, propagation, classification). Zone classification multipliers: ZC-A=1x, ZC-B=1.5x, ZC-C=2x.

---

## 4. Compensation OS (v1.9 LOCKED)

**Objective:** Deterministically computes economic entitlement from system inputs — connection stock, valid ISP recharge events, SLA eligibility, and Enforcement signals. Produces versioned, forward-effective, auditable entitlement records for base payout, bonus uplift, and financial impact states. Does NOT execute cash movement (Payment OS) or govern asset custody (Asset Recovery OS). Design: "If money is exciting, you built a casino."

**Scope:** Base payout computation (C01 per valid recharge — unconditional), monthly bonus computation (recharge count x tier rate, binary SLA gate), carry fee accrual (idle NetBox debit), FPV financial holds/deductions, exit settlement, CI intervention support disbursement. CSP recharge and customer recharge are structurally separate (BDN-SYSTEM-01). No event outside the defined Event Universe may affect entitlement.

**Primitives:** P3 (System Pricing Integrity — universal rate card, non-negotiable), P4 (Risk Centralization — system absorbs demand volatility), P5 (Quality-Gated Growth — bonus gated on COMPLIANT), P7 (No Territory Entitlement — no geography/tenure/volume modifiers), P8 (Visibility — CSP sees tier, metrics, band ranges), F1 (Income Predictability), E1 (No Retroactive Changes — immutable records), E2 (No Discretionary Deductions), S1 (No Multi-Lever Punishment).

**States:** COMP_STATE_FULL (default) → COMP_STATE_BONUS_SUSPENDED (RESTRICTED) → COMP_STATE_FINANCIAL_HOLD (FPV) → COMP_STATE_PAYOUT_FROZEN (SUSPENDED) → COMP_STATE_SETTLED (terminal/exit). Severity ordering: highest active posture wins. POSTURE_UNVERIFIED is a transient processing flag, not a state.

**Key Parameters:** C01 (base payout=₹300/recharge), C02 (bonus window=monthly), C03-GOOD/VG/EXC (bonus tier rates — TBD), C04 (carry fee rate/day), C05 (idle threshold=15 days), C06 (Stability Band Parameter — wide for Wave 1), C07 (rate card version=v1.0), C08 (retrieval window cap). Calibration mode: min 6 cycles + Quality OS Autonomous as prerequisites.

---

## 5. Connection Lifecycle OS (v1.3 LOCKED)

**Objective:** Single structural authority for the connection object — what states it can be in, what events move it between states, and what signals those transitions emit. The connection is the atomic economic unit of the system. Adjacent OSes consume connection state; none define it. Transitions are deterministic from system-verifiable events. Does NOT manage CRM, retention, quality, compensation, devices, or zones.

**Scope:** Canonical state machine, valid transitions, event taxonomy with standardized payloads, idempotency rules, signal emission to D&A/Quality/Capacity/Custody/Dashboard. Recharge authority: RECHARGE_VALIDATOR (CSP ISP recharge only) — customer recharge is separate (CAEO). Two detection channels: CSP-initiated and telemetry-initiated, same validation gate.

**Primitives:** P1 (System-Led Demand — connection is system-created), P2 (Customer Ownership Centralized), P4 (Risk Centralization), P8 (Role-Appropriate Visibility), P10 (Exit Easier Than Violation — deactivation always available), P11 (Replaceability — connections can be reassigned), E1 (No Retroactive Changes), E3 (No Invisible Starvation — every state change emits signal), S3 (Exit Is Valid).

**States (6):** REQUESTED (awaiting allocation) → PENDING_INSTALL (CSP assigned, awaiting physical install) → ACTIVE (live service, counted as stock) → PAUSED (recharge expired, not counted) → PENDING_DEACTIVATION (settlement in progress) → DEACTIVATED (terminal). Only ACTIVE counts for stock, quality measurement, and compensation eligibility.

**Key Parameters:** P74 (install window=72hrs), P75 (request expiry=7 days), P76 (pause max duration=90 days), P77 (deactivation timeout=30 days), P78 (install retry max=3), P79 (activation confirmation window=4hrs), P80 (pause max episodes=5). Event-driven parameter binding.

---

## 6. Customer Access Entitlement OS (v1.0 LOCKED)

**Objective:** Prevents conflation of customer access entitlement with connection supply state. Answers "does this customer have internet right now?" with exactly one authoritative signal. Resolution layer combining two inputs: entitlement validity (customer payment truth) and supply availability (CL OS). Not a pure entitlement ledger — produces resolved access truth from two independent dimensions.

**Scope:** Customer-facing resolved access state on active connections, captive portal enforcement/release decisions, entitlement extension for supply disruptions, access state publication to customer app/SR OS/Visibility. Instantiated only at connection activation (T1). Pre-activation entitlement is payment domain, not CAEO. Customer recharge is separate from CSP recharge (BDN-SYSTEM-01).

**Primitives:** P1 (User Centricity — customer experience of "internet works" governed here), P4 (Risk Centralization — system absorbs dual-recharge complexity), P8 (Transparency — single truth surface for customer app rendering).

**States (3):** CAEO_STATE_ENABLED (valid entitlement + active supply = internet works), CAEO_STATE_BLOCKED (entitlement invalid — captive portal on active supply, full cut on paused supply), CAEO_STATE_BLOCKED_BY_SUPPLY (CL OS paused — full cut, entitlement clock continues, disruption counter accrues for potential extension).

**Levers (4):** ENFORCE_CAPTIVE_PORTAL (block access on BLOCKED+ACTIVE), RELEASE_CAPTIVE_PORTAL (restore on recharge), EXTEND_ENTITLEMENT (extend by disruption duration if >= threshold — no money moves), EMIT_ACCESS_STATE (publish on every transition). Key params: P_CAEO_EXTENSION_THRESHOLD, P_CAEO_GRACE_WINDOW (default 0s).

---

## 7. Demand & Allocation OS (v1.4 LOCKED)

**Objective:** Single structural authority for "who serves this connection now?" — covers new assignments, retries, reschedules, exit/enforcement/capacity-triggered reassignments. All allocation decisions are system-led (P1), quality-gated (P5), non-territorial (P7). Routing maximizes customer experience — not distribution fairness. Never redistributes existing connections for symmetry.

**Scope:** All allocation event types (new, retry, reschedule, slot change, exit/enforcement/capacity/custody reassignment) through one routing engine. Allocation persistence (sticky post-acceptance, re-entry only on structural triggers). 3-stage routing: Stage 1 (eligibility gate), Stage 2 (quality-band ranking), Stage 3 (load ratio tiebreak). Does NOT schedule technicians, execute installs, communicate decisions, determine compensation, or define zones.

**Primitives:** P1 (System-Led Demand), P5 (Quality-Gated Growth), P7 (No Territory Entitlement), P8 (Role-Appropriate Visibility — CSP sees exposure band not algorithm), P11 (Replaceability), E1 (No Retroactive Changes), E3 (No Invisible Starvation), F2 (Allocation Fairness — deterministic, auditable), F4 (Transparency), S2, S3 (Exit Is Valid).

**States:** Allocation (per connection): UNASSIGNED→ASSIGNED→ACCEPTED→ACTIVE→REALLOCATION_PENDING→REASSIGNED (or DECLINED→UNASSIGNED). Exposure (per CSP per zone): ELIGIBLE_FULL/REDUCED/BASELINE/CAPPED, INELIGIBLE_QUALITY/EXIT/ENFORCEMENT/CAPACITY. Concentration triggers INV-DAO-16 tiered escalation (Tier 1 advisory → Tier 2 remediation → Tier 3 growth throttle).

**Key Parameters:** P40 (unassigned max=4hrs), P41 (acceptance window=2hrs), P42 (compliant cycles for full=3), P43 (recovery window=2 cycles), P44 (reduced exposure=0.5x), P45 (ramp=2 cycles), P46 (capacity cap=zone-specific), P49 (reallocation grace=1hr), P50 (retry max=3), P51 (cooldown=24hrs), P55 (realloc batch=15%), P56 (concentration alert=60%), P57 (same-connection reassign max=2), P58/P59 (sustained concentration cycles/zone multiplier).

---

## 8. Enforcement & FPV OS (v1.6 LOCKED)

**Objective:** Determines CSP eligibility posture based on sustained quality states (performance track) and integrity events (FPV track). Converts Quality truth into participation consequences. Emits triggers — executes zero consequences itself. Two parallel state machines that never merge.

**Scope:** Performance track (reactive to Quality OS composite states — pattern-based escalation), integrity track (independent FPV detection — fraud, damage, safety, data misuse — bypasses P15 visibility delay). Emits triggers to Compensation (bonus pause/freeze), D&A (routing taper/zero), Exit (B1 assessment/B2 termination), CI OS (CAPABILITY_RESET_TRIGGERED). Does NOT compute SLA, routing, bonuses, or exit decisions.

**Primitives:** P6 (Pattern-Based Enforcement — sustained states not individual events), P5 (Deterministic Governance — same inputs = same outcome), P8 (Role-Appropriate Visibility — PATTERN_WATCH internal, RESTRICTED visible), P10 (Exit Easier Than Violation — PRE_EXIT requires CI_EXIT_RECOMMENDED), P11 (Replaceability).

**States:** Performance: ENF_STATE_CLEAR→PATTERN_WATCH (AT_RISK, immediate)→RESTRICTED (NON_COMPLIANT for E02 windows)→PRE_EXIT (E03 windows + CI_EXIT_RECOMMENDED). Auto-clear on COMPLIANT, hold on RECOVERY. Integrity: FPV_CLEAR→FPV_FLAGGED (per EVS, P15 bypass)→SUSPENDED (confirmed)→TERMINATED (critical/timeout, irreversible, triggers B2).

**Key Parameters:** E01 (pattern watch entry=1, fixed), E02 (restriction entry=TBD windows), E03 (pre-exit entry=TBD windows), E04 (FPV investigation window=TBD days), E05 (auto-suspension on timeout), E06 (recovery=HOLD), E07 (recovery clear=AUTO_CLEAR). 10 system levers. FPV damage types: DEVICE_DAMAGE, DISINTERMEDIATION, FRAUD, SAFETY, DATA_MISUSE.

---

## 9. Execution Tracker (v2.22 — Meta-Document)

**Nature:** Not a standard OS. This is the program-level execution tracker for the entire OS system. Tracks amendment status, build spec readiness, pristine audit resolutions, and deferred items.

**Program State:** 13 locked OSes (12 original + CAEO). 15 services + 2 named surfaces. 109 canonical events (ESR v2.7). 175 parameter IDs (SPR v1.8). 43 BDN items resolved. 9 V2 deferred items.

**Build Spec Readiness:** 12 services READY, 3 BLOCKED (ES+XS on EVS v1.0 draft, CAES on Captive Portal Spec, ONB on Onboarding Spec lock). All 14 pristine audit issues resolved.

**V2 Deferred Items (key):** Complaint suppression signal detection, ML zone reclassification, self-acquired connection model, STRICT settlement reserve, SR misclassification re-eval, exogenous downtime classification, B1 economic trigger (contribution margin), R1 behavioral risk detection.

---

## 10. Exit OS (v1.7 LOCKED)

**Objective:** Deterministically governs CSP exit as a bounded, per-CSP state machine. Ensures controlled relationship closure without discretion while preserving customer access and system fairness. Monotonic state progression. Partner obstruction never blocks progression.

**Scope:** Accepts exit triggers (voluntary, B1 system viability, B2 integrity termination). Classifies exit type. Tracks risk posture (R0/R1/R2 orthogonal overlay). Manages 7-state progression with levers across 5 classes. Emits cross-OS triggers to 8 downstream OSes. Manages timers with SPR-governed durations. Drives to terminal S6 within bounded time. Does NOT compute entitlement, move money, determine custody, interpret SLA, or execute routing.

**Downstream triggers (key):** EXIT_TRIGGER_TRANCHE_1/TRANCHE_2 → Payment OS (wallet SETTLING, settlement tranches). EXIT_TRIGGER_SETTLEMENT → Compensation OS (final settlement). EXIT_TRIGGER_ASSET_RECONCILE → Asset Custody OS. EXIT_TRIGGER_ROUTING_REDUCE/FREEZE/REROUTE → D&A OS. EXIT_TRIGGER_UPSIDE_PAUSE → Compensation OS. EXIT_COMPLETED (S6) → Payment OS wallet CLOSED.

**Primitives:** P4 (Risk Centralization — partner cannot override timers), P6 (Pattern-Based Enforcement — R1 requires pattern, R2 requires single proof), P8 (Visibility — CSP sees state/timeline, not risk classification), E1 (No Retroactive), E2 (No Discretionary Deductions — base protected through S5), E3 (No Invisible Starvation), F1 (Income Predictability), F4 (Transparency).

**States (7):** S0 (ACTIVE) → S1 (EXIT_DECLARED) → S2 (NOTICE_PERIOD, skippable for R2/B2) → S3 (ROUTING_RESTRICTED) → S4 (EXECUTION, point of no return) → S5 (OFFBOARDING, forced S6 at P36) → S6 (EXIT_COMPLETE, terminal). Risk overlay: R0 (Cooperative) → R1 (Uncertain, pattern) → R2 (Hostile, single proof). B1 abortable before S4.

**Key Parameters:** P23 (notice=14 days), P31 (S3 duration=3 days), P32 (S4 max=21 days), P33 (S5 base=7 days), P36 (S5 absolute cap), P34 (post-exit monitoring=90 days). B1 triggers: P37 (routing failures=5 in 7 days), P38 (ignored alerts=3 in 14 days), P39 (margin<0% for 60 days). R1 domains: responsiveness (P25), task completion (P26), workflow evasion (P27).

---

## 11. Payment & Settlement OS (v2.0.1 LOCKED)

**Objective:** Executes wallet mutation, settlement, and withdrawal strictly from Compensation OS entitlement records and posture state. Enforces release gating (freeze), deterministic settlement cycles, and reconciles asset/enforcement impacts. Payment OS is reason-agnostic for all debit instructions — executes generic debit pattern with reason_code for audit only. "Payment OS moves money. It does not decide money."

**Scope:** Wallet credit/debit execution, liability ledger (separate from wallet, auto-adjusts, types: carry fee overflow + damage/loss excess + FPV debit overflow), three-balance model (WALLET_BALANCE, RESERVED_FOR_SETTLEMENT, AVAILABLE_BALANCE), twice-weekly settlement (atomic per-CSP credit, no settlement state machine), withdrawal as atomic debit-execute-or-rollback (no INITIATED state, no reservation, synchronous banking per ASM-PAY-06), deposit ledger, cross-ledger transfers, exit settlement in deterministic tranches, POST_EXIT_RECOVERABLE_DUE for forced S6. Does NOT compute entitlement, interpret SLA, apply discretionary corrections, or receive any signal directly from Enforcement OS (all freeze signals route through Compensation posture per INV-PAY-11).

**Primitives:** P4 (Risk Centralization — system-guaranteed settlement cadence), P6 (Pattern-Based — freeze responds to posture, not single events), P8 (Visibility — wallet/liability/deposit visible real-time), E1 (No Retroactive — settled transactions immutable), E2 (No Discretionary Deductions), E3 (No Invisible Starvation), F1 (Income Predictability — fixed settlement days), F4 (Transparency — line-item traceability).

**States:** Wallet: ACTIVE (credits flow, withdrawals open) → HOLD (credits flow, withdrawals blocked) → FROZEN (credits flow, withdrawals blocked) → SETTLING (exit tranches, irreversible, posture changes recorded but don't alter state) → CLOSED (archived). Wallet state exclusively follows Compensation posture (COMP_POSTURE_CHANGED). Freeze blocks withdrawal, not accrual. FROZEN exit follows §4.1 mapping (FULL/BONUS_SUSPENDED→ACTIVE, FINANCIAL_HOLD→HOLD). Withdrawal: 2 terminal outcomes only — COMPLETED (bank success, wallet debited) or FAILED (bank failure, wallet unchanged). No INITIATED state.

**Wallet mutation priority:** (1) Liability auto-adjust, (2) Settlement reservation, (3) Carry fee / FPV deduction, (4) Withdrawal, (5) Cross-ledger transfer. System obligations before CSP choices. Per-event at execution time, not batch-wide.

**Key Parameters:** Settlement cadence (twice-weekly, P193), batch time (P194, default 23:00 Asia/Kolkata), Rs.0 withdrawal minimum, liability auto-adjust (100% of credit until liability=0), negative wallet disallowed, zero interest/penalty. Withdrawal: P175 (withdrawal days), P176 (max per day, default=1). Cross-ledger gate: AVAILABLE_BALANCE (not WALLET_BALANCE — respects settlement reservation). Exit: Tranche 1 (wallet post auto-adjust), Tranche 2 (deposit minus asset recovery). Reconciliation: P195 (daily 02:00 Asia/Kolkata).

**Key events consumed:** SETTLEMENT_LOCKED, SETTLEMENT_CORRECTION_ISSUED, COMP_POSTURE_CHANGED, COMP_INTERVENTION_SUPPORT_CREATED (all from Compensation OS v1.9). CUSTODY_STATE_CHANGED, CUSTODY_CARRY_FEE_ACCRUED, CUSTODY_CONDITION_CLASSIFIED, ASSET_LIABILITY_SETTLED (from Asset Custody OS). EXIT_TRIGGER_TRANCHE_1, EXIT_TRIGGER_TRANCHE_2 (from Exit OS v1.7). EXIT_TRIGGER_OFFBOARD_EXTEND removed — Payment OS doesn't need timer extension signal.

**Key events emitted:** WITHDRAWAL_COMPLETED, WITHDRAWAL_FAILED, EXIT_COMPLETED (exit_financial_status: CLEAN/RESIDUAL_DUE/WRITTEN_OFF), DEPOSIT_BALANCE_UPDATED (8 deposit entry types: INITIAL_DEPOSIT, DEVICE_ISSUED, DEVICE_RETURN_CREDIT, DAMAGE_CLAIM, LOSS_RECOVERY, SECURITY_PAID, SECURITY_FROM_WALLET, SETTLEMENT_RELEASE).

---

## 12. Quality OS (v1.10 LOCKED)

**Objective:** Produces deterministic, pattern-based execution truth for every connection. Prevents discretionary, event-level interpretation of service performance. Quality OS produces truth — other OSes act on it. Does not enforce, allocate, or compensate.

**Scope:** Four independent quality domains (Installation Integrity, Service Stability, Service Resolution, Complaint Experience), domain-level states, composite SLA state derivation, telemetry reliability gating, recovery window tracking, zero-active-base handling, SR pipeline health validation. Zone-differentiated thresholds (ZC-A/B/C) for Service Stability. Calibration mode: min 6 cycles before Autonomous.

**Primitives:** P4 (Risk Allocation — SLA states determine if trust in CSP is justified), P6 (Enforcement & Governance — pattern-based evidence for enforcement, not opinion).

**States:** Domain-level (per domain): COMPLIANT / AT_RISK / NON_COMPLIANT. Composite SLA: QUAL_STATE_COMPLIANT (all 4 domains compliant) → QUAL_STATE_AT_RISK (P13+ domains at risk, none non-compliant) → QUAL_STATE_NON_COMPLIANT (any domain non-compliant, or P14 domains at risk, or chronic at-risk beyond P17) → QUAL_STATE_RECOVERY (improving, recovery window counting). INSUFFICIENT_DATA and NOT_EVALUABLE_ZERO_BASE excluded from enforcement/compensation.

**Key Parameters:** P01 (evaluation window), P02-P04 (uptime thresholds), P05-P07 (resolution window/breach counts), P08-P09 (rework rates), P10/P11 (recovery windows), P12 (pattern minimum connections), P13/P14 (composite triggers), P15 (visibility delay — must < P01), P16 (pull ratio review), P17-SS/SR/IQ/CE (chronic at-risk windows per domain), P18 (installation sample minimum), telemetry gates (min coverage=80%, max gap=2hrs).

---

## 13. Support & Resolution OS (v1.2 LOCKED)

**Objective:** Single governed lifecycle for service issues — from intake to resolution signal. Converts service problems into governed resolution outcomes and reliable service-truth signals. Prevents incomplete truth, inconsistent classification, and corrupted downstream signals. Multi-channel intake → classification → task → resolution → COMPLAINT_RESOLUTION_SIGNAL to Quality OS.

**Scope:** Multi-channel intake (customer app, call center, telemetry, social, field), three-layer classification engine (raw→primary class→secondary subtype), complaint-to-task translation, executor routing (CSP or Platform — deterministic), resolution lifecycle with dual clock model, escalation tiers, verification sequence (telemetry first, then customer), COMPLAINT_RESOLUTION_SIGNAL emission. Does NOT govern requests, calculate SLA, determine compensation, or trigger enforcement.

**Primitives:** P1 (System-Led Demand — classification/routing system-defined), P2 (Customer Ownership Centralized), P4 (Risk Centralization), P6 (Pattern-Based — signals for pattern detection), P8 (Visibility — CSP sees task/timer, not source channel/taxonomy), P9 (Feedback Without Bargaining — resolution is system fact), E3 (No Invisible Starvation).

**States (10):** INTAKE → CLASSIFIED → ASSIGNED (first-response SLA: P_SR_RESPONSE_WINDOW) → ESCALATED (Tier 0/1/2) → PENDING_VERIFICATION (telemetry check P98, then customer P97) → RESOLVED → CLOSED (terminal, signal emitted). Also: UNRESOLVABLE (terminal, max escalations), REDIRECTED (reclassified as REQUEST, no signal), RECLASSIFIED_TO_PLATFORM (router fault confirmed).

**Key Parameters:** P89 (classification timeout=5min), P90 (task creation=10min), P91 (resolution SLA standard=4hrs), P92 (installation=24hrs), P93 (escalation window=2hrs), P94 (dedup=15min), P95 (max escalation=2), P97 (customer verification=2hrs), P98 (telemetry confirmation=15min), P99 (max contact=3), P100 (routing retry=3), P_SR_RESPONSE_WINDOW (20-30min), P_SR_RECLASS_WINDOW (24-48hrs).

---

## 14. Visibility OS (v1.3 LOCKED)

**Objective:** Single structural authority for the read model layer. Defines what system truth becomes visible, to whom, at what abstraction level, and through which projections. Read-only — consumes OS events, produces role-scoped projections. Visibility must reveal truth without revealing system strategy. Latency is a governance decision, not engineering default.

**Scope:** Visibility principals (4 roles), signal exposure rules (EXPOSED/ABSTRACTED/SUPPRESSED per role per signal), latency tier assignments (L1/L2/L3), information asymmetry rules, read model state management (LIVE/STALE/UNAVAILABLE), suppression rules. Does NOT create system truth, emit state-mutating events, govern customer-facing visibility, or define UI/UX.

**Primitives:** P1 (System-Led Demand — routing/allocation mechanics suppressed from all), P5 (Quality-Gated Growth — CSP sees band outcome, not formula), P7 (No Territory Entitlement — zone data scoped to own zones), P8 (Role-Appropriate Visibility — core primitive), P9 (Feedback Without Bargaining — methodology suppressed), P11 (Replaceability — redundancy analysis suppressed from CSP), E1 (No Retroactive Changes — append-only audit), E3 (No Invisible Starvation — stale/unavailable flagged to actors).

**Roles:** R1 (CSP — own data only, never sees peers), R2 (Ops — system-wide operational, some mechanics suppressed), R3 (Strategy — aggregated metrics/structural health), R4 (Engineering — runtime/infra health, no economic data). Allocation routing logic is SUPPRESSED from ALL roles.

**Key Parameters:** P81 (L1 latency=60s), P82 (L2=5min), P83 (L3=1hr), P84 (stale→unavailable=3x tier max), P85 (audit retention=365 days), P86 (routing failure alert threshold=3), P87 (exposure direction window=2 cycles).

---

