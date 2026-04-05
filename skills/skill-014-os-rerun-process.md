# Skill 014: OS Rerun — Full Module + Contract Rebuild After OS Update

**Date:** 2026-04-05
**Task:** Rerun complete process (diff → OS Index → module → surface contract) when Payment OS updated from v1.8 to v2.0.1

## What Was Done

1. Ingested new OS, produced classified diff (15 structural + 5 cosmetic)
2. Updated OS Index with conformance check
3. Updated module design with conformance check (initially wrong on 4 deferrals, corrected)
4. Produced surface contract v2.0 from scratch with 13-point conformance self-check

## Skills Used

| Skill | How It Was Applied |
|-------|-------------------|
| **Classified diff** | Each change categorized: state removal, event removal, boundary change, dependency change, gate change, transition change, new parameter, new rule. Category determines which downstream artifacts need updating. |
| **Conformance after each sub-step** | Not just at the end — founder required conformance report before proceeding to next step. This caught the 4 wrong deferrals before they propagated to the contract. |
| **Content-based diff classification (Rule 15)** | After initially wrong deferrals, learned: classify by what change AFFECTS (CSP experience) not what it LOOKS LIKE (HTTP codes, JSON). Applied to fix D-06, D-08, D-09, D-12. |
| **Full rewrite vs patch** | Surface contract was rewritten from scratch (not patched). When 15 structural changes exist, patching risks stale fragments. Full rewrite with conformance check is cleaner. |
| **Pending confirmation carry-forward** | PC-01 and PC-02 were not resolved by v2.0.1. Carried forward honestly. Amendment v2.0.2 exists but founder said "do not apply yet." Correct response: flag, don't force. |

## Key Learnings

1. **Conformance after each step, not just at the end.** The 4 wrong deferrals in sub-step 3 were caught before they reached sub-step 4. If conformance ran only at the end, the contract would have been built on an incomplete module.
2. **Full rewrite > patch when diff is structural.** 15 structural changes across §4.1 (states), §4.4 (balance), §4.5 (withdrawal), §4.6 (transfer), §5 (parameters), §6 (dependencies), §7 (events), §8 (invariants). Patching this many sections risks leaving stale fragments. Fresh build with conformance check is safer.
3. **Pending confirmations are legitimate output.** PC-01 and PC-02 are real OS gaps. The agent's job is to flag them, not force a resolution. The amendment exists — founder decides when to apply.
4. **Rule 15 (diff classification) prevents the most expensive error in a rerun.** Wrongly deferring a module change means the contract is built against an incomplete module. The contract looks correct against the (incomplete) module — but the module is wrong. Conformance passes but the output is wrong. Rule 15 prevents this at the classification stage.

## Rerun Process Checklist (Reusable)

| Step | Gate before proceeding |
|------|----------------------|
| 1. Ingest + diff | All changes classified by type. No "unclear" items. |
| 2. OS Index | Conformance: all structural changes reflected or explicitly noted as too granular. |
| 3. Module design | Conformance: every diff applied or justified. **Apply Rule 15** — classify by content. No format-based deferrals. |
| 4. Surface contract | 13-point conformance self-check. All pass before submission. |
| 5. Pending confirmations | Carried forward if OS doesn't resolve. Never invented. |
