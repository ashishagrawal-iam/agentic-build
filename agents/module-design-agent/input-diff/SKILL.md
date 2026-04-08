# Input Diff
## SKILL.md — Version 1.0

Conforms to AGENT_STACK_FORMAT.md §5.4 (9-section skill format). Amendment mode skill per §12.5.5.

---

## Purpose

Diff old vs new versions of changed OS documents (or ESR/Template). Produce a structured change summary and impact table mapping each change to affected module-design.md sections (§0-§9).

---

## When

Amendment mode only. After input validation confirms BASELINE module-design.md is locked and CHANGED INPUT(S) are newer LOCKED versions of the same OS document.

---

## Required Inputs

| Input | Why |
|---|---|
| BASELINE module-design.md (locked, with conformance stamp) | What was produced from old OS inputs |
| CHANGED OS doc(s) — old version (from BASELINE conformance stamp) | What the agent consumed in the original run |
| CHANGED OS doc(s) — new LOCKED version | What the agent will consume in this amendment run |
| ORIGINAL LOG.md (optional but recommended) | Founder decisions from original run — loaded as CONTEXT |
| OS_Index.md (pre-loaded in reference/) | Verify OS role (primary/secondary/tertiary) hasn't changed |
| Module Design Template v1.4 (pre-loaded in reference/) | Output section structure for impact mapping |

---

## Framework

```
Step 1: Extract old input versions
  → From BASELINE conformance stamp: "Input versions consumed"
  → For each CHANGED OS doc, identify the old version consumed
  → IF old version not in stamp → ask human to provide the old version file
  → Verify: new version is same OS, higher version number, LOCKED

Step 2: Verify OS role stability
  → Check OS_Index.md: is the changed OS still primary/secondary/tertiary 
    for this module?
  → IF role changed (e.g., was secondary, now primary) → FLAG: 
    "OS role changed — this may require fresh build, not amendment"
  → Human decides: proceed with amendment or switch to fresh build

Step 3: Structural diff per changed OS doc
  → For each CHANGED OS doc (old vs new):
    Category A — States:
      - Enums added to §4 state tables
      - Enums removed from §4 state tables
      - Enum values renamed
    Category B — Transitions:
      - Transitions added to §4 transition tables
      - Transitions removed
      - Trigger conditions modified
    Category C — Rules:
      - Rules added to §2/§3 boundary/scope
      - Rules modified
      - Rules removed
    Category D — Events:
      - Events added
      - Event payloads changed
      - Events removed
    Category E — Boundaries:
      - §2 boundary expanded or narrowed
      - New exclusions added
  → Produce CHANGE SUMMARY per document, organized by category

Step 4: Present change summary to human
  → "I detected these changes in [OS_name] v[old] → v[new]:"
  → List by category (A-E) with specific items
  → Ask: "Is this complete? Any changes I missed?"
  → Human confirms or adds missed changes

Step 5: Map changes to module-design.md sections
  → Apply mapping rules:
    | OS Change Category | Affected Module Sections |
    |---|---|
    | A: State added/removed | §3.1, §3.2, §3.3, §3.4, §3.5, §6 |
    | A: State renamed | §3.1, §3.2, §3.3, §3.4, §3.5, §6 (exact terms) |
    | B: Transition added/removed | §4.1, §4.2, §5.1 |
    | B: Trigger modified | §4.1, §3.2 |
    | C: Rule added/modified | §2.2, §2.3, §7 |
    | C: Boundary changed | §2.3, §7 |
    | D: Event added/changed | §2.4, §5.1 |
    | E: Boundary expanded | §2.3, §7 (may need fresh build) |
  → Always include: §0.C (breakage test) — any OS change could affect it
  → Always include: §8 (success criteria) — may need update
  → Produce IMPACT TABLE:
    | Input Change | Category | Affected Sections | Rationale |

Step 6: Present impact table to human
  → "Based on the OS changes, these module-design sections are affected:"
  → Human confirms or adds sections
  → IF human adds sections → log with AUTHORITY

Step 7: Load founder decisions from original run
  → IF ORIGINAL LOG provided:
    - Extract STRUCTURAL decisions (e.g., "founder decided X for §3.5")
    - Extract JUDGMENT resolutions
    - Pass as CONTEXT to template-filling skill
  → IF not provided:
    - WARN: "No original log — founder decisions cannot be tracked. 
      FOUNDER_OVERRIDE classification unavailable."
    - Human acknowledges
```

---

## Rules

R1: IF BASELINE has no conformance stamp → ABORT. Not a valid baseline.
R2: IF changed OS doc is not LOCKED → ABORT (K1 still applies in amendment mode).
R3: IF changed OS is not newer version of same document → ABORT.
R4: IF no differences detected → STOP. "No OS changes detected. Amendment not needed."
R5: IF OS role changed in OS_Index → FLAG. Human decides fresh vs amendment.
R6: IF state enum renamed (not added/removed) → map to ALL sections that use exact OS terms (§3.1-§3.5, §6). This is high-impact — term fidelity (C12) must be re-verified everywhere.
R7: IF §2 boundary expanded in OS → FLAG: "OS scope expanded. Sections §2.3 and §7 (non-scope) may need significant update. Consider fresh build."
R8: IF ESR changed alongside OS → note interaction: "OS state change + ESR event change may affect §2.4 and §5.1 jointly."
R9: IF human adds a missed change → add to CHANGE SUMMARY. Log.
R10: IF human adds a missed impact → add to IMPACT TABLE. Log with AUTHORITY.

---

## Output

Passed to template-filling (re-derive) and then output-comparison:

1. **CHANGE SUMMARY** — per changed document, categorized (A-E), human-confirmed
2. **IMPACT TABLE** — each change mapped to affected §0-§9 sections with rationale
3. **FOUNDER DECISIONS** — extracted from ORIGINAL LOG (if available)

---

## Fail Conditions

| Condition | Severity | Action |
|---|---|---|
| BASELINE has no conformance stamp | S1 | ABORT |
| Changed OS doc not LOCKED | S1 | ABORT (K1) |
| Changed OS is not newer version of same document | S1 | ABORT |
| No differences detected | S1 | STOP — amendment not needed |
| OS role changed in OS_Index | S2 | FLAG — human decides fresh vs amendment |
| OS boundary expanded significantly | S2 | FLAG — may need fresh build |
| ORIGINAL LOG not provided | S3 | WARN — FOUNDER_OVERRIDE tracking unavailable |

---

## Does Not Do

- Does not re-derive module-design sections (template-filling does that)
- Does not classify output changes (output-comparison does that)
- Does not modify OS documents
- Does not decide which sections to skip — all sections are re-derived
- Does not invent OS changes not present in the diff
- Does not read OS documents outside the SERVES list (K7 still applies)

---

## Traceability

| This Skill Enforces | Authority |
|---|---|
| Amendment protocol Steps 3-4 (input diff + impact analysis) | §12.5.1 |
| OS doc must be LOCKED | K1, §12.5.1 Step 2 |
| Human confirms change summary and impact | §12.5.1 |
| Founder decisions loaded as CONTEXT | §12.5.1 Step 5 |
| OS term fidelity in diff (renamed enums) | C12, Prohibition 7 |
| SERVES list respected | K7, Prohibition 3 |

---

*Input Diff — SKILL.md v1.0*
