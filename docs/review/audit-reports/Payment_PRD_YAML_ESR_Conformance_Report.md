# Payment Settlement PRD YAML — ESR Conformance Report

**Verdict: FAIL — YAML must be regenerated**

**YAML:** `payment-settlement-prd.yaml` (targets Payment OS v2.1)
**Current:** Payment OS v3.2, ESR v2.22, ACS v1.8, Compensation v2.3, Exit v1.10

---

## Why it fails

The YAML was built against Payment OS v2.1 (batch settlement model). Payment OS v3.0 was a paradigm shift to per-event credits. The entire credit pipeline, balance model, and several event contracts are obsolete.

---

## 8 Critical Violations (block build)

| # | Finding | Impact |
|---|---|---|
| C-1 | Consumes **SETTLEMENT_LOCKED** — DEPRECATED in ESR v2.20 | Event will never arrive. Entire settlement flow is dead code. |
| C-2 | Consumes **SETTLEMENT_CORRECTION_ISSUED** — DEPRECATED in ESR v2.20 | Same. Dead code. |
| C-3 | **COMP_CONNECTION_CREDIT_ISSUED not consumed at all** — this is the sole credit ingress for PS v3.0+ | Wallet will never receive credits. No money flows. |
| C-4 | Emits **EXIT_COMPLETED** — XS is authoritative emitter per ESR, not PS | Authority violation. PS should emit SETTLEMENT_EXECUTION_COMPLETE instead. |
| C-5 | **ASSET_LIABILITY_SETTLED** has deposit_applied/residual fields — removed in ESR v2.22 (B-AC-1) | Deserialization failure on v2 payload. |
| C-6 | **CUSTODY_STATE_CHANGED** enum completely wrong — 5 values vs 9 in ESR | ISSUED/ACTIVE don't exist. CUSTODIED/DEPLOYED/IDLE/WRITTEN_OFF/REASSIGNED missing. |
| C-7 | **CUSTODY_CARRY_FEE_ACCRUED** payload fundamentally different — per-device monetary vs per-CSP units | YAML expects feeAmount in paise; ESR sends total_accrual_units. Violates INV-ACO-03. |
| C-8 | **EXIT_TRIGGER_TRANCHE_1/2** don't exist as separate events — ESR has one EXIT_TRIGGER_SETTLEMENT with discriminator | Handlers registered for events that never arrive. |

## 12 Structural Violations

| # | Finding |
|---|---|
| S-1 | COMP_POSTURE_CHANGED: YAML has `reason` (string), ESR has `trigger_event_ref` (UUID) |
| S-2 | COMP_POSTURE_CHANGED: enum values missing COMP_STATE_ prefix |
| S-3 | COMP_POSTURE_CHANGED: previous_posture required in ESR, optional in YAML |
| S-4 | COMP_INTERVENTION_SUPPORT_CREATED: field names wrong (supportAmount vs amount) |
| S-5 | CUSTODY_CONDITION_CLASSIFIED: YAML has claimAmount (paise) — doesn't exist in ESR (units only) |
| S-6 | BANK_ACCOUNT_ADDED/DEACTIVATED: not registered in ESR |
| S-7 | DEPOSIT_BALANCE_UPDATED: DEPOSIT_FORFEITURE not in ESR entry_type enum |
| S-8 | DEPOSIT_BALANCE_UPDATED: missing cross_ledger_ref field |
| S-9 | All partition keys use `csp-{id}` prefix format — ESR uses raw entity_id |
| S-10 | CUSTODY events use `device_id` — ESR uses `netbox_id` |
| S-11 | Three-balance model (RESERVED_FOR_SETTLEMENT) is obsolete since v3.0 |
| S-12 | COMP_INTERVENTION_SUPPORT_CREATED may route through COMP_CONNECTION_CREDIT_ISSUED now |

## 6 Hygiene Issues

| # | Finding |
|---|---|
| H-1 | **56 camelCase field names** — all must be snake_case per CLAUDE.md Rule 2 |
| H-2 | os_ref = v2.1, current = v3.2 |
| H-3 | All dependency OS versions stale (Comp v1.9, ACS v1.3, Exit v1.7) |
| H-4 | WITHDRAWAL_FAILED failure_reason: free string in YAML, enum in ESR |
| H-5 | WITHDRAWAL_INITIATED event missing (ESR requires it in withdrawal lifecycle) |
| H-6 | SETTLEMENT_EXECUTION_COMPLETE missing (should replace EXIT_COMPLETED emission) |

---

## Recommendation

**Do not build from this YAML.** Regenerate against:
- Payment OS v3.2
- ESR v2.22
- Compensation OS v2.3 (COMP_CONNECTION_CREDIT_ISSUED with signed amounts)
- ACS v1.8 (liability-only, daily cadence, canonical signal names)
- Exit OS v1.10 (EXIT_TRIGGER_SETTLEMENT, not TRANCHE_1/2)

---

*26 distinct findings + 56 field naming violations. 8 critical. YAML is 3 major versions behind.*
