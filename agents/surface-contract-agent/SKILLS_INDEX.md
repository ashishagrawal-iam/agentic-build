# Surface Contract Agent — Skills Index
## Version 1.1

Routing contract per AGENT_STACK_FORMAT.md §5.2.

---

## Available Skills

| # | Skill | Folder | Type | Mandatory | Purpose |
|---|---|---|---|---|---|
| 1 | Response JSON Builder | /response-json/ | Domain | Yes | Define endpoints with annotated JSON, amount formatting |
| 2 | Label Key Registry Builder | /label-key-registry/ | Domain | Yes | Derive exhaustive label keys from OS enums, Hindi + English |
| 3 | Invariant Compiler | /invariant-compiler/ | Domain | Yes | Derive testable binary assertions with OS citations |
| 4 | Behavioral Assertion Compiler | /behavioral-assertion/ | Domain | Yes | Compile expected behavior per state from Module Template |
| 5 | DQ Pre-Check | /dq-pre-check/ | Foundation | Yes | 5-step gate before any design question reaches founder |
| 6 | Conformance Self-Check | /conformance-self-check/ | Domain | Yes | 22-check validation before output emission (covers v1.3-v1.5) |

---

## Execution Order

```
Load: dq-pre-check (foundation — loaded first, referenced by skills 1-4)
Then sequential: response-json → label-key-registry → invariant-compiler → behavioral-assertion → conformance-self-check
                      ↕                ↕                    ↕                      ↕
                  dq-pre-check    dq-pre-check         dq-pre-check          dq-pre-check
```

- Skill 5 (DQ Pre-Check) loaded first as foundation, invoked by Skills 1-4 as needed
- Skill 6 (Conformance Self-Check) runs last — final gate before output
- Section outputs cascade: Section 1 → Skills 2,3,4 | Sections 1-2 → Skill 3 | Sections 1-3 → Skill 4
- If Skill 6 fails → routes back to owning skill (1-4) for correction, then re-runs

---

## Conflict Resolution

| Conflict | Resolution |
|---|---|
| OS contradicts founder instruction | Flag as BLOCKED_CONFLICT. Founder resolves. Do not silently override. |
| Module Template terminology differs from locked Sections 1-3 | Locked contract term wins. |
| Two OS docs disagree on state/enum | PAUSE. Surface to founder. Log. |
| Conformance check fails | Route to owning skill. Fix. Re-run check. |
| §4 citation borrows wrong state | Route to Skill 4. Correct citation. |
| Orphan label key found | Route to Skill 2. Remove orphan. |

---

## Re-Run Triggers

| Trigger | What Re-Runs |
|---|---|
| Module Template updated and re-locked | All skills. Major version bump. |
| OS doc updated and re-locked | Affected skills forward. Minor version bump. |
| Conformance check fails | Owning skill + conformance-self-check. |
| JUDGMENT decision modifies a section | Affected skill forward + conformance-self-check. |
| Founder resolves BLOCKED_CONFLICT | Affected skill forward + conformance-self-check. |

---

*Surface Contract Agent — Skills Index v1.1*
