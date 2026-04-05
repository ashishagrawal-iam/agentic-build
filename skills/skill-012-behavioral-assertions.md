# Skill 012: Compiling §4 Behavioral Assertions from Module Template

**Date:** 2026-04-05
**Task:** Produce Wallet Surface Contract Addendum v1.2.1 — §4 Behavioral Assertions compiled from locked Module Template

## What Was Done

1. Read updated Surface Contract Agent Instructions v1.3 (founder-provided, adds §4)
2. Read Wallet Module Template §1, §3.2, §3.3, §3.4, §3.5, §6, §8 (all sources for §4)
3. Classified 9 states into active (2), passive (4), terminal (3)
4. Wrote assertion block for each state per v1.3 format
5. Ran determinism test — all 9 states ✅ Deterministic
6. Built source traceability table (20 mappings)

## Skills Used

| Skill | How It Was Applied |
|-------|-------------------|
| **Compilation vs invention** | Every assertion traces to a specific Module Template section. Zero new logic. The key discipline: when §3.3 says "balance accumulates", the structural consequence says exactly that — not "CSP should check regularly" (that would be invented behavior). |
| **State classification** | Three categories from v1.3 format: active (CSP acts), passive (CSP observes), terminal (card exits). Classification determines which assertion block format to use. |
| **Failure signal typing** | v1.3 specifies types: DELAY / CONFUSION / INACTION / GAMING / AVOIDANCE. Each failure signal from §3.3 + §6 maps to exactly one type. Most wallet failures are CONFUSION (CSP doesn't understand state) or INVISIBLE (deduction not visible). |
| **Determinism test** | For each active state: "Is there exactly ONE correct outcome?" Wallet is clean — withdrawal has one path (enter amount → confirm), transfer has one path. No semi-deterministic or non-deterministic states. |
| **Allowed deviations discipline** | v1.3 rule: "must be explicitly supported by Module Template §3.2 or §3.5." For ACTIVE withdrawal, §3.2 lists both withdrawal and transfer as allowed — so "CSP transfers instead of withdrawing" is a valid deviation. But "CSP checks balance and leaves" is also valid because §3.3 says "no negative consequence." For ACTIVE transfer: no alternate paths in §3.2 — so "None." |

## Key Learnings

1. **§4 is compilation, not creation.** The hardest part is NOT writing the assertions — it's resisting the urge to add behavioral guidance that isn't in the Module Template. "CSP should check their balance regularly" is advice, not an assertion. It doesn't belong.
2. **Withdrawal lifecycle states are passive from CSP's perspective.** INITIATED looks like it should be active (CSP just did something) but the CSP has zero actions available — they wait for banking confirmation or timeout. Classify as passive.
3. **FAILED is terminal with a twist.** The withdrawal card exits, but CSP may retry (new ACTIVE action). The retry is NOT a FAILED-state action — it's a new ACTIVE-state action. This distinction matters for determinism.
4. **Structural consequence comes from §3.3 only.** v1.3 explicitly says "strictly from Module Template §3.3. No invented mechanics." This prevents the agent from adding system behaviors that sound reasonable but aren't in the template.
5. **Addendum format works well.** When §1-§3 are locked, §4 attaches cleanly as a separate file. No risk of accidentally modifying locked sections.

## Reusable Pattern

When compiling §4 for any module:
1. List all states from Module Template §3.1
2. Classify each: active (has §3.2 action) / passive (in §3.5) / terminal
3. For each active state: one block per action (ACTIVE may have multiple)
4. For each passive state: one block with "glance, understand, move on"
5. For each terminal state: one block with "see confirmation, card exits"
6. Run determinism test on all active states
7. Build traceability table: every assertion → Module Template section
8. Check: did I add anything not in the template? If yes, remove it.
