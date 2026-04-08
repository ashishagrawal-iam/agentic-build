# UX Skill Field Test — Log Template

**Version:** v1.0
**Purpose:** Structured capture of every skill check result against a live spec. Prevents anecdotal learning.

---

## Test Metadata

| Field | Value |
|---|---|
| **Spec under test** | [e.g., Wallet Visual Spec v1.3 LOCKED] |
| **Surface tags** | [e.g., EXECUTION + MONEY] |
| **Skills loaded** | [e.g., SK_A (all) + SK_B (all) + SK_C (27,30,31) + SK_AP] |
| **Tester** | [Claude / Consultant / Agent name] |
| **Date** | |
| **Spec line count** | |

---

## Log Format

One row per check. Every `if` statement in the skill that fires (PASS or FAIL) gets a row.

| Column | Values | Notes |
|---|---|---|
| **check_id** | `SK{skill#}.{check#}` (e.g., SK1.3, SK13.2) | Unique per check within a skill |
| **skill** | Skill name | e.g., "Server Data Fidelity" |
| **rule_source** | Source rule ID | e.g., A1, B6, AP9 |
| **check_type** | `D` = deterministic, `J` = judgment | Tag honestly |
| **element** | What was checked | e.g., "wallet.availableBalance", "Withdraw CTA", "gap between hero and CTA" |
| **result** | `PASS` / `FAIL` / `FLAG` | What the skill produced |
| **ground_truth** | `TRUE_FAIL` / `FALSE_FAIL` / `TRUE_PASS` / `MISSED` | Human/founder evaluation of whether the skill was right |
| **reason** | Why ground_truth differs from result (if it does) | e.g., "Skill says FAIL but design is intentionally different per founder decision" |
| **proposed_change** | What to change in the skill | e.g., "Add exception for founder-authorized deviations" / "Tighten check — this should have caught X" / "No change" |

---

## Ground Truth Definitions

| Value | Meaning | Action |
|---|---|---|
| **TRUE_FAIL** | Skill said FAIL. It's a real problem. | Skill is correct. Keep check. |
| **FALSE_FAIL** | Skill said FAIL. But the design is actually correct. | Skill is too aggressive. Relax check or add exception. |
| **TRUE_PASS** | Skill said PASS. Design is correct. | Skill is correct. No action. |
| **MISSED** | Skill said PASS. But there's a real problem the skill didn't catch. | Skill has a gap. Add check. |

---

## Summary Table (fill after test)

| Metric | Count |
|---|---|
| Total checks run | |
| TRUE_PASS | |
| TRUE_FAIL | |
| FALSE_FAIL (noisy) | |
| MISSED (gap) | |
| **Precision** (TRUE_FAIL / all FAILs) | |
| **Recall** (TRUE_FAIL / (TRUE_FAIL + MISSED)) | |

---

## Skill-Level Summary (fill after test)

| Skill # | Skill name | Checks run | TRUE_FAIL | FALSE_FAIL | MISSED | Verdict |
|---|---|---|---|---|---|---|
| 1 | Server Data Fidelity | | | | | |
| 2 | Label Reality Check | | | | | |
| 3 | Copy Structure Validation | | | | | |
| ... | ... | | | | | |
| 39 | Anti-Pattern Detector | | | | | |

**Verdict per skill:**
- ✅ KEEP — mostly TRUE_FAIL and TRUE_PASS
- ⚠️ TUNE — has FALSE_FAILs, needs relaxation or exception
- 🔴 REWRITE — too noisy or too many MISSED
- ➕ EXTEND — has MISSED issues, needs new checks

---

## Check-Type Distribution (fill after test)

| Check type | Total | TRUE_FAIL | FALSE_FAIL | MISSED |
|---|---|---|---|---|
| D (deterministic) | | | | |
| J (judgment) | | | | |

**Expected:** D checks should have near-zero FALSE_FAIL. J checks will have some — that's acceptable if reasoning is documented.

---

## Proposed Rule Changes (fill after test)

| # | Check ID | Current behavior | Proposed change | Severity |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| ... | | | | |

---

## Example Row

| check_id | skill | rule_source | check_type | element | result | ground_truth | reason | proposed_change |
|---|---|---|---|---|---|---|---|---|
| SK1.1 | Server Data Fidelity | A1 | D | wallet.availableBalance | PASS | TRUE_PASS | Server sends display value | No change |
| SK1.4 | Server Data Fidelity | A1 | D | CTA enabled on stale data | FAIL | TRUE_FAIL | Wallet Home shows cached balance, withdraw CTA enabled — should be disabled on money surface | No change |
| SK2.1 | Label Reality Check | A2 | J | "निपटान के लिए आरक्षित" | FAIL | FALSE_FAIL | Skill flags "आरक्षित" as literary. But this is the locked canonical term from Terminology Lock. | Add exception: terminology-locked labels skip Annu Bhaiya test |
| SK15.1 | 2-Second Scan | B2 | J | Settlement timing not visible | FAIL | TRUE_FAIL | v1.3 excluded timing. §4.1 requires it. Skill correctly identifies the gap. | No change |
| SK18.3 | Action Channel Validation | B6 | D | Accept Return in overflow | — | MISSED | Skill didn't run against NetBox v2.2 (wrong surface tag). Need to ensure NetBox is tagged EXECUTION. | Add NetBox to test suite |

---

*Field Test Log Template v1.0 | Run against live specs before updating skills.*
