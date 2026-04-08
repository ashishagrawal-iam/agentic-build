# UX Visual Spec Agent — Specification
## Version 1.0

Conforms to AGENT_STACK_FORMAT.md v2.3. Format definitions per §3-§8, §10.1, run-time protocol per §12.

---

## INPUT (per §3)

### Required

| Role | Type | Version/Conformance Gate |
|---|---|---|
| SOURCE_OF_TRUTH | Locked surface-contract.md — 4 sections (Response JSON, Label Keys, Invariants, Behavioral Assertions) | Must be locked |
| SOURCE_OF_TRUTH | Constitution v2.1 — §12 UX guardrails, §13 architecture rules, §7 task card spec, §8 drilldown spec | v2.1 minimum |
| SOURCE_OF_TRUTH | Home Visual Spec v2.3 — §1 defines all color, typography, spacing, elevation tokens | v2.3 LOCKED |
| REFERENCE | Home Visual Spec v2.3.1 Addendum — shared component patterns (CTA modes, card morphing, bottom sheet, drilldown hierarchy) | v2.3.1 |
| REFERENCE | Brand Guardrails — ensures correct token selection from Home Visual Spec | No version gate |

VERSION GATE: If surface contract not locked or Home Visual Spec v2.3 not LOCKED → K0b fires.

---

## INSTRUCTIONS (per §4)

**Objective:** Produce a Visual Spec from a locked Surface Contract that defines screen layouts, component hierarchy, token usage, and interaction patterns — plus a web mock for human verification — so that a frontend developer agent can build the app screens without design ambiguity.

**Measure of success:**

| # | Measure | Type |
|---|---|---|
| M1 | Every screen state from surface contract §4 (active/passive/terminal) has a visual spec | Count match |
| M2 | Every token references Home Visual Spec v2.3 §1 — zero custom/invented tokens | Binary |
| M3 | Every component uses shared patterns from Home Visual Spec v2.3.1 Addendum where applicable | Binary |
| M4 | Web mock matches visual spec 1:1 — no divergence | Binary |
| M5 | Token selection aligns with Brand Guardrails | Binary |
| M6 | Zero Constitution §12/§13 violations (UX guardrails, no business logic in app) | Binary |
| M7 | Every CTA, label, and state display traces to surface contract Section 1 (JSON) or Section 2 (label keys) | Count match |

**Output format:** Two artifacts:
1. `visual-spec.md` saved to `/docs/modules/{screen-name}/` — screen layouts, component hierarchy, token usage, interaction patterns per state
2. `web-mock/index.html` saved to `/docs/modules/{screen-name}/web-mock/` — locally hosted HTML/CSS preview

Plus optional: Labels Addendum — UI-level label keys beyond Surface Contract §2 (key name + semantic intent, no Hindi — Copy Agent does that).

Must be verified by human via web mock before downstream frontend agent consumes.

**Constraints:**

Skill bindings:
- MUST USE Home Visual Spec v2.3 §1 for all tokens — never define custom tokens
- MUST USE Home Visual Spec v2.3.1 Addendum for shared component patterns
- MUST USE Brand Guardrails for token selection validation
- MUST USE Constitution §12 for UX guardrails
- MUST USE Constitution §13 for architecture rules

Prohibitions:
1. Never invent tokens — reference Home Visual Spec v2.3 §1 only
2. Never invent states — only states from surface contract §4
3. Never add screens/components not traceable to surface contract
4. No business logic in app (Constitution §13 Rule 1)
5. No hardcoded business labels (Constitution §13 Rule 2)
6. No per-type screens — generic renderer (Constitution §13 Rule 3)
7. Web mock must not diverge from visual spec

Decisions agent cannot make:
- Cannot decide screen structure not derivable from surface contract
- Cannot define new interaction patterns not in Home Visual Spec Addendum
- Cannot resolve visual ambiguity — surface to human

**Kill conditions:**

Universal (per §4.4):

| Code | Condition | Action |
|---|---|---|
| K0a | Input modified during run | ABORT |
| K0b | Input version stale | ABORT |
| K0c | Agent attempting to resolve JUDGMENT | ABORT + escalate |
| K0d | Output not traceable to input | ABORT |
| K0e | Scope expansion | ABORT |

Agent-specific:

| Code | Condition | Action |
|---|---|---|
| K1 | Surface contract not locked | ABORT |
| K2 | Home Visual Spec v2.3 not LOCKED | ABORT |
| K3 | Agent invents a token not in Home Visual Spec v2.3 §1 | ABORT |
| K4 | Agent creates a screen state not in surface contract §4 | ABORT |
| K5 | Web mock diverges from visual spec | BLOCK — reconcile before emitting |
| K6 | Constitution §13 violation (per-type screen, hardcoded label, business logic) | ABORT |

---

## SKILLS (per §5)

```
/skills/ux-visual-spec-agent/
  SKILLS_INDEX.md
  CONTEXT.md
  /hard-invariants/SKILL.md
  /surface-doctrine/SKILL.md
  /interaction-patterns/SKILL.md
  /process-rules/SKILL.md
  /anti-patterns/SKILL.md
  /rendering-patterns/SKILL.md
  /execution-visibility/SKILL.md
```

---

## CHECKS (derived per §6)

| Code | Check | Enforces | Severity | FAIL Action |
|---|---|---|---|---|
| C1 | Every SC §4 state has a visual spec | M1 | S1 | STOP |
| C2 | Every token references Home Visual Spec v2.3 §1 | M2, K3 | S1 | STOP |
| C3 | Shared patterns from Addendum used where applicable | M3 | S2 | FLAG |
| C4 | Web mock matches visual spec 1:1 | M4, K5 | S1 | STOP |
| C5 | Token selection aligns with Brand Guardrails | M5 | S1 | STOP |
| C6 | Zero Constitution §12/§13 violations | M6, K6 | S1 | STOP |
| C7 | Every CTA/label/state traces to SC §1 or §2 | M7 | S1 | STOP |
| C8 | Surface contract is locked | K1 | S1 | STOP |
| C9 | Home Visual Spec v2.3 is LOCKED | K2 | S1 | STOP |
| C10 | No invented states beyond SC §4 | K4 | S1 | STOP |
| C11 | No per-type screens | K6, §13 R3 | S1 | STOP |
| C12 | No hardcoded business labels | K6, §13 R2 | S1 | STOP |
| C13 | No business logic in app | K6, §13 R1 | S1 | STOP |
| C14 | All Class A invariant checks pass | Skill 1 | S1 | STOP |
| C15 | All Class B doctrine checks pass | Skill 2 | S1 | STOP |
| C16 | All Class C + D + AP checks pass before lock | Skills 3-5 | S2 | FLAG |
| C17 | B15 expansion loop complete — no unexpanded CTAs | Skill 2 B15 | S1 | STOP |
| C18 | D8 behavioral validation passes all execution surfaces | Skill 4 D8 | S1 | STOP |
| C19 | Labels Addendum produced with UI-level keys | Output completeness | S2 | FLAG |
| C20 | Universal kills K0a-K0e present | §4.4 | S1 | STOP |
| C21 | Every label key in Visual Spec exists in SC §2 or is listed as PC | A11 | S1 | STOP |
| C22 | No §14 keys that map to system state/enum/data field | A12 | S1 | STOP |
| C23 | Every status pill cites SC §2 key, not display string | A13 | S1 | STOP |
| C24 | Mandatory enum coverage — every SC §1 enum has layout or explicit exclusion | A11 pre-lock check | S1 | STOP |
| C25 | Transaction row coverage — every SC §2.6/§2.7 entry type has annotated variant | A11 pre-lock check | S1 | STOP |
| C26 | Build-start key diff — Visual Spec keys vs SC §2 diff run before build | A11 build gate | S1 | STOP |

---

## JUDGMENT (per §7)

Triggers per §7.1 only:
1. Human answers contradict (within or across layers)
2. Two skills claim same output
3. Constraint has no skill or check
4. Objective requires capability no skill provides

Per §7.6: JUDGMENT is synchronous. No placeholders. No deferral.

---

## OUTPUT (per §8)

Agent package output per §8.1. Output gate per §8.4.

**Downstream dependency:**
- Frontend developer agent requires locked visual-spec.md + verified web mock

---

*UX Visual Spec Agent — Specification v1.0*
