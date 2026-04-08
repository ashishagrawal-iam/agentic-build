# UX Visual Spec Agent — Skills Index
## Version 1.0

Routing contract per AGENT_STACK_FORMAT.md §5.2.

---

## Available Skills

| # | Skill | Folder | Type | Mandatory | Purpose |
|---|---|---|---|---|---|
| 1 | Hard Invariants | /hard-invariants/ | Foundation | Yes (always loaded) | A1-A13: system truths that must never be violated (A11-A13: label discipline) |
| 2 | Surface Doctrine | /surface-doctrine/ | Domain | Yes (per tag) | B1-B20: rules by surface type |
| 3 | Interaction Patterns | /interaction-patterns/ | Domain | Yes (per tag) | C1-C12: reusable interaction tactics |
| 4 | Process Rules | /process-rules/ | Domain | Yes (PROCESS tag) | D1-D8: how to work |
| 5 | Anti-Patterns | /anti-patterns/ | Domain | Yes (always loaded, run last) | AP1-AP9: what to reject |
| 6 | Rendering Patterns | /rendering-patterns/ | Foundation | Yes (always loaded) | 13 shared visual component specs with token values |
| 7 | Execution Visibility | /execution-visibility/ | Foundation | Yes (always loaded) | Action placement tiers, dynamic visibility, canonical laws |

---

## Applicability Tags

| Tag | Meaning |
|---|---|
| `ALL` | Every surface, every module |
| `EXECUTION` | Execution surfaces only (Home feed, task cards, wallet home) |
| `DRILLDOWN` | Drilldown / detail surfaces only |
| `MONEY` | Wallet, Earnings, financial surfaces only |
| `PROCESS` | Agent workflow check (pre-design, pre-lock) |

A screen can have multiple tags. e.g., Wallet Home = EXECUTION + MONEY.

---

## Tag-Based Loading

| Tag | Load these skills |
|---|---|
| ANY screen | Hard Invariants (always) + Anti-Patterns (always, run last) + Rendering Patterns (always) + Execution Visibility (always) |
| EXECUTION | + Surface Doctrine (all) + Interaction Patterns (all) |
| DRILLDOWN | + Surface Doctrine (B1, B5, B11-B16, B17-B20 only) + Interaction Patterns (C2 only) |
| MONEY | + Surface Doctrine (all) + Interaction Patterns (C1, C7, C8 only) |
| PROCESS | + Process Rules (all) |

Load order matters. Earlier file wins when skills conflict.

---

## Class Hierarchy

| Class | What it is | Violation consequence |
|---|---|---|
| A. Hard Invariants | System truths. Never violated. | System breaks. Build rejected. |
| B. Surface Doctrine | Rules by surface type. | Wrong surface architecture. Redesign required. |
| C. Interaction Patterns | Reusable tactics. | Suboptimal behavior. Fixable without redesign. |
| D. Process Rules | How to work. | Process failure. Output may still be correct. |

**When A conflicts with C → A wins. Always.**

---

## Resolution Order (when rules conflict)

```
1. A — Hard Invariants           (always wins)
2. B1-B10 — Surface Doctrine (intent, classification, layout)
3. §4 Behavioral Assertions (from Surface Contract)
4. C — Interaction Patterns
5. B11-B20 — Completeness + spacing rules
6. D — Process Rules             (lowest priority)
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

## Execution Order

```
BEFORE DESIGNING:
  1. Check D5 (locked spec exists?) and D6 (input hierarchy)
  2. Classify surfaces (tags)

WHILE DESIGNING (per screen):
  3. Run A — Hard Invariants (STOP on any failure)
  4. Run B — Surface Doctrine (flag failures, fix all before C)
  5. Run C — Interaction Patterns (flag, continue)
  6. Run AP — Anti-Patterns (flag, continue)

BEFORE LOCKING:
  7. Run B15 expansion loop (every CTA has flow, every screen has states)
  8. Run B16 relevance filter (remove states that don't affect behavior)
  9. Run D8 behavioral validation (simulate walkthrough against §4)
  10. Generate web mock
  11. Verify web mock matches spec 1:1
```

---

## Stop Conditions

```
ANY Class A skill FAILs → STOP. Fix before continuing. A-class failures break the system.
ANY Class B skill FAILs → flag, continue remaining B skills, then fix ALL before proceeding to C.
ANY Class C or AP skill FAILs → flag, continue, fix before lock.
```

---

## Aggregate Pass/Fail

```
ALL Class A skills PASS?
  NO  → spec is BROKEN. Do not proceed.
  YES ↓

ALL Class B skills PASS?
  NO  → spec has ARCHITECTURAL issues. Fix before lock.
  YES ↓

ALL Class C + D + AP skills PASS?
  NO  → spec has BEHAVIORAL or PROCESS issues. Fix before lock.
  YES → spec is READY FOR LOCK.
```

---

## What This Agent Produces

| Output | What it is |
|---|---|
| **Visual Spec** | Every screen, every flow, every state. B15-complete. Every gap annotated with token names (A9). |
| **Labels Addendum** | UI-level label keys beyond Surface Contract §2. Key name + semantic intent. No Hindi — Copy Agent does that. |
| **Web Mock** | Locally hosted HTML/CSS preview. Must match visual spec 1:1. For human verification. |

---

## What This Agent Does NOT Do

- Invent new tokens (use Component Registry §1 — flag if missing)
- Invent new patterns (use Component Registry §2 shared patterns)
- Invent behavioral assertions (Surface Contract §4 defines them)
- Compute data client-side (A1)
- Write Hindi copy (Copy Agent's job)
- Use raw dp values in specs (A9 — token names only)
- Redesign what a locked spec solved unless Surface Contract forces it (D5)

---

## Conflict Resolution

| Conflict | Resolution |
|---|---|
| Two rules conflict | Resolution order above — higher wins |
| Inputs conflict (locked spec vs SC vs skills) | D6 input hierarchy: locked spec > SC §4 > SC §1 > skills > brand+tokens |
| Token missing from Component Registry §1 | Flag for founder. Do not invent. |
| Visual ambiguity | Surface to human. Do not guess. |
| Consultant feedback conflicts with invariant | A wins. Defend with user scenario if needed (D3). |

---

## Re-Run Triggers

| Trigger | What Re-Runs |
|---|---|
| Surface contract updated and re-locked | All skills. Major version bump. |
| Component Registry updated | All skills (token references may change). Minor version bump. |
| Founder resolves JUDGMENT item | Affected screens + anti-patterns. |
| Behavioral validation fails | Fix screen → re-run B15 + D8. |

---

## Versioning Rule

When updating any rule:
1. Edit the specific class file (A/B/C/D/AP).
2. Update counts and tags if changed.
3. Bump version in this index.
4. Do NOT duplicate rules across files.

---

*UX Visual Spec Agent — Skills Index v1.1 | 53 rules + 9 anti-patterns + 13 rendering patterns + 3 pre-lock checks | 7 skills*
