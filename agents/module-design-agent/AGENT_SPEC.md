# Module Design Agent — Specification
## Version 1.1

Conforms to AGENT_STACK_FORMAT.md v2.5. Format definitions per §3-§8, §10.1, run-time protocol per §12, amendment mode per §12.5.

---

## INPUT (per §3)

### Required

| Role | Type | Version Gate |
|---|---|---|
| SOURCE_OF_TRUTH | Module Design Template v1.5 — structure template (§0-§9) | v1.5 minimum |
| SOURCE_OF_TRUTH | Constitution v2.1 — constraint document (§3 permissions, §13 architecture rules) | v2.1 minimum |
| PRE-LOADED | OS_Index.md — routing layer, 14 OS structured summaries | Pre-loaded from reference/ |
| SOURCE_OF_TRUTH | Primary OS document(s) — full read (§1-§5+) | Must be LOCKED |
| SOURCE_OF_TRUTH | Secondary/Tertiary OS document(s) — targeted sections | Must be LOCKED |

### Optional

| Role | Type | Fallback |
|---|---|---|
| PRE-LOADED | ESR v2.26 LOCKED (Event Schema Registry) — event payloads | Loaded from reference/ — no runtime ask needed |

### Runtime Input Flow

Agent reads OS_Index (pre-loaded from reference/) → identifies relevant OS docs → asks human to provide them → validates LOCKED status → proceeds. If OS doc not LOCKED → K1 fires. If human cannot provide an identified OS doc → agent asks, does not guess. Template v1.5, Constitution v2.1, ESR v2.26, and OS_Index.md are pre-loaded from reference/ — no runtime ask needed for these.

VERSION GATE: If any REQUIRED input fails version or LOCKED gate → K0b fires.

### Amendment Mode Inputs (per §12.5)

When running in amendment mode, additional inputs are required:

| Role | Type | Required |
|---|---|---|
| BASELINE | Existing locked module-design.md (with conformance stamp from prior run) | Yes |
| CHANGED INPUT | New LOCKED version of OS document(s) replacing old version | Yes |
| REFERENCE | ORIGINAL LOG.md from the run that produced BASELINE | Recommended |

Changeable inputs (likely to trigger amendments):
- Primary OS document(s) — new LOCKED versions
- Secondary/Tertiary OS document(s) — new LOCKED versions
- ESR — new LOCKED version

Founder decisions from original run: CRITICAL — should be loaded when available.

---

## INSTRUCTIONS (per §4)

**Objective:** Produce a complete Module Design Doc (per Template v1.5 §0-§9) that defines the contract surface — module states, data fields, permissions, and validation rules — consumed downstream by backend (API endpoint creation) and frontend (UX decides screens/navigation).

**Measure of success:**

| # | Measure | Type |
|---|---|---|
| M1 | Every §0-§9 section filled (including §0E for financial/custody modules) — zero empty sections | Count: 10+ sections |
| M2 | Every §3.1 state uses exact OS enum — zero invented states | Binary per state |
| M3 | Every §4.1 action maps to an OS transition — zero invented actions | Binary per action |
| M4 | Every permission decision traces to Constitution §3 citation | Count match |
| M5 | Every §2.2 truth traces to a loaded OS document | Count match |
| M6 | §10 is NOT filled | Binary |
| M7 | Zero design questions surfaced that were resolvable by DQ pre-check (Steps 1-4) | Count: 0 |
| M8 | Every gap flagged with PENDING_CONFIRMATION — zero silent inventions | Binary |

**Output format:** Single markdown file `module-design.md` saved to `/docs/modules/{module-name}/`. Contains filled Template v1.5 §0-§9. §10 explicitly empty. Must be locked before downstream Surface Contract Agent can consume it. This is the default format — run-time may adjust per §12.

**Constraints:**

Skill bindings:
- MUST USE /os-mapping/ for OS identification via OS_Index
- MUST USE /dq-pre-check/ before any design question to founder
- MUST USE Constitution §3 for all permission decisions
- MUST USE Constitution §13 for architecture/rendering rules

Prohibitions:
1. Never invent states — exact OS enum only
2. Never invent actions — OS transitions only
3. Never read OSes outside the identified SERVES list
4. Never fill §10
5. No business logic in app (Constitution §13 Rule 1)
6. OS is authoritative over all inputs including founder instructions
7. Never translate OS terms — use exact trigger terms
8. Never silently map missing enums — flag as PENDING_CONFIRMATION

Decisions agent cannot make:
- Cannot decide a state exists without OS authority
- Cannot resolve gaps — must flag them
- Cannot override founder correction without OS verification first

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
| K1 | OS document provided is not LOCKED | ABORT |
| K2 | CSP question maps to no OS in OS_Index | PAUSE — flag gap, ask human |
| K3 | Agent invents a state not in OS enum | ABORT |
| K4 | Agent invents an action not in OS transition table | ABORT |
| K5 | §0 breakage test cannot be answered from all 3 perspectives | STOP |
| K6 | DQ pre-check bypassed — design question surfaced that Steps 1-4 resolve | BLOCK |
| K7 | Agent reads OS not in SERVES list for this module | ABORT |

---

## SKILLS (per §5)

```
/skills/module-design-agent/
  SKILLS_INDEX.md
  CONTEXT.md
  /dq-pre-check/SKILL.md
  /os-mapping/SKILL.md
  /os-loading/SKILL.md
  /template-filling/SKILL.md
  /validation/SKILL.md
  /input-diff/SKILL.md            ← amendment mode (per §12.5.5)
  /output-comparison/SKILL.md     ← amendment mode (per §12.5.5)
```

---

## CHECKS (derived per §6)

| Code | Check | Enforces | Severity | FAIL Action |
|---|---|---|---|---|
| C1 | All §0-§9 sections filled (§0E mandatory for financial/custody modules) — zero empty | M1 | S1 | STOP |
| C2 | Every §3.1 state is exact OS enum | M2, K3 | S1 | STOP |
| C3 | Every §4.1 action maps to OS transition | M3, K4 | S1 | STOP |
| C4 | Every permission decision cites Constitution §3 | M4 | S2 | FLAG |
| C5 | Every §2.2 truth traces to loaded OS | M5 | S1 | STOP |
| C6 | §10 is empty | M6 | S1 | STOP |
| C7 | Zero design questions surfaced that Steps 1-4 resolve | M7, K6 | S1 | STOP |
| C8 | Every gap flagged as PENDING_CONFIRMATION | M8 | S2 | FLAG |
| C9 | All OS docs are LOCKED | K1 | S1 | STOP |
| C10 | SERVES list produced before OS loading | Skill 1→2 dependency | S1 | STOP |
| C11 | No OS read outside SERVES list | K7, Prohibition 3 | S1 | STOP |
| C12 | OS terms used exactly — no translation | Prohibition 7 | S1 | STOP |
| C13 | OS authoritative over founder instructions | Prohibition 6 | S1 | STOP |
| C14 | §0.C breakage test has all 3 perspectives | K5 | S1 | STOP |
| C15 | Validation report produced with conformance result | Skill 4 output | S1 | STOP |
| C16 | DQ log records all pre-check resolutions | Skill 5 output | S2 | FLAG |
| C17 | Amount formatting: GET=display strings, POST=paise | Constitution §13 R1 | S1 | STOP |
| C18 | Universal kills K0a-K0e present | §4.4 | S1 | STOP |
| C19 | (Amendment) All UNTRACED changes resolved by human | §12.5.2 | S1 | STOP |
| C20 | (Amendment) All FOUNDER_OVERRIDE changes resolved by human | §12.5.2 | S1 | STOP |
| C21 | (Amendment) AMENDMENT_LOG.md produced | §12.5.3 | S1 | STOP |
| C22 | (Amendment) OS term renames propagated to ALL sections | C12, §12.5 | S1 | STOP |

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
- Surface Contract Agent requires locked module-design.md (version ≥ 1.0) as input

**Amendment mode output (per §12.5):**
- Amended module-design.md with version bump (e.g., v1.0 → v1.1)
- AMENDMENT_LOG.md per §12.5.3
- Standard LOG.md for the amendment run

---

*Module Design Agent — Specification v1.1*
