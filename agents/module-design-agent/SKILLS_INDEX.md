# Module Design Agent — Skills Index
## Version 1.1

Routing contract per AGENT_STACK_FORMAT.md §5.2.

---

## Available Skills

| # | Skill | Folder | Type | Mandatory | Purpose |
|---|---|---|---|---|---|
| 1 | OS Mapping | /os-mapping/ | Domain | Yes | Map CSP questions to OS ownership via OS_Index, produce SERVES list |
| 2 | OS Loading & Validation | /os-loading/ | Domain | Yes | Request OS docs from human, validate LOCKED status |
| 3 | Template Filling | /template-filling/ | Domain | Yes | Fill Module Design Template v1.3 §0-§9 from OS + Constitution |
| 4 | Validation | /validation/ | Domain | Yes | Trace every claim to OS authority, produce conformance report |
| 5 | DQ Pre-Check | /dq-pre-check/ | Foundation | Yes | 5-step gate before any design question reaches founder |
| 6 | Input Diff | /input-diff/ | Domain | Conditional (amendment only) | Diff old vs new OS inputs, produce change summary + impact table |
| 7 | Output Comparison | /output-comparison/ | Domain | Conditional (amendment only) | Classify changes as TRACED/FOUNDER_OVERRIDE/UNTRACED — regression gate |

---

## Execution Order

```
Fresh mode:
  Load: dq-pre-check (foundation — loaded first, referenced by template-filling)
  Then sequential: os-mapping → os-loading → template-filling → validation
                                                 ↕
                                            dq-pre-check (invoked as needed)

Amendment mode:
  Load: dq-pre-check (foundation)
  Then: input-diff → os-mapping → os-loading → template-filling → output-comparison → validation
                                                   ↕
                                              dq-pre-check (invoked as needed)
```

- Skill 5 (DQ Pre-Check) loaded first as foundation, invoked by Skill 3 during execution
- If Skill 4 (Validation) returns FAIL → loop back to Skill 3 for correction on failing sections only
- Skills 6-7 (Input Diff, Output Comparison) only execute in amendment mode
- In amendment mode: input-diff runs FIRST (before os-mapping), output-comparison runs AFTER template-filling (before validation)

---

## Conflict Resolution

| Conflict | Resolution |
|---|---|
| OS contradicts founder instruction | OS wins. Flag discrepancy. Log. |
| DQ Pre-Check and Template Filling disagree on resolvability | DQ Pre-Check wins — question is not surfaced. |
| Validation fails on a section | Return to Template Filling for that section only. Log. |
| Two OS docs disagree on a state/transition | PAUSE. Surface to human. Human picks. Log. |

---

## Re-Run Triggers

| Trigger | What Re-Runs |
|---|---|
| Human provides additional CSP questions | os-mapping forward. Minor version bump. |
| Human provides corrected OS doc | os-loading forward. Log. |
| Validation fails | template-filling (failing sections) + validation. |
| Human changes module name | All skills. Major version bump. |
| JUDGMENT decision modifies a skill output | Affected skill forward + validation. |
| OS document updated to new LOCKED version | Amendment mode: input-diff → full re-derive → output-comparison → validation |
| ESR updated to new LOCKED version | Amendment mode: input-diff → full re-derive → output-comparison → validation |

---

*Module Design Agent — Skills Index v1.1*
