# UX Agent Skills v2.1 — Index

**Date:** April 5, 2026
**Applies to:** Any agent designing any CSP App module
**Status:** Draft — pending founder lock
**Consumed by:** UX Agent only. Surface Contract Agent does NOT use these files.
**Input to UX Agent:** Surface Contract (§1-§4) + these skills → Visual Spec

---

## Files in This Folder

| File | Contents | Rules |
|---|---|---|
| `README.md` | Agent instructions. Read first. | — |
| `USER_CONTEXT.md` | Who the CSP is. Device, language, behavior. | — (context, not rules) |
| `00_INDEX.md` | This file. Resolution order. Class hierarchy. | — |
| `A_Hard_Invariants.md` | System truths. Never violated. | A1-A9 |
| `B_Surface_Doctrine.md` | Rules by surface type. | B1-B20 |
| `C_Interaction_Patterns.md` | Reusable tactics. | C1-C12 |
| `D_Process_Rules.md` | How to work. | D1-D7 |
| `AP_Anti_Patterns.md` | What to reject. | AP1-AP9 |
| `RENDERING_PATTERNS.md` | Shared visual components. Reference while designing. | — (patterns, not rules) |
| `REF_Quick_Reference.md` | Counts, applicability tags, traceability. | — |

**Read all files.** The split is for maintenance (knowing where to update). The agent consumes everything.

---

## Class Hierarchy

| Class | What it is | Violation consequence |
|---|---|---|
| **A. Hard Invariants** | System truths. Never violated. | System breaks. Build rejected. |
| **B. Surface Doctrine** | Rules by surface type. | Wrong surface architecture. Redesign required. |
| **C. Interaction Patterns** | Reusable tactics. | Suboptimal behavior. Fixable without redesign. |
| **D. Process Rules** | How to work. | Process failure. Output may still be correct. |

**When A conflicts with C → A wins. Always.**

---

## Resolution Order (when rules conflict)

```
1. A — Hard Invariants
2. B1-B10 — Surface Doctrine (intent, classification, layout)
3. §4 Behavioral Assertions (from Surface Contract)
4. C — Interaction Patterns
5. B11-B20 — Completeness + spacing rules
6. D — Process Rules
```

**Rules:**
- Higher priority overrides lower.
- Lower rule applies only within constraints of higher rule.
- If a rule improves completeness but does not affect behavior → do not apply.

**The governing principle:**

```
Behavior and intent always win over completeness.
```

If two rules conflict and no precedence is clear → flag for founder. Do not guess.

---

## Applicability Tags

| Tag | Meaning |
|---|---|
| `ALL` | Every surface, every module |
| `EXECUTION` | Execution surfaces only (Home feed, task cards) |
| `DRILLDOWN` | Drilldown / detail surfaces only |
| `MONEY` | Wallet, Earnings, financial surfaces only |
| `PROCESS` | Agent workflow, not design output |

---

## Versioning Rule

When updating any rule:
1. Edit the specific class file (A/B/C/D/AP).
2. Update `REF_Quick_Reference.md` counts and tags if changed.
3. Bump version in this index.
4. Do NOT duplicate rules across files.

---

*UX Agent Skills v2.1 | 48 rules + 9 anti-patterns | 13 patterns | 10 files*
