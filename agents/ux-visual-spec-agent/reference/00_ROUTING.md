# UX Skill Routing — Agent Entry Point

**Read this file first. It tells you what to load and what to run.**

---

## Step 1: Determine Surface Tags

Before running any skill, classify the current screen:

```
EXECUTION  — user acts on next item (feed, task cards, wallet home)
DRILLDOWN  — user understands what they have (detail, breakdown)
MONEY      — financial surface (wallet, earnings, settlement)
PROCESS    — agent workflow check (pre-design, pre-lock)
```

A screen can have multiple tags. e.g., Wallet Home = EXECUTION + MONEY.

---

## Step 2: Load Files

| Tag | Load these files (in order) |
|---|---|
| ANY screen | `SK_A_Hard_Invariants.md` (always) + `SK_AP_Anti_Patterns.md` (always, run last) |
| EXECUTION | + `SK_B_Surface_Doctrine.md` + `SK_C_Interaction.md` |
| DRILLDOWN | + `SK_B_Surface_Doctrine.md` (skills 14, 17, 21-25 only) + `SK_C_Interaction.md` (skill 28 only) |
| MONEY | + `SK_B_Surface_Doctrine.md` + `SK_C_Interaction.md` (skills 27, 30, 31 only) |
| PROCESS | + `SK_D_Process.md` |

**Reference files (load for context, not executable):**
- `REF_USER_CONTEXT.md` — CSP persona, device, language, behavior. Load always.
- `REF_RENDERING_PATTERNS.md` — 15 shared visual components. Load when designing layouts.
- `REF_EXECUTION_VISIBILITY.md` — Action placement tiers. Load for EXECUTION surfaces.

**Load order matters.** A overrides B overrides C. If two skills conflict, the earlier file wins.

---

## Step 3: Run Skills

Run every skill in the loaded files **top to bottom**. Each skill outputs PASS or FAIL.

**Stop conditions:**
- Any Class A skill FAILs → STOP. Fix before continuing. A-class failures break the system.
- Any Class B skill FAILs → flag, continue remaining B skills, then fix ALL before proceeding to C.
- Any Class C or AP skill FAILs → flag, continue, fix before lock.

---

## Step 4: Aggregate Results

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

## Skill Index

### SK_A_Hard_Invariants.md — Always loaded

| # | Skill | Tags | Source Rules |
|---|---|---|---|
| 1 | Server Data Fidelity | ALL | A1, A8 |
| 2 | Label Reality Check | ALL | A2 |
| 3 | Copy Structure Validation | ALL | A2 |
| 4 | Tone Consistency | ALL | A2 |
| 5 | Signal Coherence | ALL | A3 |
| 6 | Financial Display Integrity | MONEY | A4 |
| 7 | Token Compliance | ALL | A5 |
| 8 | Blocked Action Reason | ALL | A6 |
| 9 | Exception Path Isolation | EXECUTION | A7 |
| 10 | Spacing Token Enforcement | ALL | A9 |
| 11 | Action Visibility Gate | ALL | A10 (Rules 1-5, accessibility, affordance override) |
| 12 | Action Decision Test | ALL | A10 (Q1-Q6) |
| 13 | Overflow Boundary | EXECUTION | A10 Rule 3, B6 prohibition |

### SK_B_Surface_Doctrine.md

| # | Skill | Tags | Source Rules |
|---|---|---|---|
| 14 | Surface Classification Gate | ALL | B1, B8, B9 |
| 15 | 2-Second Scan | EXECUTION | B2, B3 |
| 16 | Number Density Check | EXECUTION | B4 |
| 17 | Header Compliance | ALL | B5 |
| 18 | Action Channel Validation | EXECUTION | B6 (patched: state-changing vs non-critical, dynamic visibility, context binding) |
| 19 | Visual Weight Encoding | EXECUTION | B7 |
| 20 | Layout Direction Check | EXECUTION | B10 |
| 21 | CTA Flow Completeness | ALL | B11 |
| 22 | Screen State Coverage | ALL | B12, B16 |
| 23 | Navigation Completeness | ALL | B13 |
| 24 | Edge Case Coverage | ALL | B14 |
| 25 | Expansion Loop | ALL | B15 |
| 26 | Layout Density & Spacing | EXECUTION | B17, B18, B19, B20 |
| 43 | Input Constraint Enforcement | EXECUTION | New — UI must enforce system constraints |
| 44 | Flow Compression | EXECUTION | New — every step must add a decision |

### SK_C_Interaction.md

| # | Skill | Tags | Source Rules |
|---|---|---|---|
| 27 | Action Mode Assignment | EXECUTION | C1, C6, visibility binding |
| 28 | Disclosure Layer Check | DRILLDOWN | C2 |
| 29 | Card Lifecycle Integrity | EXECUTION | C3, C4, C5 |
| 30 | Post-Action Refresh | ALL | C7 |
| 31 | Timing Explicitness | ALL | C8 |
| 32 | Affordance Recognition | ALL | C9, C10 |
| 33 | Inaction Response Boundary | EXECUTION | C11 |
| 34 | Batch Display Mode | EXECUTION | C12 |
| 40 | Consequence Visibility | EXECUTION | New — outcome must be visible before state-changing tap |
| 41 | Contradiction Resolution | ALL | New — true contradictions must be explained |
| 42 | Outcome Confirmation | ALL | New — success must state what changed |

### SK_D_Process.md

| # | Skill | Tags | Source Rules |
|---|---|---|---|
| 35 | Design Starting Point | PROCESS | D1, D2 |
| 36 | Element Necessity Test | PROCESS | D4 |
| 37 | Input Hierarchy Compliance | PROCESS | D5, D6 |
| 38 | Behavioral Walkthrough | PROCESS | D7, D8 |

### SK_AP_Anti_Patterns.md — Always loaded, run last

| # | Skill | Tags | Source Rules |
|---|---|---|---|
| 39 | Anti-Pattern Detector | ALL | AP1-AP9 |

---

*44 skills | 5 SK files + 3 REF files + routing | Source: UX Agent Skills v2.1 + UAT gap analysis*
