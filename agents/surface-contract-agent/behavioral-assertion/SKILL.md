# Behavioral Assertion Compiler
## SKILL.md — Version 1.0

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
| Filled Module Template (§1, §3.2, §3.3, §3.4, §3.5, §6, §8) | Source for all behavioral assertions |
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

Step 5: Run determinism test on every active state
  → "Is there exactly ONE correct outcome?"
  → Strictly yes → ✅ Deterministic
  → One intent, multiple valid paths → ⚠️ Semi-deterministic.
     Specify primary path + allowed deviations.
     Design must prioritize primary (above fold).
  → Multiple valid outcomes → ❌ Non-deterministic.
     Flag for founder. K7 fires. Do not proceed.

Step 6: Terminology check
  → Assertion language must match locked Sections 1-3 terminology
  → IF Module Template uses pre-fix language but locked contract uses OS term
     → use contract term
  → Locked contract supersedes Module Template for terminology

Step 7: Output Section 4 of surface-contract.md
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

*Behavioral Assertion Compiler — SKILL.md v1.0*
