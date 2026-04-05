# Skill 008: Conformance Review — Self-Auditing Across Steps

**Date:** 2026-04-05
**Task:** Run conformance review across all 7 steps — internal consistency + input/output consistency

## What Was Done

1. Reviewed all 7 steps systematically — re-read outputs against source OS documents
2. Spot-checked enums field-by-field (Compensation states, Payment wallet states, Enforcement states, deposit entry types, withdrawal states)
3. Verified cross-references (Exit OS triggers in module, OS Index downstream triggers)
4. Counted label keys and invariants against claims
5. Verified DQ resolution citations against actual module sections
6. Produced consolidated report with severity classification

## Skills Used

| Skill | How It Was Applied |
|-------|-------------------|
| **Enum verification** | Grep'd OS source files for exact enum values and compared against module/contract claims. Found 3 of 8 wallet ledger entry types are explicitly named in OS, 5 are inferred. |
| **Cross-reference tracing** | Followed Exit OS trigger IDs from source §6.3 → module §2.4 → contract JSON → invariants. Confirmed 4-place presence. |
| **Count validation** | Counted actual label keys (64) vs claimed (73 in STEPS). Found stale count after Step 7 removal. |
| **Citation verification** | Checked DQ-03 resolution's citation ("Module §2.3") against actual §2.3 content. Found imprecise — §2.3 doesn't mention cashStatus or internal processing states. |
| **Root cause identification** | CR-03/CR-04 are the same issue propagated. Root cause: Payment OS Appendix B uses descriptive names, not formal entry type enums. One fix resolves both. |
| **Severity classification** | ISSUE = content not sourced from OS (requires action). MINOR = cosmetic (fix when convenient). Binary, not subjective. |

## Key Learnings

1. **Appendix descriptions ≠ formal enums.** Payment OS Appendix B says "Recharge base payout" — that's a description, not a type name. The module/contract derived `BASE_PAYOUT` from it. Reasonable, but technically an invention. Always check: does the OS have a formal enum table, or just descriptive text?
2. **Stale counts propagate.** STEPS.md Step 6 claimed "73 keys" — correct when written, stale after Step 7 removed 2 keys and marked Section 2.12 as REMOVED. Counts in summary files go stale the moment downstream steps modify the output.
3. **Citation precision matters.** "Module §2.3 says X" must be verifiable by reading §2.3. If the answer is actually in a different section (Payment OS visibility rules), cite that instead.
4. **Self-review finds a different class of bug than step-by-step execution.** Execution catches logic errors. Review catches traceability gaps — things that are probably right but can't be proven from the cited source.
5. **One root cause can generate multiple findings.** CR-03 (module) and CR-04 (contract) are the same issue. Fix the root cause (confirm entry type names), and both resolve.

## Conformance Review Checklist (Reusable)

For each step's output:

**Internal consistency:**
- [ ] Do cross-references within the file match? (e.g., §3.1 states used in §3.2 actions)
- [ ] Are counts accurate? (N keys, N invariants, N endpoints)
- [ ] Do enums in different sections match? (JSON enum = label key enum = invariant enum)

**Input/output consistency:**
- [ ] Does every state use an exact OS enum value? (Grep OS source for the exact string)
- [ ] Does every action map to an OS transition? (Find the transition in OS §4)
- [ ] Does every parameter reference match OS §5?
- [ ] Are citations verifiable? (Read the cited section — does it actually say what's claimed?)
- [ ] Are counts current? (Not stale from a prior step)

**Propagation check:**
- [ ] If this step's output is used by a later step, does the later step carry the same values?
- [ ] If a later step modified this output, are the modifications reflected in summaries?
