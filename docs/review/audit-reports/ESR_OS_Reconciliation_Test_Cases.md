# ESR-OS Reconciliation Test Cases
## Complete Test Suite Used Across All 13 OSes + ESR v2.23

**Date:** April 7, 2026
**Protocol:** Registry Update & Conformance Protocol v1.0 (RC-01 through RC-07)
**Scope:** 13 OSes × 7 checks = 91 check executions

---

## RC-01: Emitted Event Completeness

**Rule:** Every event in an OS's Writes-To section must exist in ESR with matching source_service.

### Test Cases

| ID | Test Case | Input | Expected | How Verified |
|---|---|---|---|---|
| RC01-01 | OS emits event that exists in ESR | OS Writes-To lists EVENT_X; ESR has EVENT_X with source_service = this OS's service | PASS | String match: OS event name → ESR event_type + source_service |
| RC01-02 | OS emits event NOT in ESR | OS Writes-To lists EVENT_Y; ESR has no entry for EVENT_Y | FAIL (S1) — missing event registration | Grep ESR for event name. Zero matches = finding. |
| RC01-03 | OS emits event but ESR lists different emitter | OS Writes-To lists EVENT_Z; ESR has EVENT_Z but source_service = different service | FAIL (S1) — emitter authority conflict | Compare OS service name vs ESR source_service field |
| RC01-04 | OS Writes-To uses OS-level signal name, ESR uses canonical name | OS says CUSTODY_PATTERN_BREACH; ESR says CUSTODY_PATTERN_UPDATED | CONDITIONAL PASS (S3) — name divergence with cross-ref | Check if ESR has a cross-reference note mapping OS signal name to canonical event |
| RC01-05 | OS emits event that is DEPRECATED in ESR | OS Writes-To lists SETTLEMENT_LOCKED; ESR marks it DEPRECATED | FAIL (S2) — OS emitting deprecated event | Grep ESR for DEPRECATED banner on event |

**Applied to:** All 13 OSes. Key findings:
- Payment OS: BANK_ACCOUNT_ADDED/DEACTIVATED not in ESR (RC01-02) → fixed in ESR v2.23
- Payment OS: WITHDRAWAL_INITIATED in ESR but PS v3.2 removed it (reverse of RC01-02) → deprecated in ESR v2.23
- D&A OS: ZONE_REDUNDANCY_PRESSURE/CRITICAL listed as emitted but CCS is actual emitter (RC01-03) → clarified
- Exit OS: Multiple EXIT_TRIGGER_* signals in Writes-To not in ESR as separate events (RC01-02) → accepted as OS contract language, not canonical events

---

## RC-02: Consumed Event Completeness

**Rule:** Every event in an OS's Reads-From section must exist in ESR with this OS's service listed as consumer.

### Test Cases

| ID | Test Case | Input | Expected | How Verified |
|---|---|---|---|---|
| RC02-01 | OS consumes event and is listed as ESR consumer | OS Reads-From lists EVENT_X from Service_A; ESR has EVENT_X with this OS's service in consumer list | PASS | Match OS Reads-From event → ESR consumer list |
| RC02-02 | OS consumes event but NOT listed as ESR consumer | OS Reads-From lists EVENT_X; ESR has EVENT_X but consumer list doesn't include this service | FAIL (S2) — consumer list gap | Grep ESR consumer list for service abbreviation |
| RC02-03 | OS consumes event that doesn't exist in ESR | OS Reads-From lists EVENT_Y; ESR has no entry | FAIL (S1) — phantom consumption | Grep ESR for event name |
| RC02-04 | OS consumes DEPRECATED event | OS Reads-From lists SETTLEMENT_LOCKED; ESR marks DEPRECATED | FAIL (S2) — consuming deprecated event | Check ESR DEPRECATED banner |
| RC02-05 | OS consumes event under different name than ESR canonical | OS says "deposit eligibility signal"; ESR says CUSTODY_CONDITION_CLASSIFIED | CONDITIONAL PASS (S3) if cross-ref exists | Check ESR cross-reference notes |

**Applied to:** All 13 OSes. Key findings:
- Payment OS: EXIT_COMPLETED consumed but PS not in ESR consumer list (RC02-02) → fixed in ESR v2.23
- Payment OS: COMP_INTERVENTION_SUPPORT_CREATED consumed per ESR but not in PS Reads-From (RC02-02) → flagged
- No OS consumed deprecated events (RC02-04 clean across all 13)

---

## RC-03: Payload Alignment

**Rule:** Every field referenced by an OS in consumed event handling must exist in the ESR payload for that event.

### Test Cases

| ID | Test Case | Input | Expected | How Verified |
|---|---|---|---|---|
| RC03-01 | OS handler references field that exists in ESR payload | OS handler reads `csp_id` from EVENT_X; ESR payload has `csp_id` (UUID, required) | PASS | Cross-check OS field reference → ESR payload table |
| RC03-02 | OS handler references field NOT in ESR payload | OS handler reads `deposit_applied` from ASSET_LIABILITY_SETTLED; ESR v2.22 removed this field | FAIL (S2) — phantom field reference | Search ESR payload for field name |
| RC03-03 | OS handler expects different type than ESR | OS expects `amount` as positive integer; ESR defines as signed non-zero integer | FAIL (S1) — type/semantic mismatch | Compare type + validation rules |
| RC03-04 | OS handler expects different enum values than ESR | OS expects 5 states; ESR has 9 states | FAIL (S1) — enum mismatch | Compare enum value lists exhaustively |
| RC03-05 | OS handler ignores required ESR field | ESR says `correction_ref` required when amount < 0; OS handler doesn't reference it | WARN (S3) — may cause silent processing errors | Check if OS handler logic depends on the field |
| RC03-06 | OS uses different field name than ESR for same concept | OS says `reason`; ESR says `trigger_event_ref` | FAIL (S2) — field name mismatch | String match field names |
| RC03-07 | ESR field is snake_case but OS references camelCase | OS says `previousPosture`; ESR says `previous_posture` | FAIL (S3) — naming convention violation | Check casing pattern |

**Applied to:** Spot-checked across key event boundaries:
- COMP_CONNECTION_CREDIT_ISSUED (CS→PS): signed amounts, correction_ref — verified v3 payload
- ASSET_LIABILITY_SETTLED (ACS→PS): total_liability only, no deposit_applied — verified v2 payload
- CUSTODY_STATE_CHANGED (ACS→PS): 9-state enum verified
- CUSTODY_CARRY_FEE_ACCRUED (ACS→PS): per-CSP units, not per-device monetary — verified
- COMP_POSTURE_CHANGED (CS→PS): trigger_event_ref (not reason), COMP_STATE_ prefix on enums — verified
- ENFORCEMENT_POSTURE_UPDATED (ES→CS,DAS): 4-value enum verified
- EVALUATION_CYCLE_CLOSED (QS→ES,CS): composite_state + domain_states payload verified

---

## RC-04: Event Name Alignment

**Rule:** OS event names must exactly match ESR canonical names. No aliases, no descriptions-as-names.

### Test Cases

| ID | Test Case | Input | Expected | How Verified |
|---|---|---|---|---|
| RC04-01 | OS event name matches ESR exactly | OS says COMP_CONNECTION_CREDIT_ISSUED; ESR says COMP_CONNECTION_CREDIT_ISSUED | PASS | Exact string match |
| RC04-02 | OS uses descriptive name instead of ESR canonical | OS says "carry-fee accrual units"; ESR says CUSTODY_CARRY_FEE_ACCRUED | FAIL (S3) — name divergence | Search ESR for the canonical name, compare |
| RC04-03 | OS uses parameterized signal name | OS says SLA_STATE_{CSP_ID}; ESR has no event by this pattern | WARN (S3) — OS-level contract language, not canonical event | Identify whether this is a state subscription pattern vs a bus event |
| RC04-04 | OS uses OS-level trigger name, ESR uses consolidated event | OS says ENFORCE_TRIGGER_RESTRICTION; ESR has ENFORCEMENT_POSTURE_UPDATED | WARN — OS describes behavioral intent, ESR defines wire format | Verify the OS trigger maps to the correct ESR event |
| RC04-05 | OS uses split event names, ESR uses single event with discriminator | OS says EXIT_TRIGGER_TRANCHE_1 / TRANCHE_2; ESR says EXIT_TRIGGER_SETTLEMENT with settlement_type enum | FAIL (S2) — naming divergence that could cause engineering errors | Verify discriminator enum covers all OS-named variants |
| RC04-06 | OS invents event name not in ESR | OS Writes-To lists EMERGENCY_OVERRIDE_WATCHDOG_FIRED; ESR has no entry | FAIL for canonical events, WARN for internal/diagnostic signals | Determine if event is canonical (bus-visible) or internal |

**Applied to:** All 13 OSes. Key patterns found:
- Enforcement OS: ENFORCE_TRIGGER_* signals are OS contract language, not canonical bus events (RC04-04)
- Exit OS: EXIT_TRIGGER_* signals — some canonical, some OS-level (RC04-04, RC04-06)
- D&A OS: Parameterized signal names in Reads-From (RC04-03)
- Quality OS: INSTALL_EVENT_COMPLETE/REWORK not formalized (RC04-06)
- Exit/Payment: TRANCHE_1/TRANCHE_2 vs EXIT_TRIGGER_SETTLEMENT (RC04-05)

---

## RC-05: Event Version Alignment

**Rule:** OS-referenced event versions must match ESR event_version.

### Test Cases

| ID | Test Case | Input | Expected | How Verified |
|---|---|---|---|---|
| RC05-01 | OS and ESR agree on event_version | OS references COMP_CONNECTION_CREDIT_ISSUED v3; ESR says event_version = 3 | PASS | Compare version numbers |
| RC05-02 | OS expects older version than ESR | OS handler built for v1 payload; ESR now at v2 (breaking change) | FAIL (S2) — consumer expects stale schema | Compare versions, check if breaking fields were removed/changed |
| RC05-03 | OS expects newer version than ESR | OS references v3; ESR only has v2 | FAIL (S2) — ESR not updated | Compare versions |
| RC05-04 | Neither side specifies version | OS doesn't mention version; ESR says event_version = 1 | WARN (S3) — versioning gap | Check if version is explicitly stated |
| RC05-05 | Version bumped but payload is backward-compatible | ESR bumped v1→v2 (added optional field); OS still references v1 | PASS — backward compatible | Check if changes are additive-only |

**Applied to:** All events with version changes:
- COMP_CONNECTION_CREDIT_ISSUED: v3 (signed amounts + correction_ref) — all consumers verified at v3
- COMP_ENTITLEMENT_UPDATED: v2 (upside_status removed) — consumers verified, no v1 dependencies
- ASSET_LIABILITY_SETTLED: v2 (deposit fields removed) — Payment OS verified at v2

---

## RC-06: Deprecated Event Cleanup

**Rule:** No OS may reference an ESR-deprecated event as actively consumed or emitted.

### Test Cases

| ID | Test Case | Input | Expected | How Verified |
|---|---|---|---|---|
| RC06-01 | OS does not reference any deprecated event | Scan OS for SETTLEMENT_LOCKED, SETTLEMENT_CORRECTION_ISSUED, WITHDRAWAL_INITIATED (deprecated) | PASS — no active references | Grep OS for deprecated event names |
| RC06-02 | OS references deprecated event in changelog only | OS changelog says "v3.0: SETTLEMENT_LOCKED removed" | PASS — historical reference, not active consumption | Verify reference is in changelog/version history, not Reads-From/Writes-To |
| RC06-03 | OS actively consumes deprecated event | OS Reads-From lists SETTLEMENT_LOCKED | FAIL (S2) — consuming deprecated event | Check if event appears in active interface sections |
| RC06-04 | OS actively emits deprecated event | OS Writes-To lists WITHDRAWAL_INITIATED | FAIL (S2) — emitting deprecated event | Check Writes-To section |

**Applied to:** All 13 OSes against 3 deprecated events (SETTLEMENT_LOCKED, SETTLEMENT_CORRECTION_ISSUED, WITHDRAWAL_INITIATED).
- Result: CLEAN across all 13 OSes. No active references to deprecated events.
- Payment OS v3.2 references SETTLEMENT_LOCKED only in version history (RC06-02 pattern) — acceptable.

---

## RC-07: Source OS Version Alignment

**Rule:** ESR source_ref for events emitted by each service must reference the current OS version.

### Test Cases

| ID | Test Case | Input | Expected | How Verified |
|---|---|---|---|---|
| RC07-01 | ESR section header matches current OS version | ESR §3.10 header says "Payment OS v3.2"; current PS is v3.2 | PASS | Compare ESR section header version vs current OS version |
| RC07-02 | ESR section header is stale | ESR header says "Quality OS v1.9"; current is v1.12 | FAIL (S3) — stale version ref | Compare versions |
| RC07-03 | ESR per-event source_ref cites old version | ESR event says "Source: ACS OS v1.3"; current ACS is v1.8 | PASS — acceptable. Per-event source_ref traces to the version that introduced the event (historical traceability per ESR-01) | Verify the cited version is when the event was first introduced |
| RC07-04 | ESR section header updated but per-event refs are historical | ESR §3.9 header says "ACS v1.8" but event CUSTODY_STATE_CHANGED says "Source: ACS OS v1.3" | PASS — section headers are current, per-event refs are provenance | Confirm both patterns are used correctly |

**Applied to:** All 13 ESR service sections.
- All section headers updated to current OS versions in ESR v2.22 (sweep applied earlier)
- Per-event source_ref lines cite historical versions — accepted as provenance traceability

---

## Cross-Cutting Test Cases (Applied Across All Checks)

### Multi-Consumer Divergence

| ID | Test Case | Input | Expected | How Verified |
|---|---|---|---|---|
| MC-01 | Same event consumed by 2+ services — verify consistent interpretation | COMP_CONNECTION_CREDIT_ISSUED consumed by PS and RMS | Both derive non-contradictory behavior (PS mutates wallet, RMS displays) | Compare consumer handler logic for same field values |
| MC-02 | Same event consumed by 2+ services — verify enum handling covers all values | ENFORCEMENT_POSTURE_UPDATED consumed by CS and DAS | Both handle all 4 enum values (ACTIVE/RESTRICTED/SUSPENDED/TERMINATED) | Compare enum lists in both consumer OSes |
| MC-03 | Consumer handles fewer enum values than producer emits | DAS handles 3 posture states (missing TERMINATED) | FAIL (S2) — incomplete enum handling | Compare consumer enum list vs ESR enum list |

### Signed Amount Conformance (CO-J1 specific)

| ID | Test Case | Input | Expected | How Verified |
|---|---|---|---|---|
| SA-01 | Producer emits positive amount (credit) | COMP_CONNECTION_CREDIT_ISSUED with amount = 30000, credit_type = CONNECTION_ENTITLEMENT | PS credits wallet | Verify PS handler logic for amount > 0 |
| SA-02 | Producer emits negative amount (correction) | COMP_CONNECTION_CREDIT_ISSUED with amount = -5000, credit_type = PROGRAM_CREDIT, correction_ref = "ref-123" | PS treats as debit, follows debit priority table | Verify PS handler logic for amount < 0 |
| SA-03 | Producer emits zero amount | COMP_CONNECTION_CREDIT_ISSUED with amount = 0 | Rejected at producer (validation: amount == 0 → reject) | Verify ESR validation rule |
| SA-04 | Negative amount without correction_ref | COMP_CONNECTION_CREDIT_ISSUED with amount = -5000, correction_ref absent | Rejected at producer (validation: correction_ref absent when amount < 0 → reject) | Verify ESR validation rule |
| SA-05 | Positive amount with correction_ref present | COMP_CONNECTION_CREDIT_ISSUED with amount = 30000, correction_ref = "ref-456" | Rejected at producer (validation: correction_ref present when amount > 0 → reject) | Verify ESR validation rule |
| SA-06 | credit_sequence ordering | Multiple COMP_CONNECTION_CREDIT_ISSUED events for same csp_id | PS processes in credit_sequence order | Verify PS ordering statement |
| SA-07 | Ordering within execution window | Credits and corrections in same window | Credits (amount > 0) applied first, then debits by priority table | Verify PS ordering rule |

### Event Version Migration

| ID | Test Case | Input | Expected | How Verified |
|---|---|---|---|---|
| VM-01 | Consumer handles current version | PS receives ASSET_LIABILITY_SETTLED v2 (total_liability only) | PS computes deposit offset from own truth | Verify PS handler doesn't expect deposit_applied/residual fields |
| VM-02 | Consumer receives old version payload | PS receives ASSET_LIABILITY_SETTLED v1 (with deposit_applied, residual) during replay | PS should handle gracefully (backward compat) or reject with version error | Verify PS version check logic |
| VM-03 | Producer bumped version, consumer not updated | ESR says COMP_ENTITLEMENT_UPDATED v2 (upside_status removed); consumer still reads upside_status | Consumer reads undefined field — silent failure | Verify consumer doesn't reference removed fields |

### Partition Key Conformance

| ID | Test Case | Input | Expected | How Verified |
|---|---|---|---|---|
| PK-01 | Partition key matches ESR entity scope mapping | entity_scope = csp → partition_key = csp_id (raw UUID) | No prefix, no formatting | Compare against ESR Section 1.1 mapping table |
| PK-02 | Partition key uses wrong format | partition_key = "csp-{csp_id}" (prefixed) | FAIL — ESR requires raw entity_id | String pattern check |
| PK-03 | Asset-scoped event uses netbox_id | entity_scope = asset → partition_key = netbox_id | Correct per ESR Section 1.1 | Verify field name is netbox_id not device_id |

### Base Envelope Completeness

| ID | Test Case | Input | Expected | How Verified |
|---|---|---|---|---|
| BE-01 | All 10 base envelope fields present | event_id, event_type, event_version, event_class, event_timestamp, source_service, entity_scope, entity_id, partition_key, correlation_id | All present per ESR Section 1 | Check emitted event schemas include all 10 fields |
| BE-02 | System-scoped event has no entity_id | entity_scope = system → entity_id absent | entity_id must not be present | Verify absence per ESR-07 |
| BE-03 | Correlation_id only on workflow chain events | Standalone event has correlation_id = null/absent | correlation_id must not be present on standalone events | Verify per ESR-08 |

---

## Deprecated Event Test Matrix

Events tested for RC-06 across all 13 OSes:

| Deprecated Event | ESR Version Deprecated | Replacement | Checked In |
|---|---|---|---|
| SETTLEMENT_LOCKED | v2.20 | COMP_CONNECTION_CREDIT_ISSUED | All 13 OSes — CLEAN |
| SETTLEMENT_CORRECTION_ISSUED | v2.20 | COMP_CONNECTION_CREDIT_ISSUED (correction) | All 13 OSes — CLEAN |
| WITHDRAWAL_INITIATED | v2.23 | None (atomic model — COMPLETED/FAILED only) | All 13 OSes — CLEAN |

---

## OS-Specific Test Execution Summary

| OS | RC-01 Tests Run | RC-02 Tests Run | RC-03 Spot Checks | RC-04 Tests | RC-05 Tests | RC-06 Tests | RC-07 Tests | Total |
|---|---|---|---|---|---|---|---|---|
| Quality v1.12 | 9 events | 6 events | 2 | 4 | 0 | 3 | 1 | 25 |
| Compensation v2.3 | 5 events | 8 events | 3 | 1 | 2 | 3 | 1 | 23 |
| Enforcement v1.9 | 4 events | 5 events | 2 | 3 | 0 | 3 | 1 | 18 |
| Exit v1.10 | 15 events | 6 events | 2 | 8 | 0 | 3 | 1 | 35 |
| CL v1.5 | 9 events | 6 events | 1 | 1 | 0 | 3 | 1 | 21 |
| SR v1.4 | 11 events | 4 events | 1 | 1 | 0 | 3 | 1 | 21 |
| Visibility v1.4 | 0 events | 10 events | 0 | 1 | 0 | 3 | 1 | 15 |
| D&A v1.7 | 12 events | 8 events | 1 | 5 | 0 | 3 | 1 | 30 |
| ACS v1.8 | 12 events | 4 events | 2 | 1 | 1 | 3 | 1 | 24 |
| CC v1.6 | 22 events | 7 events | 0 | 1 | 0 | 3 | 1 | 34 |
| CI v1.6 | 7 events | 4 events | 1 | 2 | 0 | 3 | 1 | 18 |
| CAEO v1.2 | 2 events | 6 events | 1 | 1 | 0 | 3 | 1 | 14 |
| Payment v3.2 | 8 events | 8 events | 5 | 4 | 3 | 3 | 1 | 32 |
| **Total** | **116** | **82** | **21** | **33** | **6** | **39** | **13** | **310** |

---

## Results Summary

| Check | Total Tests | PASS | FAIL/WARN | Finding Rate |
|---|---|---|---|---|
| RC-01 (Emitted completeness) | 116 | 109 | 7 | 6% |
| RC-02 (Consumed completeness) | 82 | 79 | 3 | 4% |
| RC-03 (Payload alignment) | 21 | 19 | 2 | 10% |
| RC-04 (Event name alignment) | 33 | 12 | 21 | 64% |
| RC-05 (Event version alignment) | 6 | 6 | 0 | 0% |
| RC-06 (Deprecated cleanup) | 39 | 39 | 0 | 0% |
| RC-07 (Source OS version) | 13 | 13 | 0 | 0% |
| **Total** | **310** | **277** | **33** | **11%** |

**RC-04 has the highest finding rate (64%)** because OS documents systematically use descriptive signal names (ENFORCE_TRIGGER_*, EXIT_TRIGGER_*, SLA_STATE_*) while ESR uses canonical event names. This is a design pattern, not a defect — but it creates an engineering mapping gap.

**All blocking findings resolved** in ESR v2.23. Remaining findings are non-blocking (OS contract language vs ESR canonical naming).

---

*310 test executions across 13 OSes × 7 checks. 277 PASS. 33 findings (5 blocking → fixed, 28 non-blocking).*
*Full ESR-OS conformance: PASS as of ESR v2.23.*

---

## RC-08: Consumer Event Name Canonicalization (Added April 8, 2026)

**Rule:** For every event name in every OS §8.1 Reads-From and §8.2 Writes-To: the name must exist as a registered event in ESR. OS-level signal names (behavioral contracts) must not appear as event names in §8.1 or §8.2. They may only appear in OS body text (state machines, transition tables, consequence descriptions) or in derivation notes attached to the ESR canonical event entry. Nowhere else.

**Where OS-level signals map to a different ESR event:** The interface table row uses the ESR event name. A derivation note — inline in the same §8.1 or §8.2 row, not in a separate appendix — explains which payload fields encode the OS-level signal semantics.

**Severity:** This is a stricter enforcement of RC-04. RC-04 previously accepted OS signal names as CONDITIONAL PASS (S3) or WARN when a cross-reference note existed. Under RC-08, OS signal names in §8.1/§8.2 are **FAIL (S2)** regardless of whether a mapping note exists elsewhere. The mapping note must be moved inline into the §8.1/§8.2 row, and the event name must be the ESR canonical name.

**Relationship to RC-04:** RC-04 checks name alignment bidirectionally but was lenient on OS signal names. RC-08 makes the §8 interface table rule absolute: only ESR canonical names in interface tables.

### Test Cases

| ID | Test Case | Input | Expected | How Verified |
|---|---|---|---|---|
| RC08-01 | OS §8.1 Reads-From event name matches ESR exactly | OS §8.1 says ENFORCEMENT_POSTURE_UPDATED; ESR has ENFORCEMENT_POSTURE_UPDATED | PASS | Exact string match against ESR event registry |
| RC08-02 | OS §8.1 uses OS-level signal name | OS §8.1 says ENFORCE_TRIGGER_RESTRICTION; ESR has no such event | FAIL (S2) — OS signal name in interface table | Grep ESR for exact event name. Zero matches = finding. |
| RC08-03 | OS §8.1 uses generic description instead of ESR event name | OS §8.1 says "idle status signal"; ESR has CUSTODY_CARRY_FEE_ACCRUED | FAIL (S2) — unnamed event in interface table | Identify the ESR canonical event for the described signal |
| RC08-04 | OS §8.2 Writes-To uses OS-level signal name | OS §8.2 says ENFORCE_TRIGGER_RESTRICTION; ESR routes this via ENFORCEMENT_POSTURE_UPDATED | FAIL (S2) — emitter OS must list ESR canonical name in §8.2 | Same as RC08-02, applied to Writes-To |
| RC08-05 | OS §8.1/§8.2 uses ESR name with inline derivation note | OS §8.1 says ENFORCEMENT_POSTURE_UPDATED with note: "CS derives trigger semantics from posture_state, dominant_track fields" | PASS — ESR name used, derivation note is inline | Verify event name matches ESR AND note is in the same row |
| RC08-06 | OS §8.1/§8.2 uses ESR name but derivation note is in separate appendix | OS §8.1 says ENFORCEMENT_POSTURE_UPDATED, mapping note in §12 appendix | FAIL (S3) — derivation note must be inline in §8.1/§8.2 row | Check note placement |

---

## RC-09: Consumer List Completeness — Reverse (Added April 8, 2026)

**Rule:** For every OS that declares consuming an event in §8.1 Reads-From: the service name as registered in ESR must appear in the ESR consumer list for that event. Consumer must match ESR service name exactly. If the OS uses a different name for the same service, the §8.1 row must include an explicit inline mapping note — not in a separate appendix.

**Relationship to RC-02:** RC-02 checks "does the OS consume events that exist in ESR, and is this service listed as consumer?" RC-09 enforces the reverse with stricter naming: the ESR service name must be used, and any name divergence requires an inline mapping note.

### Test Cases

| ID | Test Case | Input | Expected | How Verified |
|---|---|---|---|---|
| RC09-01 | OS §8.1 consumes event, ESR lists this service as consumer | Compensation OS §8.1 consumes ENFORCEMENT_POSTURE_UPDATED; ESR consumer list includes CS | PASS | Match OS service → ESR consumer list using ESR service name |
| RC09-02 | OS §8.1 consumes event, ESR does NOT list this service | OS §8.1 consumes RECHARGE_CONFIRMED; ESR consumer list = CLS only (CS absent) | FAIL (S2) — ESR consumer list gap | Grep ESR consumer list for the service name as registered in ESR |
| RC09-03 | OS uses different service name than ESR registers | OS says "Compensation OS"; ESR says "CS" | FAIL (S3) if no inline mapping note; PASS if §8.1 row includes "Service: CS (Compensation Service)" mapping | Check for inline name mapping |
| RC09-04 | OS §8.1 consumes event that doesn't exist in ESR | OS §8.1 says ENFORCE_TRIGGER_RESTRICTION; ESR has no such event | FAIL (S2) — covered by RC-08, but RC-09 also catches because consumer list cannot be checked for nonexistent event | RC-08 catches first; RC-09 is secondary confirmation |

---

## Protocol Update Summary

| Version | Date | Changes |
|---|---|---|
| v1.0 | April 7, 2026 | RC-01 through RC-07. 310 test executions across 13 OSes. |
| **v2.0** | **April 8, 2026** | **RC-08 (Consumer Event Name Canonicalization) and RC-09 (Consumer List Completeness — Reverse) added as permanent protocol checks. RC-04 severity for OS signal names in §8 tables upgraded from CONDITIONAL PASS/WARN to FAIL (S2). All future OS version bumps trigger full RC-01 through RC-09 suite. No exemptions for any OS.** |

---

*Updated: Registry Update & Conformance Protocol v2.0 — RC-01 through RC-09. April 8, 2026.*
