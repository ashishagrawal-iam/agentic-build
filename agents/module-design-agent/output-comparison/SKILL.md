# Output Comparison
## SKILL.md — Version 1.0

Conforms to AGENT_STACK_FORMAT.md §5.4 (9-section skill format). Amendment mode skill per §12.5.5.

---

## Purpose

Diff the BASELINE module-design.md against the newly re-derived module-design.md. Classify every section difference as TRACED, FOUNDER_OVERRIDE, or UNTRACED. Surface non-TRACED items to human for resolution. This is the regression gate for module design amendments.

---

## When

Amendment mode only. After template-filling has re-derived ALL sections (§0-§9) from new OS inputs. Before validation skill runs.

---

## Required Inputs

| Input | Why |
|---|---|
| BASELINE module-design.md (locked) | What existed before amendment |
| Newly re-derived module-design.md (from template-filling) | What the agent produced from new OS inputs |
| CHANGE SUMMARY (from input-diff) | What changed in OS — used to trace output changes |
| IMPACT TABLE (from input-diff) | Which sections were expected to change |
| FOUNDER DECISIONS (from input-diff, optional) | Human decisions from original run |

---

## Framework

```
Step 1: Section-by-section diff
  → For each section §0 through §9:
    - Compare BASELINE vs new output
    - Status: UNCHANGED or CHANGED
    - If CHANGED: capture specifics:
      - Lines/entries added
      - Lines/entries removed
      - Lines/entries modified
      - Exact terms changed (critical for OS enum fidelity)

Step 2: Classify each CHANGED section
  → Apply tests in order:

    Test 1 — TRACED?
      Does the section appear in IMPACT TABLE as affected?
      Can the specific modification be explained by a specific OS change 
      from CHANGE SUMMARY?
      Example: §3.1 has new state "REFUND_PENDING" → 
        TRACED to "Payment OS v3_3 added REFUND_PENDING enum"
      → IF YES to both: TRACED. Record: section, OS change, detail.

    Test 2 — FOUNDER_OVERRIDE?
      Does the change overwrite a STRUCTURAL decision from FOUNDER DECISIONS?
      Example: §3.5 previously listed "SETTLED" as no-action state per 
        founder decision. New derivation removed it.
      → IF YES: FOUNDER_OVERRIDE. Record: section, original decision, new value.
      → IF FOUNDER DECISIONS not available: skip this test.

    Test 3 — UNTRACED
      → IF neither TRACED nor FOUNDER_OVERRIDE: UNTRACED.
      → This is the regression signal.
      Example: §9 design principle changed wording, but no OS change 
        explains why.

Step 3: Build classification table
  → CHANGE CLASSIFICATION TABLE:
    | Section | Status | Classification | OS Change (if TRACED) | Detail |
    |---|---|---|---|---|
    | §0.A | UNCHANGED | — | — | — |
    | §3.1 | CHANGED | TRACED | Payment OS: REFUND_PENDING added | New state entry |
    | §3.5 | CHANGED | FOUNDER_OVERRIDE | — | Overwrites founder no-action decision |
    | §9 | CHANGED | UNTRACED | — | Wording change, no OS explanation |

  → Summary:
    - UNCHANGED: [count] sections
    - TRACED: [count] changes
    - FOUNDER_OVERRIDE: [count] — need human resolution
    - UNTRACED: [count] — need human resolution

Step 4: Present to human and resolve
  → TRACED items: "These changes are explained by OS changes. Accept all?"
    - Human confirms batch or flags individuals for review

  → FOUNDER_OVERRIDE items (each surfaced individually):
    "[Section §X] change overwrites your original decision:
     Original: [decision from LOG]
     New derivation: [what template-filling produced]
     OS change that caused this: [if traceable to OS] or 'no OS change'

     (A) Keep your original decision — revert this section
     (B) Accept new derivation — override your previous decision
     (C) Modify — provide new instruction for this section"
    - Human picks. Log with AUTHORITY.

  → UNTRACED items (each surfaced individually):
    "[Section §X] changed but no OS change explains it.
     BASELINE: [old content summary]
     New: [new content summary]
     
     This may be regression — or it may be a valid correction.
     (A) Accept with justification — you explain why
     (B) Revert to BASELINE for this section
     (C) Investigate — I'll show my derivation chain"
    - Human picks. Log with AUTHORITY.

Step 5: Apply resolutions
  → KEEP: revert section to BASELINE content
  → ACCEPT: keep new derivation. Log decision.
  → MODIFY: apply human instruction. Re-derive that section only.
    IF re-derive changes another section → re-classify that section (R7).
  → INVESTIGATE: show derivation:
    "I derived §X from [OS section] → [template-filling step N] → [output].
     The change happened because [explanation]."
    Human then picks ACCEPT or REVERT.

Step 6: Produce AMENDMENT_LOG.md
  → Per §12.5.3 format:
    - Baseline version, changed OS docs, change summary
    - Full classification table with all resolutions
    - Founder decisions: preserved count, overridden count
    - Version: module-design v[old] → v[new]
```

---

## Rules

R1: IF a section is UNCHANGED → no action. Do not surface to human.
R2: IF a section is in IMPACT TABLE but actually UNCHANGED → note: "Expected change in §X based on OS diff, but re-derivation produced identical content." This is fine — not an error.
R3: IF a TRACED change does not map to a specific OS change (just "in impact table" is not enough) → reclassify as UNTRACED.
R4: IF all changes are TRACED and human confirms → proceed to validation. No unnecessary friction.
R5: IF FOUNDER DECISIONS not available → all non-TRACED changes become UNTRACED. Log warning.
R6: IF human picks INVESTIGATE → show full derivation chain: OS section → template-filling step → output. No vague explanations.
R7: IF MODIFY resolution triggers a cascade (re-deriving §3.1 changes §3.2) → re-classify the cascaded section. Do not assume it's safe.
R8: IF UNTRACED count > 50% of changed sections → PAUSE. "More than half of changes are unexplained. Consider fresh build instead of amendment."
R9: IF §0.C (breakage test) changed and is UNTRACED → S1 severity. Breakage test is the foundation — unexplained changes are high risk.
R10: IF exact OS terms changed in any section (enum rename) → verify ALL sections use the new term. Missing a rename is a C12 violation waiting to happen.

---

## Output

1. **Resolved module-design.md** — all classifications handled, ready for validation
2. **CHANGE CLASSIFICATION TABLE** — full table with resolutions
3. **AMENDMENT_LOG.md** — per §12.5.3

---

## Fail Conditions

| Condition | Severity | Action |
|---|---|---|
| BASELINE not provided | S1 | ABORT |
| Re-derived output not provided (template-filling didn't complete) | S1 | ABORT |
| UNTRACED item not resolved by human | S1 | STOP — regression not cleared |
| FOUNDER_OVERRIDE item not resolved by human | S1 | STOP — decision conflict not cleared |
| §0.C breakage test UNTRACED | S1 | STOP — high-risk unexplained change |
| UNTRACED count > 50% of changes (after review) | S2 | FLAG — recommend fresh build |
| MODIFY resolution cascade not re-classified | S1 | STOP — re-classify |
| OS term rename not propagated to all sections | S1 | STOP — C12 violation risk |

---

## Does Not Do

- Does not re-derive sections — template-filling already did that
- Does not modify OS inputs
- Does not decide whether to keep or override founder decisions — human decides
- Does not accept UNTRACED changes silently — every one must be resolved
- Does not run validation checks — validation skill handles that next
- Does not skip classification for "small" changes
- Does not fill §10 — still prohibited in amendment mode
- Does not expand module scope beyond what OS changes justify (§12.5.4)

---

## Traceability

| This Skill Enforces | Authority |
|---|---|
| Change classification (TRACED/FOUNDER_OVERRIDE/UNTRACED) | §12.5.1 Step 6 |
| Regression protection via UNTRACED detection | §12.5.2 |
| Founder decision preservation | §12.5.1, §12.5.2 |
| Full classification — no selective patching | §12.5.2 design principle |
| AMENDMENT_LOG.md production | §12.5.3 |
| Amendment constraints — update not expand | §12.5.4 |
| OS term fidelity across all sections | C12, Prohibition 7 |
| §10 remains empty | M6, Prohibition 4 |

---

*Output Comparison — SKILL.md v1.0*
