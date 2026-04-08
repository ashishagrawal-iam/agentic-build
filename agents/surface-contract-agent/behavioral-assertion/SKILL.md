# Behavioral Assertion Compiler
## SKILL.md — Version 1.1

Conforms to AGENT_STACK_FORMAT.md §5.4 (9-section skill format).

---

## Purpose

Compile expected user behavior for every state from the filled Module Template. Pure compilation — no invented logic. Includes determinism test.

---

## When

After Invariant Compiler completes. Last content-producing skill. Uses Sections 1-3 for terminology consistency.

---

## Required Inputs

| Input | Why |
|---|---|
| Filled Module Template (§0E, §1, §3.2, §3.3, §3.4, §3.5, §4.1, §5.3, §6, §6.2, §8) | Source for all behavioral assertions |
| Sections 1-3 output (from Skills 1-3) | Terminology consistency — locked contract terms supersede |

---

## Framework

```
Step 1: Read Module Template §3.2 (State → Action)
  → For EVERY state with a CSP action: write one active assertion block

Step 2: For each active state, compile assertion block:
  → System intent: from §1 objective
  → Expected behavior: from §3.2 allowed action
  → Time constraint: from §3.4 deadline visibility (specific duration, not "quickly")
  → Allowed deviations: ONLY from §3.2 or §3.5 explicitly. No inferred paths.
  → Failure signals: from §3.3 consequence + §6 failure modes.
     Each signal tagged: DELAY / CONFUSION / INACTION / GAMING / AVOIDANCE.
     Citation must reference correct state's §6 row — no borrowing.
  → Structural consequence: from §3.3 (what system does when CSP doesn't act).
     Strictly from template. No invented mechanics.
  → Acceptance test: from §8 user criteria, made specific to this state. Binary pass/fail.

Step 3: Read Module Template §3.5 (No-action states)
  → For EVERY passive state, compile passive assertion block:
  → Expected behavior: "glance, understand, move on"
  → Failure: CSP tries to act, or CSP doesn't understand state

Step 4: For terminal/departing states
  → Expected behavior: "see confirmation, card exits"
  → Time constraint: display duration (server-configured)

Step 5: Read Module Template §0E (Behavioral Constraints) [v1.5]
  → For EACH §0E row, create a behavioral assertion block:
    "On [surface], [UX obligation] must be satisfied before/after [action].
     Primary check: [primary skill]. Also verify: [supporting checks]."
  → Constraint type maps to assertion structure:
    - Hesitation → "Before [CTA], surface [consequence/info] — SK40"
    - Confusion → "Adjacent to [element], clarify [X] inline — SK41"
    - Distrust → "After [action], confirm [outcome] with specifics — SK42"
    - Wrong mental model → "Structure [section] to separate [X] from [Y], explain via [method] — SK41 + B4"
  → Each assertion must trace to specific §0E row (citation: "§0E row N")
  → IF module has financial/custody CTAs and §0E is empty → S2 FLAG

Step 6: Read Module Template §4.1 — Execution Mode per CTA
  → For each CTA, add execution mode to assertion block:
    - DIRECT: "CTA triggers immediate action. Optimistic UI applies."
    - ACTION_SHEET: "CTA opens confirmation sheet. No immediate action."
    - DRILLDOWN_REQUIRED: "CTA navigates to detail. Action on detail screen."
  → Mode is declared — not chosen by UX Agent

Step 7: Read Module Template §5.3 — CSP-visible events
  → For each event marked as CSP-visible:
    - Create event surfacing assertion:
      "When [event] fires, CSP sees [surface_how] with [urgency] priority"
    - Surface types: ledger entry / badge change / banner / notification
    - Each assertion traces to §5.3 row

Step 8: Read Module Template §6.2 — Optimistic UI rollback
  → For each DIRECT action, add rollback assertion:
    "If server rejects [action], UI reverts to [previous state] + shows error toast
     with structured reason. If underlying state changed, card updates to actual state."
  → Universal: "UI success is never authoritative over server rejection"

Step 9: Run determinism test on every active state
  → "Is there exactly ONE correct outcome?"
  → Strictly yes → ✅ Deterministic
  → One intent, multiple valid paths → ⚠️ Semi-deterministic.
     Specify primary path + allowed deviations.
     Design must prioritize primary (above fold).
  → Multiple valid outcomes → ❌ Non-deterministic.
     Flag for founder. K7 fires. Do not proceed.

Step 10: Terminology check
  → Assertion language must match locked Sections 1-3 terminology
  → IF Module Template uses pre-fix language but locked contract uses OS term
     → use contract term
  → Locked contract supersedes Module Template for terminology

Step 11: Output Section 4 of surface-contract.md
```

---

## Rules

R1: IF behavioral assertion not traceable to specific Module Template section → remove (K4).
R2: IF allowed deviation not explicitly in §3.2 or §3.5 → remove. No inferred paths.
R3: IF failure signal citation references wrong state's §6 row → correct. No borrowing.
R4: IF §6 has no entry for a state → derive from §3.3 + §3.5. Note the gap.
R5: IF any active state is ❌ non-deterministic → K7 fires. STOP.
R6: IF structural consequence not in §3.3 → remove. No invented mechanics.
R7: IF terminology differs between Module Template and locked Sections 1-3 → use locked contract term.
R8: IF §0E row exists but no corresponding §4 assertion → S1 STOP. Every §0E constraint must become an assertion.
R9: IF §0E constraint type is "Wrong mental model" → assertion must reference BOTH SK41 (contradiction) AND B4 (structural reframing). SK2 alone is not enough.
R10: IF §5.3 event marked CSP-visible but no event surfacing assertion → S1 STOP.
R11: IF DIRECT action in §4.1 but no rollback assertion from §6.2 → S1 STOP.
R12: IF module has financial/custody CTAs and §0E is empty → S2 FLAG. "Behavioral constraints not defined — CSP friction points may be missed."

---

## Output

Section 4 (Behavioral Assertions) of surface-contract.md: active, passive, and terminal assertion blocks per state, with determinism test results.

### Active State Block Format

```
State: [exact OS state enum]

System intent:
  [From Module Template §1.]

Expected behavior:
  [From Module Template §3.2.]

Time constraint:
  [From Module Template §3.4. Specific duration.]

Allowed deviations:
  [From §3.2/§3.5 explicitly. "None." if none.]

Failure signals:
  - [signal] → [DELAY / CONFUSION / INACTION / GAMING / AVOIDANCE]

Structural consequence:
  [From Module Template §3.3. No invented mechanics.]

Acceptance test:
  [From §8, specific to this state. Binary.]
```

### Passive State Block Format

```
State: [exact OS state enum]

System intent:
  Awareness. CSP should know this state exists but cannot act.

Expected behavior:
  Glance, understand "[what]", move on.

Time constraint:
  Comprehension ≤ [N] seconds.

Failure signals:
  - CSP taps where CTA would be → CONFUSION
  - CSP contacts support → reason line unclear
```

### Terminal State Block Format

```
State: [exact OS state enum]

System intent:
  Confirmation. Task is complete. Card exits feed.

Expected behavior:
  CSP sees confirmation, card exits after [N] seconds.

Time constraint:
  Display duration: [dismiss_after_seconds] (server-configured).
```

---

## Fail Conditions

| Condition | Severity | Action |
|---|---|---|
| Assertion not traceable to Module Template | S1 | ABORT (K4) |
| Non-deterministic state not flagged | S1 | STOP (K7) |
| Allowed deviation inferred, not in §3.2/§3.5 | S1 | STOP |
| Structural consequence invented | S1 | STOP |
| Failure signal borrows another state's citation | S2 | FLAG — correct citation |
| Terminology mismatch with locked Sections 1-3 | S2 | FLAG — use contract term |
| §0E constraint without §4 assertion | S1 | STOP — every constraint must convert |
| §5.3 CSP-visible event without surfacing assertion | S1 | STOP |
| DIRECT action without rollback assertion (§6.2) | S1 | STOP |
| Financial/custody module with empty §0E | S2 | FLAG — friction points may be missed |

---

## Does Not Do

- Does not define JSON endpoints (Skill 1)
- Does not define label keys (Skill 2)
- Does not write invariants (Skill 3)
- Does not invent behavioral assertions
- Does not include visual specification (UX Agent downstream)
- Does not include copy/labels (Skill 2)
- Does not include data fields (Skill 1)
- Does not include measurement infrastructure
- Does not resolve non-deterministic states — flags for founder

---

## Traceability

| Implements | Source |
|---|---|
| Section 4: Behavioral Assertions | SURFACE_CONTRACT_AGENT_INSTRUCTIONS v1.4 |
| Source mapping table | Instructions §4 Source Mapping |
| Determinism test | Instructions §4 Determinism Test, K7, C17 |
| Assertion traceability | M6, C6, Hard Rule 9 |
| Terminology consistency | C22, Conformance check 11 |
| Citation accuracy | C21, Conformance check 12 |
| Allowed deviations constraint | C15, Instructions §4 Process |
| Structural consequence constraint | C16, Instructions §4 Process |

---

*Behavioral Assertion Compiler — SKILL.md v1.1*
