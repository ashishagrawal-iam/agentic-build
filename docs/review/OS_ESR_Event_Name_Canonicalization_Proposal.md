# Proposal: OS Event Name Canonicalization Against ESR

**Date:** April 8, 2026
**Author:** Satya Darmora
**For review by:** Consultant
**Status:** APPROVED — corrections incorporated, ready for Step 1

---

## Problem

OS documents and ESR are reconciled (57 discrepancies found, all resolved per commit ab0bd01). However, one class of discrepancy was resolved by **explanation** (adding Signal-to-Event Mapping notes) rather than by **amendment** (updating the OS interface tables themselves).

Result: OS §8 interface tables still declare event names that do not exist in ESR. The reconciliation closed the finding, but the OS text remains misaligned with ESR canonical names.

Specific patterns:

### Pattern A: OS-level signal names used as event names

Enforcement OS v1.9 §7 defines 9 `ENFORCE_TRIGGER_*` signals. Line 215 clarifies:

> "ENFORCE_TRIGGER_* signals are OS-level behavioral contracts. On the event bus, these are delivered via ENFORCEMENT_POSTURE_UPDATED (ESR §3.8). ENFORCE_TRIGGER_* names do not appear as standalone ESR event types."

But downstream consuming OSes (Compensation, D&A, others) still list `ENFORCE_TRIGGER_RESTRICTION`, `ENFORCE_TRIGGER_FPV`, etc. in their §8.1 Reads-From tables as if they are bus events.

Same pattern exists in Exit OS v1.10 §7 for `EXIT_TRIGGER_*` signals (line 373 clarifies they route via `EXIT_STAGE_CHANGED`).

This pattern applies equally to §8.2 Writes-To. If an emitting OS describes OS-level signals that route via a consolidated ESR event, §8.2 must list the ESR event name — not the signal name — with a derivation note.

### Pattern B: Consuming OS uses invented event names

Compensation OS §8.1 references "Asset Recovery OS: NetBox idle status per device with idle-days counter" without naming a specific event. The actual ESR event is `CUSTODY_CARRY_FEE_ACCRUED` (ESR §3.9). The OS never uses this name.

---

## Root Cause

The reconciliation protocol (RC-01 through RC-07) validates from the **emitter OS** perspective:

- Does the emitter's event exist in ESR? (RC-01)
- Does the emitter match? (RC-02)
- Do payload fields match? (RC-03)

It does not validate from the **consumer OS** perspective:

- Does the name the consumer uses in §8.1 match the ESR canonical name?
- Does the consumer (as registered in ESR by service name) appear in the ESR consumer list for that event?

The Signal-to-Event Mapping notes closed the gap between the *emitter OS* and ESR. But no protocol step ensures the *consuming OS* uses the ESR canonical name in its own interface table.

---

## Rule

**Interface tables must use ESR canonical event names only.** OS-level signal names (behavioral contracts) must not appear as event names in §8.1 Reads-From or §8.2 Writes-To. They may only appear in OS body text (state machines, transition tables, consequence descriptions) or in derivation notes attached to the ESR canonical event entry. Nowhere else.

**Where OS-level signals map to a different ESR event:** The interface table row uses the ESR event name. A derivation note — inline in the same §8.1 or §8.2 row, not in a separate appendix — explains which payload fields encode the OS-level signal semantics.

Example — Compensation OS §8.1 before:

```
| Enforcement OS | ENFORCE_TRIGGER_RESTRICTION, ENFORCE_TRIGGER_FPV, ... | Event bus |
```

After:

```
| Enforcement OS | ENFORCEMENT_POSTURE_UPDATED | Event bus |
| | Note: CS derives OS-level trigger semantics from posture_state, |
| | dominant_track, prior_posture_state, and reason_code fields. |
| | See Enforcement OS Signal-to-Event Mapping (line 215). |
```

Example — §8.2 Writes-To, if an emitting OS uses signal names:

Before:

```
| Exit OS | EXIT_TRIGGER_SETTLEMENT, EXIT_TRIGGER_UPSIDE_PAUSE, ... | Event bus |
```

After:

```
| Exit OS | EXIT_TRIGGER_SETTLEMENT (ESR §3.4), EXIT_STAGE_CHANGED (ESR §3.4) | Event bus |
| | Note: OS-level EXIT_TRIGGER_* signals route via these ESR events. |
| | EXIT_TRIGGER_SETTLEMENT is a standalone ESR event. Others route via |
| | EXIT_STAGE_CHANGED — derive semantics from exit_stage + exit_type fields. |
```

---

## Reconciliation Protocol Update: RC-01 through RC-09

RC-08 and RC-09 are **permanent additions** to the reconciliation protocol. All future OS version bumps trigger the full RC-01 through RC-09 suite. The protocol document must be updated to include these checks before Step 1 begins.

### Existing checks (RC-01 through RC-07) — unchanged

### New checks

| Check | Name | What it validates |
|---|---|---|
| **RC-08** | Consumer event name alignment | For every event name in every OS §8.1 Reads-From: the name exists as a registered event in ESR. For every event name in every OS §8.2 Writes-To: the name exists as a registered event in ESR. |
| **RC-09** | Consumer list completeness (reverse) | For every OS that declares consuming an event in §8.1: the service name as registered in ESR appears in the ESR consumer list for that event. Consumer must match ESR service name exactly. If the OS uses a different name for the same service, the §8.1 row must include an explicit inline mapping note — not in a separate appendix. |

RC-08 is the reverse of RC-01 (emitter event existence). RC-09 is the reverse of RC-06 (emitter consumer list).

---

## Estimated Scope

### OSes likely affected by Pattern A (signal names in interface tables)

| Consuming OS | Signal pattern | ESR canonical event |
|---|---|---|
| Compensation OS v2.3 | 7 ENFORCE_TRIGGER_* in §8.1 | ENFORCEMENT_POSTURE_UPDATED |
| D&A OS v1.8 | ENFORCE_TRIGGER_* references (if any in §8.1) | ENFORCEMENT_POSTURE_UPDATED |
| Compensation OS v2.3 | EXIT_TRIGGER_SETTLEMENT in §8.1 | EXIT_TRIGGER_SETTLEMENT (this one IS in ESR — confirm) |
| CL OS v1.5 | EXIT_TRIGGER_* references (if any) | EXIT_STAGE_CHANGED or direct event |
| ACS OS v1.8 | EXIT_TRIGGER_* references (if any) | EXIT_STAGE_CHANGED or direct event |

### OSes likely affected by Pattern B (unnamed or invented event names)

| Consuming OS | Generic reference | ESR canonical event |
|---|---|---|
| Compensation OS v2.3 | "Asset Recovery OS: idle status" | CUSTODY_CARRY_FEE_ACCRUED |

**Note:** Full scope will be known after Step 1 (RC-08/RC-09 dry run across all 13 OSes). RC-09 will catch any ESR consumer list gaps.

---

## What this does NOT change

- OS body text (state machines, transition tables, invariants, computation logic) — unchanged
- OS behavioral semantics — unchanged. Only interface table event names are canonicalized
- ESR event definitions — unchanged. Only consumer lists updated where incomplete
- SPR — no changes expected (parameters are not affected)
- No new events created or removed
- No changes to how systems actually work — only how OS documents name the events they consume/emit

---

## Decisions (LOCKED)

| Decision | Resolution |
|---|---|
| Rule scope | §8.1 Reads-From AND §8.2 Writes-To. Both covered. |
| RC-08/RC-09 permanence | Permanent protocol additions. Not one-time checks. All future OS version bumps trigger full RC-01 through RC-09. |
| Exemptions | None. No OS exempt. OSes whose dependent OS is not yet drafted must still comply — this is the correct forcing function to prevent the problem being introduced in new documents. |
| Version bump policy | Minor version bump per affected OS. Single amendment pass. Single ESR version bump at end of pass. |
| JUDGMENT handling | JUDGMENT items from Step 2 are surfaced to founder before any amendment. Do not resolve JUDGMENT items unilaterally. |

---

## Execution Sequence

```
Pre-requisite: Update reconciliation protocol document to RC-01 through RC-09.
               Incorporate all corrections and additions from this proposal.

Step 1: Run RC-08 + RC-09 across all 13 OSes (dry run — find all mismatches)
Step 2: Classify findings as MECHANICAL or JUDGMENT
Step 3: Amend each OS §8.1/§8.2 to use ESR canonical names (MECHANICAL fixes only)
Step 4: Amend ESR consumer lists where missing (MECHANICAL fixes only)
Step 5: Re-run full RC-01 through RC-09 — confirm zero discrepancies
Step 6: Minor version bump per affected OS + single ESR version bump
```

Do not begin Step 1 until reconciliation protocol is updated and this proposal's corrections are incorporated.

---

*Proposal: OS Event Name Canonicalization Against ESR — v1.1 APPROVED*
