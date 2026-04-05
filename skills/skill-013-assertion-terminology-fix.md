# Skill 013: §4 Assertion Terminology — Locked Contract Supersedes Module Template

**Date:** 2026-04-05
**Task:** Fix HOLD assertion terminology ("investigation" → "financial hold") and FROZEN failure signal citation (HOLD's §6 row cited for FROZEN)

## What Was Done

1. HOLD assertion: replaced "investigation" language with "financial hold" — matching Surface Contract v1.2 walletStateReason = FINANCIAL_HOLD
2. FROZEN failure signals: replaced incorrect §6 citation ("Stuck = Wallet in HOLD") with correct sources (§3.5 FROZEN + §3.3 FROZEN consequence). Noted that §6 Stuck row doesn't mention FROZEN.
3. Updated source traceability table for both states.

## Root Cause Analysis

| Fix | What happened | Root cause |
|-----|--------------|------------|
| HOLD "investigation" | Compiled from Module Template §3.5 which says "FPV investigation active" | Module Template was written before Surface Contract v1.1 fixed terminology to exact OS terms. §4 compiled from stale template language instead of checking the locked contract. |
| FROZEN §6 citation | Copy-pasted HOLD's §6 reference for FROZEN | Module Template §6 Stuck row mentions HOLD but not FROZEN. Instead of noting the gap, I reused HOLD's citation. Lazy compilation. |

## New Rule

**When compiling §4 from Module Template, check the locked Surface Contract (§1-§3) for authoritative terminology.** The module template may use pre-fix language. The locked contract has the final terms. If they conflict, the locked contract wins for terminology (§4 must be consistent with §1-§3).

**When a Module Template section doesn't explicitly cover a state, note the gap in the citation.** Don't borrow another state's citation. Derive from the closest applicable sections (§3.3 consequence + §3.5 behavior) and note that §6 doesn't have a specific entry.

## Lessons Learned

1. §4 compiles from Module Template — but the Surface Contract is the authoritative terminology layer. Module Template §3.5 may say "investigation" while the locked contract says "FINANCIAL_HOLD". §4 must match the contract.
2. Not every state has a dedicated §6 failure mode row. When it doesn't, derive from §3.3 + §3.5 and note the gap honestly.
