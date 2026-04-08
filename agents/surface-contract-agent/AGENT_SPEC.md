# Surface Contract Agent — Specification
## Version 1.1

Conforms to AGENT_STACK_FORMAT.md v2.5. Format definitions per §3-§8, §10.1, run-time protocol per §12, amendment mode per §12.5.

---

## INPUT (per §3)

### Required

| Role | Type | Version/Conformance Gate |
|---|---|---|
| SOURCE_OF_TRUTH | Filled Module Template — locked, §0-§9 complete | Must be locked |
| SOURCE_OF_TRUTH | Primary OS document(s) — identified in Module Template §2.1 | Must be LOCKED |
| SOURCE_OF_TRUTH | Secondary/Tertiary OS document(s) — identified in Module Template §2.1 | Must be LOCKED |
| PRE-LOADED | Constitution v2.1 — all sections, not just §3 | Pre-loaded from reference/ |

CSP questions are embedded in Module Template §0.A — not a separate input. Behavioral constraints are in §0E (v1.5).

VERSION GATE: If Module Template not locked or any OS doc not LOCKED → K0b fires.

### Amendment Mode Inputs (per §12.5)

| Role | Type | Required |
|---|---|---|
| BASELINE | Existing locked surface-contract.md (with conformance stamp) | Yes |
| CHANGED INPUT | New locked module-design.md and/or new LOCKED OS doc(s) | Yes |
| REFERENCE | ORIGINAL LOG.md from the run that produced BASELINE | Recommended |

Changeable inputs (likely to trigger amendments):
- module-design.md — upstream Module Design Agent re-ran (most common)
- Primary/Secondary/Tertiary OS docs — new LOCKED versions
Founder decisions from original run: CRITICAL.

---

## INSTRUCTIONS (per §4)

**Objective:** Produce a surface contract (Response JSON, Label Key Registry, Invariants, Behavioral Assertions) from a locked Module Design Doc, serving as the single document both backend and UX build against.

**Measure of success:**

| # | Measure | Type |
|---|---|---|
| M1 | Four sections produced: Response JSON, Label Key Registry, Invariants, Behavioral Assertions | Count: 4 |
| M2 | Every JSON field traces to OS with annotation (e.g., `[PS §4.4]`) | Count match |
| M3 | Every enum lists ALL values from OS §3/§4 — no subset, no invention | Binary per enum |
| M4 | Every label key traces to an OS state, event, or parameter | Count match |
| M5 | Every invariant is one-line, testable, binary, with OS citation | Binary per invariant |
| M6 | Every behavioral assertion traces to a specific Module Template section | Binary per assertion |
| M7 | Amount formatting correct: GET=display strings, POST=paise, Error=paise | Binary |
| M8 | Zero design questions surfaced that DQ pre-check Steps 1-4 resolve | Count: 0 |
| M9 | Every PENDING_CONFIRMATION item flagged — zero silent inventions | Binary |
| M10 | Conformance self-check (22 checks) passes before submission | Binary |
| M11 | Every §0E behavioral constraint converted to §4 assertion | Count match |
| M12 | Every §3.8 temporal signal has JSON field | Count match |
| M13 | Every CTA has execution_mode from §4.1 | Binary per CTA |
| M14 | Every DIRECT action has rollback assertion from §6.2 | Binary per action |
| M15 | Every §5.3 CSP-visible event has surfacing assertion | Count match |
| M16 | Every §3.2 blocked reason has label key | Count match |
| M17 | Every truth type has cardinality (§3.6) and volatility (§3.7) metadata | Count match |
| M18 | Every data dependency (§2.5) reflected in loading order metadata | Count match |
| M19 | Display format (§3.9) rules applied consistently across endpoints | Binary |

**Output format:** Single markdown file `surface-contract.md` saved to `/docs/modules/{module-name}/`. Four sections: Response JSON, Label Key Registry, Invariants, Behavioral Assertions. Nothing else. Must be locked before downstream UX Agent can consume it. This is the default format — run-time may adjust per §12.

**Constraints:**

Skill bindings:
- MUST USE /dq-pre-check/ before any design question to founder
- MUST USE Constitution §3 for permission gates
- MUST USE Constitution §13 for amount formatting rules
- MUST USE Module Template §2.1 for OS identification
- MUST USE /conformance-self-check/ before submission
- MUST USE Module Template §0E for behavioral constraint → §4 assertion conversion (v1.5)

Prohibitions:
1. Never invent states — exact OS enum only
2. Never invent actions or fields — OS trace required
3. Never rename OS terms — use exact trigger terms
4. Never silently map missing enums — flag as PENDING_CONFIRMATION
5. OS is authoritative for compilation — founder conflicts flagged as BLOCKED_CONFLICT
6. §4 Behavioral Assertions compiled from Module Template only (§0E, §1, §3.2-§3.5, §4.1, §5.3, §6, §6.2, §8) — no invented assertions
7. No new logic not derivable from Module Template
8. Never resolve ambiguity — surface it for founder decision

Decisions agent cannot make:
- Cannot resolve BLOCKED_CONFLICT — founder decides
- Cannot invent behavioral assertions not traceable to Module Template
- Cannot decide enum values not in OS

**Kill conditions:**

Universal (per §4.4):

| Code | Condition | Action |
|---|---|---|
| K0a | Input modified during run | ABORT |
| K0b | Input version stale | ABORT |
| K0c | Agent attempting to resolve JUDGMENT | ABORT + escalate |
| K0d | Output not traceable to input | ABORT |
| K0e | Scope expansion (creating artifact no input requested) | ABORT |

Agent-specific:

| Code | Condition | Action |
|---|---|---|
| K1 | Module Template not locked (§0-§9 incomplete) | ABORT |
| K2 | OS document not LOCKED | ABORT |
| K3 | Agent invents a state/enum not in OS | ABORT |
| K4 | Agent invents behavioral assertion not traceable to Module Template | ABORT |
| K5 | DQ pre-check bypassed | BLOCK |
| K6 | Conformance self-check not run before submission | BLOCK |
| K7 | Any active state is non-deterministic (❌) and not flagged | STOP |

---

## SKILLS (per §5)

```
/skills/surface-contract-agent/
  SKILLS_INDEX.md
  CONTEXT.md
  /dq-pre-check/SKILL.md
  /response-json/SKILL.md
  /label-key-registry/SKILL.md
  /invariant-compiler/SKILL.md
  /behavioral-assertion/SKILL.md
  /conformance-self-check/SKILL.md
  /input-diff/SKILL.md            ← amendment mode (per §12.5.5)
  /output-comparison/SKILL.md     ← amendment mode (per §12.5.5)
```

---

## CHECKS (derived per §6)

| Code | Check | Enforces | Severity | FAIL Action |
|---|---|---|---|---|
| C1 | Four sections produced | M1 | S1 | STOP |
| C2 | Every JSON field annotated with OS source | M2 | S1 | STOP |
| C3 | Every enum lists ALL OS values — no subset, no invention | M3 | S1 | STOP |
| C4 | Every label key traces to OS state/event/parameter | M4 | S1 | STOP |
| C5 | Every invariant is one-line, testable, binary, with OS citation | M5 | S1 | STOP |
| C6 | Every behavioral assertion traces to Module Template section | M6, K4 | S1 | STOP |
| C7 | Amount formatting: GET=display, POST=paise, Error=paise | M7 | S1 | STOP |
| C8 | Zero design questions surfaced that Steps 1-4 resolve | M8, K5 | S1 | STOP |
| C9 | Every PENDING_CONFIRMATION item flagged | M9 | S2 | FLAG |
| C10 | Conformance self-check (22 checks) passes | M10, K6 | S1 | STOP |
| C11 | Module Template is locked | K1 | S1 | STOP |
| C12 | All OS docs are LOCKED | K2 | S1 | STOP |
| C13 | OS terms used exactly — no translation | Prohibition 3 | S1 | STOP |
| C14 | OS authoritative — founder conflicts flagged as BLOCKED_CONFLICT | Prohibition 5 | S1 | STOP |
| C15 | §4 allowed deviations explicitly in §3.2/§3.5 only | Skill 4 R2 | S1 | STOP |
| C16 | §4 structural consequences strictly from §3.3 | Skill 4 R6 | S1 | STOP |
| C17 | §4 determinism test — no ❌ non-deterministic states unflagged | K7 | S1 | STOP |
| C18 | Cross-endpoint consistency — shared enums use one canonical order | Conformance check 14 | S1 | STOP |
| C19 | Label key coverage — every Section 1 enum has Section 2 key, no orphans | Skill 2 R1/R2 | S1 | STOP |
| C20 | Invariant coverage — every state, gate, permission has ≥1 invariant | Skill 3 R5/R6 | S2 | FLAG |
| C21 | §4 citation accuracy — correct state's §6 row, no borrowing | Skill 4 R3 | S2 | FLAG |
| C22 | §4 terminology matches locked Sections 1-3 | Skill 4 R7 | S2 | FLAG |
| C23 | Universal kills K0a-K0e present | §4.4 | S1 | STOP |
| C24 | Every §0E constraint has §4 assertion | M11 | S1 | STOP |
| C25 | Every §3.8 temporal signal has JSON field | M12 | S1 | STOP |
| C26 | Every CTA has execution_mode from §4.1 | M13 | S1 | STOP |
| C27 | Every DIRECT action has rollback assertion from §6.2 | M14 | S1 | STOP |
| C28 | Every §5.3 CSP-visible event has surfacing assertion | M15 | S1 | STOP |
| C29 | Every §3.2 blocked reason has label key | M16 | S1 | STOP |
| C30 | Every truth type has cardinality + volatility metadata | M17 | S2 | FLAG |
| C31 | Data dependencies (§2.5) reflected in loading order metadata | M18 | S2 | FLAG |
| C32 | Display format (§3.9) consistent across all endpoints | M19 | S2 | FLAG |
| C33 | (Amendment) All UNTRACED changes resolved by human | §12.5.2 | S1 | STOP |
| C34 | (Amendment) All FOUNDER_OVERRIDE changes resolved by human | §12.5.2 | S1 | STOP |
| C35 | (Amendment) AMENDMENT_LOG.md produced | §12.5.3 | S1 | STOP |

---

## JUDGMENT (per §7)

Triggers per §7.1 only:
1. Human answers contradict across layers
2. Two skills claim same output
3. Constraint has no skill or check
4. Objective requires capability no skill provides

---

## OUTPUT (per §8)

Agent package output per §8.1. Output gate per §8.4.

**Downstream dependency:**
- UX Agent (Visual Spec) requires locked surface-contract.md (version ≥ 1.0) as input

**Amendment mode output (per §12.5):**
- Amended surface-contract.md with version bump
- AMENDMENT_LOG.md per §12.5.3
- Standard LOG.md for the amendment run

---

*Surface Contract Agent — Specification v1.1*
