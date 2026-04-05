# Skill 010: OS Authority Over All Inputs — HOLD Fix + WRITE_OFF Gap

**Date:** 2026-04-05
**Task:** Fix INV-SC-02 (HOLD blocks withdrawal per OS, not founder instruction). Flag WRITE_OFF entry type gap.

## What Was Done

1. Fixed INV-SC-02: HOLD blocks withdrawal. Only ACTIVE allows. Cited three OS references.
2. Flagged WRITE_OFF deposit forfeiture as PENDING_CONFIRMATION in INV-SC-43 + §1.3 deposit enum.
3. Added rules 13-14 to agent instructions (v1.3→v1.4).
4. Saved OS-over-founder as feedback memory.

## Root Cause Analysis

| Fix | What happened | Why | Process gap |
|-----|--------------|-----|-------------|
| INV-SC-02 HOLD | Founder said "HOLD allows withdrawal" (confusing ENF RESTRICTED with PS HOLD). I accepted without re-checking OS. | Treated founder correction as authoritative over OS. | **No rule existed** that said OS > founder. Now rule 13. |
| WRITE_OFF gap | Phase 5 instructions referenced WRITE_OFF as a type to render. I didn't cross-check against PS §7.2 exhaustive entry type table. | Trusted instruction without verifying against OS enum table. | **No rule existed** for flagging missing enums. Now rule 14. |

## Skills Used

| Skill | How It Was Applied |
|-------|-------------------|
| **OS re-verification on correction** | When founder corrected state names (Step 9), I should have also re-verified behavioral claims. I only fixed names but carried forward the wrong HOLD behavior. |
| **Exhaustive enum cross-check** | PS §7.2 lists exactly 8 deposit entry types. WRITE_OFF is not among them. Instead of inventing, flag as PENDING_CONFIRMATION for build spec. |
| **Three-source verification** | For HOLD blocking withdrawal: PS §4.1 (state table), PS §4 (withdrawal window), PS §4.2 (transition rules). All three agree. One source might be ambiguous; three is definitive. |

## New Rules Added

| Rule | What it says |
|------|-------------|
| 13 | OS is authoritative over all inputs — including founder instructions. When a correction contradicts OS, follow OS and flag discrepancy. Re-verify ALL behavioral claims in corrections. |
| 14 | When entry type or enum is referenced but absent from OS exhaustive table, flag PENDING_CONFIRMATION. Never invent. Never silently map to existing type. |

## Lessons Learned

1. **Corrections are high-risk moments.** When a correction arrives, the instinct is to apply it fast. But corrections can carry new claims that are also wrong. Re-verify everything in the correction against OS, not just the flagged item.
2. **"The OS is the authority in all cases" must be a hard rule, not a principle.** Before this step, it was implicit. Now it's rule 13.
3. **Three-source verification beats single-source.** PS §4.1 says HOLD = "Withdrawals blocked." PS §4 withdrawal window says only ACTIVE allows. PS §4.2 says HOLD→ACTIVE transition exists (meaning HOLD is a distinct restricted state). All converge.
4. **PENDING_CONFIRMATION is the correct response to an OS gap.** The gap is real — PS doesn't name a write-off entry type. The answer is "flag it" not "guess LOSS_RECOVERY."
