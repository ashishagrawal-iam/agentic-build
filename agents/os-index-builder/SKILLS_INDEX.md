# OS Index Builder — Skills Index
## Version 1.0

Routing contract per AGENT_STACK_FORMAT.md §5.2.

---

## Available Skills

| # | Skill | Folder | Type | Mandatory | Purpose |
|---|---|---|---|---|---|
| 1 | OS Index Build | /os-index-build/ | Domain | Yes | Sequentially process each OS: find sections, read §1-§5, extract 5 fields, append to index |

---

## Execution Order

```
os-index-build (single skill — no routing needed)
```

---

## Conflict Resolution

| Conflict | Resolution |
|---|---|
| OS section header variant not recognized | JUDGMENT — surface to human with detected header format |
| OS has partial §1-§5 | K2 fires — ABORT for that OS |
| Meta-document detected | K3 — SKIP, log, continue to next OS |

---

## Re-Run Triggers

| Trigger | What Re-Runs |
|---|---|
| New OS added to input list | Full re-run (one-time exercise, regenerate entire index) |
| OS updated to new locked version | Full re-run |
| ESR added or updated | Full re-run (event context may change extraction) |

---

*OS Index Builder — Skills Index v1.0*
