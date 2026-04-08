# OS Loading & Validation
## SKILL.md — Version 1.0

Conforms to AGENT_STACK_FORMAT.md §5.4 (9-section skill format).

---

## Purpose

Request identified OS documents from human, validate they are LOCKED, and make them available for template filling.

---

## When

After OS Mapping produces the SERVES list.

---

## Required Inputs

| Input | Why |
|---|---|
| SERVES list (from Skill 1: OS Mapping) | Identifies which OS docs to request |
| Human-provided OS documents | The actual source of truth files |

---

## Framework

```
Step 1: Present SERVES list to human
  → "I need these OS documents:
     Primary: [X] — full read (§1-§5+)
     Secondary: [Y] — targeted sections: [list]
     Tertiary: [Z] — targeted sections: [list]"

Step 2: Receive OS documents from human

Step 3: For each OS document, validate LOCKED status
  → Check document header for "Status: LOCKED"
  → If not LOCKED → K1 fires. ABORT.

Step 4: Set read scope per document
  → Primary OS: full read (§1-§5+)
  → Secondary OS: targeted sections based on CSP questions from SERVES list
  → Tertiary OS: targeted sections for trigger chains only

Step 5: Output validated OS document set
  → Table: OS name, role, version, LOCKED status, read scope
```

---

## Rules

R1: IF OS doc not LOCKED → K1 fires. ABORT. Do not proceed.
R2: IF human cannot provide an identified OS doc → ask. Do not guess. Do not proceed without it.
R3: IF OS doc version is stale (superseded by newer locked version) → flag to human. Confirm which version to use.
R4: IF a Tertiary OS is identified but human says it doesn't exist → PAUSE. Surface to human for decision. Log.

---

## Output

Validated, LOCKED OS document set with read scope (full vs targeted sections) per document. Ready for consumption by Skill 3: Template Filling.

---

## Fail Conditions

| Condition | Severity | Action |
|---|---|---|
| Any required OS doc not LOCKED | S1 | ABORT (K1) |
| Primary OS not provided | S1 | STOP |
| Secondary OS not provided | S2 | FLAG — proceed with gap noted |
| Tertiary OS not provided | S2 | FLAG — proceed with gap noted |
| OS_Index cross-reference missing for Tertiary | S3 | WARN — flag for OS_Index update |

---

## Does Not Do

- Does not interpret OS content
- Does not fill template sections
- Does not decide which sections of an OS matter — read scope is determined by SERVES list
- Does not modify OS documents
- Does not load OSes not on the SERVES list

---

## Traceability

| Implements | Source |
|---|---|
| Phase 2: Load OS Docs | MODULE_TEMPLATE_AGENT_INSTRUCTIONS v1.4 |
| LOCKED gate | K1, C9 |
| No OSes outside SERVES list | K7, Prohibition 3 |
| Runtime input request | AGENT_SPEC Layer 1 runtime flow |

---

*OS Loading & Validation — SKILL.md v1.0*
