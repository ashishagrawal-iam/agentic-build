# Template Filling
## SKILL.md — Version 1.0

Conforms to AGENT_STACK_FORMAT.md §5.4 (9-section skill format).

---

## Purpose

Fill Module Design Template v1.5 §0-§9 using validated OS documents and Constitution as sources. This is the core production skill.

---

## When

After OS Loading provides validated OS document set.

---

## Required Inputs

| Input | Why |
|---|---|
| Validated OS document set (from Skill 2) | Source of truth for states, transitions, events |
| Module Design Template v1.5 | Structure to fill (§0-§9) |
| Constitution v2.1 | Permissions (§3), architecture rules (§13) |
| CSP questions from human | Drive §0.A and §1.1 |
| SERVES list (from Skill 1) | OS role classification |
| DQ Pre-Check skill (foundation, Skill 5) | Gate for design questions |
| ESR v2.26 LOCKED (pre-loaded in reference/) | Event payloads for §2.4 |

---

## Framework

```
Step 1: Fill §0.A — User reality
  → Write CSP questions in CSP's language, not system language
  → Bad: "Custody state is not projected to the app layer"
  → Good: "CSP doesn't know which devices are costing them money"

Step 2: Fill §0.B — System truth
  → From Primary OS §1 objective
  → Must map directly to §0.A — if it doesn't answer CSP's question → wrong module

Step 3: Fill §0.C — Breakage test
  → Three perspectives: CSP / system / behavior
  → IF cannot answer all three → K5 fires. STOP.

Step 4: Fill §0.D — Scale test
  → Concurrent instances per CSP (realistic range)
  → IF unknown → estimate from field operations, flag for validation

Step 5: Fill §0E — Behavioral Constraints [NEW in v1.5]
  → GATE: Is this module financial or custody? Has state-changing CTAs?
    → IF YES: §0E is mandatory. Fill 3-5 constraints.
    → IF read-only module (no CSP actions): §0E is optional. Skip if no friction.
  → For each constraint, ask human:
    - Hesitation: "Where might CSP delay action? What are they afraid of?"
    - Confusion: "What might CSP misinterpret? What looks like X but is Y?"
    - Distrust: "Where might CSP not believe the system? What needs confirmation?"
    - Wrong mental model: "What does CSP believe that is incorrect about how this works?"
  → For each filled constraint:
    - Condition: in CSP's language (Hindi-English), what they feel/believe
    - UX Obligation: what the UI must do (surface X before CTA, confirm X after action, etc.)
    - Primary Skill: SK40 (Consequence Visibility) / SK41 (Contradiction Resolution) / SK42 (Outcome Confirmation)
    - Supporting Checks: from UX skills (SK15, SK5, SK30, SK2, SK16, A2, C8, B4)
  → IF human provides fewer than 3 for a financial module → ask: "Are there other points where CSP might hesitate, be confused, or distrust the system?"
  → IF human cannot identify any → flag: "No behavioral constraints identified. Verify this module has no friction points."
  → Table must have all 5 columns filled per row. Empty UX Obligation → delete the row.
  → §0E does NOT add UI elements. It shapes how existing elements are framed, toned, and sequenced.

Step 6: Fill §1.1 — User need
  → From CSP's first question, in CSP's words
  → Hindi-English mix typical

Step 7: Fill §1.2 — One-line system objective
  → Format: [Actor] can see [truth] and take [action] to achieve [outcome], 
     eliminating [failure]
  → No screens, no flows, no UI language, no feature words

Step 8: Fill §2.1 — OS ownership table
  → Primary / Secondary from SERVES list

Step 9: Fill §2.2 — Truth types from OS
  → States, counters, classifications, signals, derived consequences
  → Facts only — from OS §1-§5
  → Every entry must trace to a loaded OS

Step 10: Fill §2.3 — What OS does NOT do
  → From OS §2 boundary
  → Prevents scope creep

Step 11: Fill §2.4 — Events relevant to this module
  → Only events this module depends on or triggers indirectly
  → Do NOT list full ESR, do NOT define payloads
  → If ESR not provided → mark event list as approximate

Step 12: Fill §3.1 — State list
  → EXACT OS enum values from Primary OS §4
  → Never invent. If uncertain → flag PENDING_CONFIRMATION.

Step 13: Fill §3.2 — State → Action mapping
  → From OS §4 transitions
  → Only valid transitions. No advisory actions.
  → Include trigger chains from Tertiary OS if applicable

Step 14: Fill §3.3 — State → Consequence mapping
  → What happens if CSP takes no action per state
  → This drives behavior — critical section

Step 15: Fill §3.4 — Deadline visibility per state
  → For each state where CSP is bottleneck: is deadline on card or drilldown?
  → Rule: if CSP must act + deadline governs → deadline on card
  → Frontend never computes deadlines locally

Step 16: Fill §3.5 — No-action states
  → States where CSP has no action
  → No primary CTA — absent, not disabled
  → Card appears with informational reason line only

Step 17: Fill §4.1 — Allowed actions
  → Each maps to OS transition. Never invent.

Step 18: Fill §4.2 — Disallowed actions
  → From OS §2 boundary + Constitution §3 restrictions
  → E.g., Admin cannot withdraw (Constitution §3)

Step 19: Fill §5.1 — Downstream consequences
  → Cross-OS effects from events
  → Which OS is affected, what changes

Step 20: Fill §5.2 — What module SHOWS vs OWNS
  → Owner or read-only per data type

Step 21: Fill §6 — Failure modes
  → From §0.C breakage test
  → Types: invisible, delayed, incorrect, stuck, misrouted responsibility

Step 22: Fill §6.2 — Optimistic UI rollback
  → For each DIRECT action: what happens if server rejects after optimistic UI update
  → Revert to previous card state + error toast
  → UI is never authoritative

Step 23: Fill §7 — Non-scope
  → From OS §2 + Constitution §11
  → Write aggressively: "Not a ___ module", "Does not handle ___"

Step 24: Fill §8 — Success criteria
  → System criteria (truth visible, no action ambiguity, lifecycle progresses)
  → User criteria (CSP answers question in 2 seconds, no surprise consequences)

Step 25: Fill §9 — Design principle
  → One line

Step 26: Leave §10 empty
  → Comment: "Derived layers come after module lock"
```

---

## Rules

R1: IF state not in OS enum → do not write. Flag as PENDING_CONFIRMATION (K3).
R2: IF action not in OS transition table → do not write. Flag (K4).
R3: IF permission decision needed → cite Constitution §3 exactly.
R4: IF rendering/formatting decision → apply Constitution §13. No business logic in app. Amount formatting: GET=display strings, POST=paise.
R5: IF reason/state field needed → use exact OS trigger terms. Never translate. Never rename.
R6: IF entry type referenced but absent from OS exhaustive table → flag PENDING_CONFIRMATION.
R7: IF founder instruction contradicts OS → follow OS. Flag discrepancy. Log.
R8: IF a field doesn't pass placement check ("exists in OS?" + "belongs on THIS endpoint?") → exclude.
R9: IF design question arises → route to Skill 5 (DQ Pre-Check) before surfacing to founder.

---

## Output

Filled §0-§9 of module-design.md. §10 empty. Ready for Skill 4: Validation.

---

## Fail Conditions

| Condition | Severity | Action |
|---|---|---|
| §0.C breakage test incomplete (missing perspective) | S1 | STOP (K5) |
| State invented without OS authority | S1 | ABORT (K3) |
| Action invented without OS transition | S1 | ABORT (K4) |
| CSP question has no OS authority | S2 | FLAG as gap, do not fill |
| ESR event not found in v2.26 for §2.4 | S3 | WARN — flag specific event as not in ESR |
| Founder instruction contradicts OS, not flagged | S1 | ABORT — OS authority violated |

---

## Does Not Do

- Does not fill §10 — derived layers come after lock
- Does not produce surface contract (downstream agent)
- Does not decide parameter values — uses examples
- Does not compute deadlines or thresholds
- Does not read OSes outside SERVES list
- Does not surface design questions without running DQ Pre-Check first
- Does not validate its own output (that is Skill 4)

---

## Traceability

| Implements | Source |
|---|---|
| Phase 3: Fill Template (§0-§9) | MODULE_TEMPLATE_AGENT_INSTRUCTIONS v1.4 |
| Rule 1: Never invent states | Instructions Rule 1, K3, C2 |
| Rule 2: Never invent actions | Instructions Rule 2, K4, C3 |
| OS term fidelity | Instructions Rule 9, C12 |
| Full Constitution read | Instructions Rule 10 |
| Placement check | Instructions Rule 11 |
| Amount formatting | Instructions Rule 12, Constitution §13, C17 |
| OS over founder | Instructions Rule 13, C13 |
| PENDING_CONFIRMATION for missing enums | Instructions Rule 14, M8 |
| DQ pre-check gate | Instructions DQ section, K6, C7 |

---

*Template Filling — SKILL.md v1.0*
