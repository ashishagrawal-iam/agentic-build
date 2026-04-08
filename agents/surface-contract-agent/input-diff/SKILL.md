# Input Diff
## SKILL.md — Version 1.0

Conforms to AGENT_STACK_FORMAT.md §5.4 (9-section skill format). Amendment mode skill per §12.5.5.

---

## Purpose

Diff old vs new versions of changed inputs (module-design.md or OS docs). Produce structured change summary and impact table mapping each change to affected surface-contract.md sections (1-4).

---

## When

Amendment mode only. After input validation confirms BASELINE surface-contract.md is locked and CHANGED INPUT(S) are newer locked versions.

---

## Required Inputs

| Input | Why |
|---|---|
| BASELINE surface-contract.md (locked, with conformance stamp) | What was produced from old inputs |
| CHANGED INPUT(S) — old version (from BASELINE conformance stamp) | What agent consumed in original run |
| CHANGED INPUT(S) — new version | What agent will consume in this amendment run |
| ORIGINAL LOG.md (optional but recommended) | Founder decisions from original run |

---

## Framework

```
Step 1: Extract old input versions from BASELINE conformance stamp
  → Identify which inputs changed (module-design.md, OS docs, or both)
  → IF old version not identifiable → ask human to provide

Step 2: Determine change source type
  → Type A: Module-design.md updated (upstream Module Design Agent re-ran)
    - This is the most common trigger
    - Could affect all 4 sections
  → Type B: OS doc updated (new LOCKED version)
    - Affects sections that derive from OS directly (§1 JSON, §2 keys, §3 invariants)
  → Type C: Both changed
    - Full re-derive needed

Step 3: Structural diff per changed input
  → For module-design.md changes:
    - §0E constraints added/removed/modified
    - §3.1 states added/removed
    - §3.2 actions/conditions changed
    - §3.5 no-action states changed
    - §3.6-§3.9 metadata changed (cardinality, volatility, temporal, format)
    - §4.1 execution modes changed
    - §4.3 permissions changed
    - §5.3 CSP-visible events changed
    - §6/§6.2 failure modes/rollback changed
  → For OS doc changes:
    - Enums added/removed in §3/§4
    - Transitions added/removed in §4
    - Events changed in §5
    - Rules changed
  → Produce CHANGE SUMMARY

Step 4: Present change summary to human
  → Ask: "Is this complete? Any changes I missed?"
  → Human confirms or adds

Step 5: Map changes to surface-contract sections
  | Input Change | Affected SC Section(s) | Rationale |
  |---|---|---|
  | State added/removed | §1 JSON, §2 keys, §3 invariants, §4 assertions | Full state lifecycle |
  | §0E constraint changed | §4 assertions | Behavioral constraint → assertion |
  | §3.2 blocked reason changed | §2 label keys | Blocked reason keys |
  | §3.8 temporal signal changed | §1 JSON fields | Temporal signal → JSON field |
  | §4.1 execution mode changed | §1 JSON, §3 invariants, §4 assertions | Mode affects all |
  | §5.3 event changed | §4 assertions | Event surfacing assertions |
  | §6.2 rollback changed | §3 invariants, §4 assertions | Rollback behavior |
  | OS enum changed | §1 JSON, §2 keys, §3 invariants | Enum affects 3 sections |
  → Always include: §4 (behavioral assertions) — any module-design change could affect it
  → Produce IMPACT TABLE. Human confirms.

Step 6: Load founder decisions from ORIGINAL LOG
  → Extract STRUCTURAL decisions and JUDGMENT resolutions
  → Pass as CONTEXT to downstream skills
  → IF not provided → WARN
```

---

## Rules

R1: IF BASELINE has no conformance stamp → ABORT.
R2: IF changed module-design.md is not locked → ABORT (K1).
R3: IF changed OS doc is not LOCKED → ABORT (K2).
R4: IF no differences detected → STOP. Amendment not needed.
R5: IF module-design §0E changed → §4 assertions MUST be re-derived.
R6: IF state added or removed → all 4 sections affected. No partial update.

---

## Output

1. **CHANGE SUMMARY** — per changed document, human-confirmed
2. **IMPACT TABLE** — each change mapped to affected sections 1-4
3. **FOUNDER DECISIONS** — from ORIGINAL LOG (if available)

---

## Fail Conditions

| Condition | Severity | Action |
|---|---|---|
| BASELINE has no conformance stamp | S1 | ABORT |
| Changed module-design.md not locked | S1 | ABORT (K1) |
| Changed OS doc not LOCKED | S1 | ABORT (K2) |
| No differences detected | S1 | STOP — amendment not needed |
| ORIGINAL LOG not provided | S3 | WARN |

---

## Does Not Do

- Does not re-derive contract sections (skills 1-4 do that)
- Does not classify output changes (output-comparison does that)
- Does not modify inputs

---

## Traceability

| This Skill Enforces | Authority |
|---|---|
| Amendment protocol Steps 3-4 | §12.5.1 |
| Input validation for amendment mode | §12.5.1 Step 2 |
| Human confirms change summary and impact | §12.5.1 |

---

*Input Diff — SKILL.md v1.0*
