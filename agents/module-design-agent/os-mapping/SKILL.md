# OS Mapping
## SKILL.md — Version 1.0

Conforms to AGENT_STACK_FORMAT.md §5.4 (9-section skill format).

---

## Purpose

Identify which OS documents are relevant to this module by mapping CSP questions to OS ownership via OS_Index.

---

## When

First skill to execute. Triggered by screen name + CSP questions input from human.

---

## Required Inputs

| Input | Why |
|---|---|
| OS_Index.md (pre-loaded in reference/) | 14 structured summaries — match CSP questions to OS ownership |
| CSP questions from human | What the CSP needs to know or do |
| Screen name from human | Identifies the module being designed |

---

## Framework

```
Step 1: Read OS_Index.md
  → Load all 14 structured summaries (~20 lines each)
  → Parse: Objective, Scope, States, Events per OS

Step 2: For each CSP question, match against OS_Index
  → Match against Objective/Scope/States in index
  → Identify which OS OWNS the answer

Step 3: Classify OS roles
  → Primary OS: most CSP questions map here — owns the core state machine
  → Secondary OS: answers one or more CSP questions directly
     (e.g., Compensation posture explains wallet freeze)
  → Tertiary OS: does not answer CSP questions directly, but triggers 
     state changes in the Primary OS (e.g., Exit OS triggers wallet 
     SETTLING/CLOSED)

Step 4: Output SERVES list
  → Table: OS name, role (Primary/Secondary/Tertiary), 
     which CSP questions it answers, read scope (full vs targeted sections)
```

---

## Rules

R1: IF a CSP question maps to no OS in OS_Index → PAUSE. Flag gap. Ask human which OS owns this (K2).
R2: IF Tertiary OS triggers state changes in Primary → verify OS_Index lists that cross-reference. Flag if missing.
R3: IF multiple OSes could be Primary (equal question count) → surface to human. Do not decide.

---

## Output

SERVES list: table of OS documents with role classification (Primary/Secondary/Tertiary), CSP question mapping, and read scope per document.

---

## Fail Conditions

| Condition | Severity | Action |
|---|---|---|
| No OS found for any CSP question | S1 | STOP — cannot proceed without OS authority |
| Multiple Primary candidates, unresolved | S2 | FLAG — surface to human |
| OS_Index missing or unreadable | S1 | STOP |

---

## Does Not Do

- Does not load full OS documents (that is Skill 2: OS Loading)
- Does not fill any template section
- Does not validate OS LOCKED status (that is Skill 2)
- Does not decide Primary when ambiguous — surfaces to human
- Does not read OS documents directly — only reads OS_Index

---

## Traceability

| Implements | Source |
|---|---|
| Phase 1: Question → OS Mapping | MODULE_TEMPLATE_AGENT_INSTRUCTIONS v1.4 |
| OS role classification (Primary/Secondary/Tertiary) | MODULE_TEMPLATE_AGENT_INSTRUCTIONS v1.4 Phase 1 |
| Tertiary cross-reference check | Instructions Rule 7 |
| No OSes outside SERVES list | K7, Prohibition 3 |

---

*OS Mapping — SKILL.md v1.0*
