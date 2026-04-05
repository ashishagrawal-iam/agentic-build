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
3. List **Primary OS** (most questions map here) + **Secondary OSes**

### Phase 2: Load OS Docs
4. Load ONLY the OS docs identified in Phase 1 (from `/docs/os/{domain}/base/`)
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

## OUTPUT

Filled module template saved to: `/docs/modules/{screen-name}/module-design.md`

---

*Module Template Agent Instructions v1.0 | April 5, 2026*
