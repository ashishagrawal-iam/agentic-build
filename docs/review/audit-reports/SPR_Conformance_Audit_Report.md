# SPR Conformance Audit Report
## SPR v1.17 (March 23, 2026) vs Current OS Corpus (April 7, 2026)

---

## Verdict: SPR v1.17 is STALE — requires v1.18 amendment

SPR was locked 2 weeks before the reconciliation cycle. 29 findings across 5 check categories. No P-number collisions. All issues are mechanical.

---

## Summary

| Category | Count | Severity |
|---|---|---|
| Stale OS version refs in section headers | 11 | HIGH (mechanical) |
| Missing parameters (in OS, not in SPR) | 6 | CRITICAL |
| Default mismatches | 7 | 1 CRITICAL, 2 HIGH, 3 MEDIUM, 1 MEDIUM |
| Deprecated alignment | 1 | HIGH (P105 still active in SPR) |
| Key/unit mismatches | 2 | HIGH (P135 unit conflict) |
| Collisions | 0 | Clean |

---

## CRITICAL Findings (act first)

### 6 Missing Parameters — need P-number assignment

| OS Param | OS Source | Default | Needs P-number |
|---|---|---|---|
| C09 (POSTURE_UNVERIFIED timeout) | Compensation v2.3 | 2 cycles | Yes → P197 |
| P_ACO_EMISSION_CADENCE | ACS v1.8 | Daily | Yes → P198 |
| P_DA_OVERRIDE_EXPIRY | D&A v1.7 | <= P_EO_MAX_DURATION | Yes → P199 |
| P_DA_REALLOCATION_MAX_DWELL | D&A v1.7 | Calibration TBD | Yes → P200 |
| P_CI_WALLCLOCK_FALLBACK_HOURS | CI v1.6 | TBD | Yes → P201 |
| P_ZONE_INACTIVE_PERSISTENCE | CC v1.6 | TBD | Resolve vs P135 first |

### P157 100x Default Mismatch

SPR says P_SR_ESCALATION_WINDOW = **20-30 minutes**. SR OS v1.4 says **48 hours** (set by B-SR-4). This is a 100x discrepancy — SPR must be updated.

---

## HIGH Findings

### P105 — Should be RETIRED
SPR still lists P105 (CI_INTERVENTION_WINDOW_CYCLES) as **active**. CI OS v1.6 removed it in v1.4 (B-CI-2). SPR must mark RETIRED.

### P135 — Ownership + Unit Conflict
SPR registers P135 under Exit OS (key: `EX_ZONE_INACTIVE_PERSISTENCE`, unit: **cycles**).
CC OS v1.6 added `P_ZONE_INACTIVE_PERSISTENCE` (unit: **days**).
Same concept, different owner, different unit, different key. **Founder must decide:** Is this P135 (owned by CC, fix unit to days) or a new parameter?

### 7 Default Mismatches

| SPR Param | SPR Default | OS Default | OS Source |
|---|---|---|---|
| P137 CI_RELAPSE_MEMORY_WINDOW | TBD | **12 cycles** | CI v1.6 (B-CI-1) |
| P152 CAP_CONTINUITY_MAX_DURATION | TBD | **240 days** | CC v1.6 (B-CC-6) |
| P154 SR_RECLASS_WINDOW | 24-48 hours | **48 hours** | SR v1.4 (B-SR-4) |
| P155 SR_REOPEN_WINDOW | 24 hours | **48 hours** | SR v1.4 (B-SR-4) |
| P156 SR_RESPONSE_WINDOW | 20-30 min | **1 hour** | SR v1.4 (S1-3) |
| P157 SR_ESCALATION_WINDOW | 20-30 min | **48 hours** | SR v1.4 (B-SR-4) |
| P159 ACO_WRITE_OFF_WINDOW | 30-60 days | Team proposes | ACS v1.8 (B-AC-3) |

### P08 Description Stale
SPR says "auto-suspension **if E05=true**." E05 is now mandatory true (S2-4, Enforcement v1.9). Remove conditional language.

---

## MEDIUM/LOW Findings

- P134 key mismatch: SPR `EX_U2_MAX_DAYS` vs Exit OS `P_U2_MAX_DAYS` (minor)
- P136/P137 key aliases: documented in SPR, acceptable
- 11 stale OS version references in SPR section headers (all mechanical)

---

## Recommended: SPR v1.18 Amendment

| Action | Count |
|---|---|
| Update 11+ section headers to current OS versions | 11 |
| Register 5 new params as P197-P201 | 5 |
| Resolve P135 vs P_ZONE_INACTIVE_PERSISTENCE (founder decision) | 1 |
| Mark P105 as RETIRED | 1 |
| Update 7 defaults to match OS values | 7 |
| Update P08 description (remove E05 conditional) | 1 |
| **Total edits** | **~26** |

---

*SPR Conformance Audit — 29 findings, 0 collisions, all mechanical except P135 ownership (1 founder decision).*
