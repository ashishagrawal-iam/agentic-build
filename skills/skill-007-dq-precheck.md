# Skill 007: Design Question Pre-Check — Exhaust Inputs Before Asking

**Date:** 2026-04-05
**Task:** Fix 4 false design questions in Wallet Surface Contract. Add mandatory DQ pre-check rule to agent process.

## What Happened

Surface Contract flagged 5 design questions (DQ-01 through DQ-05). Founder reviewed and found 4 of 5 were answerable from existing input documents:

| DQ | False positive? | Answer was in | How I should have found it |
|----|----------------|---------------|---------------------------|
| DQ-01 | Yes | Module Template §7 (Non-Scope) | §7 says "does not show settlement line items on Home" — this directly answers "should home show line items?" |
| DQ-02 | Yes | Module Template §7 (Non-Scope) | Same boundary — home shows totals, drill-down shows breakdowns |
| DQ-03 | Yes | Module Template §2.3 (What OS does NOT do) | §2.3 says internal processing states not exposed — `cashStatus` is internal |
| DQ-05 | Yes | Module Template §2.2 (Truth types) | P175 is a parameter (runtime config). Contract defines field shape (`isWithdrawalDay: boolean`), not the actual days |
| DQ-04 | No | Not in any document | Correct to ask — product decision required |

## Skills Used

| Skill | How It Was Applied |
|-------|-------------------|
| **Root cause analysis** | Identified the pattern: all 4 false DQs came from not checking the module template thoroughly before flagging |
| **Pre-check rule design** | Designed a 5-step ordered check: §7 → §2.3 → §2.2 → parameter value? → real question. Order matters — §7 catches the most. |
| **Contract amendment** | Updated surface-contract.md: resolved DQs with source citations, removed `cashStatus` from deposit response, removed orphaned label keys |
| **Process codification** | Added the rule to agent instructions (v1.2) so it applies to ALL future modules, not just wallet |
| **Feedback memory** | Saved as persistent memory so the rule survives across conversations |

## The 5-Step DQ Pre-Check

```
Step 1: Module Template §7 (Non-Scope) — already excluded?
Step 2: Module Template §2.3 (What OS does NOT do) — out of scope?
Step 3: Module Template §2.2 (Truth types) — field definition answers it?
Step 4: About a parameter VALUE (not shape)? — use example values.
Step 5: None apply → REAL question. Ask founder.
```

## Lessons Learned

1. **The module template is the first filter, not the OS.** Most DQs that feel like "product decisions" are actually already resolved by the module template's non-scope and boundary sections.
2. **Contract defines shapes, not values.** If a question is "what is the value of P175?" — that's runtime config. The contract says `isWithdrawalDay: boolean` and `nextWithdrawalDay: date`. Shape, not value.
3. **False DQs waste founder time and signal poor input reading.** The agent's job is to surface decisions the founder MUST make, not decisions the documents already made.
4. **Resolved DQs should cite their source.** Don't just remove the question — show where the answer was, so the resolution is auditable.
5. **When a false DQ changes the contract (like removing `cashStatus`), make the change immediately.** Don't leave stale fields in the response JSON.

## Reusable Pattern

Before surfacing any design question in any agent output:
1. Run the 5-step pre-check against all input documents
2. If resolved: document as `Resolved from [source §X]: [answer]`
3. If not resolved: flag as open DQ with context for founder
4. Apply resolutions to the contract immediately (remove/modify fields, labels, invariants)
5. Count: aim for ≤1 real DQ per screen. If you have >3, you probably didn't read your inputs.
