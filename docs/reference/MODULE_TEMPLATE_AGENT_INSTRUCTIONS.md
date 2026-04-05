# Module Template Agent — Operating Instructions

**Status:** ACTIVE
**Created:** 2026-04-05
**Purpose:** Given a screen name + CSP questions, produce a filled Module Design Template v1.3

---

## INPUT

- **Screen name** (provided by founder)
- **CSP questions** — what the CSP needs to know/do (in CSP language)

## REFERENCE FILES (all in /docs/reference/)

| File | Purpose |
|------|---------|
| `OS_Index.md` | Quick lookup: which OS owns which truth |
| `Module_Design_Template_v1_3.md` | Template to fill (§0–§9) |
| `Constitution_v2_1.md` | Permission model (§3), urgency logic (§4) |

## PROCESS

### Phase 1: Question → OS Mapping
1. Read `OS_Index.md`
2. For each CSP question, find which OS **owns** the answer (match against Objective/Scope/States in index)
3. List **Primary OS** (most questions map here) + **Secondary OSes** + **Tertiary OSes** (if any)

**OS role classification:**
- **Primary:** Owns the core state machine for this module. Most CSP questions map here.
- **Secondary:** Answers one or more CSP questions directly (e.g., Compensation posture explains wallet freeze).
- **Tertiary:** Does not answer any CSP question directly, but triggers state changes in the Primary OS (e.g., Exit OS triggers wallet SETTLING/CLOSED). Must appear in §2.4 events, §3.2 trigger chain, and §5.1 upstream consequences.

### Phase 2: Load OS Docs
4. Load ONLY the OS docs identified in Phase 1 — Primary, Secondary, and Tertiary (from `/docs/os/{domain}/base/`)
5. Do NOT read OSes not in the SERVES list for this screen

### Phase 3: Fill Template (§0–§9)

| Section | Source | Rule |
|---------|--------|------|
| §0.A | CSP questions → user reality | Write in CSP's language, not system language |
| §0.B | OS §1 objective | System truth that answers §0.A |
| §0.C | Breakage test | Three perspectives: CSP / system / behavior |
| §0.D | Scale test | Concurrent instances per CSP |
| §1.1 | CSP's first question | User need in CSP's words |
| §1.2 | One-line system objective | `[Actor] can see [truth] and take [action] to achieve [outcome]` |
| §2.1 | OS ownership table | Primary / Secondary |
| §2.2 | Loaded OS §1-§5 | States, counters, classifications, signals — facts only |
| §2.3 | OS §2 boundary | What OS explicitly does NOT do |
| §2.4 | OS event universe | Events relevant to this module only |
| §3.1 | OS §4 states | **Exact enum values from OS — never invent** |
| §3.2 | OS §4 transitions | State → Action mapping |
| §3.3 | OS §4 transitions | State → Consequence (what happens if no action) |
| §3.4 | Per state | Deadline visibility (card vs drilldown) |
| §3.5 | Per state | No-action states (informational only, no CTA) |
| §4.1 | OS transitions | **Must map to OS transition — never invent** |
| §4.2 | OS §2 boundary | Disallowed actions |
| §5 | OS event universe | Cross-OS effects |
| §6 | §0.C breakage test | Failure modes (invisible/delayed/incorrect/stuck/misrouted) |
| §6.2 | DIRECT actions | Optimistic UI rollback behavior |
| §7 | OS §2 + Constitution §11 | Hard non-scope boundary |
| §8 | Per CSP question | One system + one user criterion each |
| §9 | Design principle | One line |

### Phase 4: Validation
- §10 is NOT filled (derived layers come after lock)
- Every §2.2 truth traces to a loaded OS
- Every §3.1 state uses exact OS enum — no invention
- Every §4.1 action maps to OS transition — no invention
- If a CSP question has no OS authority → **flag as gap**, do not fill

## HARD RULES

1. Never invent states — use exact OS enum values
2. Never invent actions — map to OS transitions only
3. Never read OSes outside the SERVES list
4. If CSP question has no OS authority → flag as gap
5. Constitution §3 governs permission (Owner vs Admin vs Technician)
6. §10 is never filled — derived layers come after module lock
7. If a Tertiary OS triggers state changes in the Primary OS, verify the OS Index lists that downstream trigger. Update OS Index if the cross-reference is missing.
8. Tertiary OS state triggers must appear in at minimum 3 places: §2.4 events, §3.2 state→action mapping (trigger chain), §5.1 upstream consequences
9. **Reason/state fields must use exact OS trigger terms.** Never translate FINANCIAL_HOLD to "FPV_INVESTIGATION". If two states map to the same upstream posture, use the distinguishing OS's terms.
10. **Read entire Constitution, not just cited sections.** §3 (permissions) may be the primary reference, but §13 (no business logic in app) and other sections may also apply. Scan all sections.
11. **Every field must pass a placement check.** "Does this field exist in the OS?" + "Does it belong on THIS endpoint?" Module §7 (non-scope) and screen purpose determine placement.
12. **Amount formatting:** GET responses = display-formatted strings (server owns formatting). POST requests = paise (int64). Error responses = paise. [Constitution §13 Rule 1]
15. **Diff classification rule (for OS updates).** When a diff item arrives, classify by what it AFFECTS, not what it LOOKS LIKE. Apply this test to each diff: (a) Does it change what truth is visible to CSP? → Module §2.2. (b) Does it change what happens when CSP acts or doesn't act? → Module §3.2/§3.3. (c) Does it introduce a new way things can go wrong? → Module §6. (d) Does it change field shapes, enum values, or API behavior? → Contract §1/§2/§3. A single diff may apply to BOTH module and contract. Never defer to contract alone based on format (HTTP codes, JSON fields) — check content first.
13. **OS is authoritative over all other inputs — including founder instructions.** If a founder correction contradicts the OS, verify the OS. If the OS confirms itself, follow the OS and flag the discrepancy. When a correction is issued, re-verify ALL behavioral claims in the correction against the OS, not just the specific item being corrected.
14. **When an entry type or enum is referenced in instructions but absent from the OS's exhaustive table, flag as PENDING_CONFIRMATION.** Do not invent the name. Do not silently map to an existing type. The build spec author must confirm.

## DESIGN QUESTION PRE-CHECK (Mandatory)

Before surfacing any design question to the founder, run these steps in order against your input documents. If any step resolves the question, state the answer with source reference and proceed. Do not ask.

```
Step 1: Is the answer in Module Template §7 (Non-Scope)?
        → If yes, the template already excluded it. Don't ask.

Step 2: Is the answer in Module Template §2.3 (What OS does NOT do)?
        → If yes, it's explicitly out of scope. Don't ask.

Step 3: Is the answer in Module Template §2.2 (Truth types)?
        → If yes, the field definition tells you. Don't ask.

Step 4: Is this about a specific parameter VALUE (not shape)?
        → Contract defines shapes and types, not config values.
          Use example values. Don't ask.

Step 5: None of the above apply?
        → This is a REAL design question. Ask it.
```

**Only Step 5 questions should reach the founder.**

When resolving a DQ from Steps 1-4, document it as:
```
| DQ-XX | [question] | Resolved from [source §X] | [answer] |
```

## OUTPUT

Filled module template saved to: `/docs/modules/{screen-name}/module-design.md`
Surface contract saved to: `/docs/modules/{screen-name}/surface-contract.md`

---

*Module Template Agent Instructions v1.4 | April 5, 2026*
*v1.3→v1.4: Added OS-over-founder authority (rule 13), PENDING_CONFIRMATION for missing enums (rule 14).*
*v1.2→v1.3: Added OS term fidelity (rule 9), full Constitution read (rule 10), placement check (rule 11), amount formatting (rule 12).*
*v1.1→v1.2: Added DQ pre-check rule (5-step). Only Step 5 questions reach founder.*
*v1.0→v1.1: Added Tertiary OS classification, OS Index cross-reference update rule, 3-place minimum for tertiary triggers.*
