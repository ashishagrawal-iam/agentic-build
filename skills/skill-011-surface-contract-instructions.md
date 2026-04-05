# Skill 011: Codifying Agent Instructions from Execution Learnings

**Date:** 2026-04-05
**Task:** Save Surface Contract Agent instructions as a persistent file — incorporating all rules learned across v1.0→v1.2

## What Was Done

1. Identified the gap: Module Template Agent had persistent instructions (`MODULE_TEMPLATE_AGENT_INSTRUCTIONS.md`). Surface Contract Agent didn't — instructions were conversation-only.
2. Wrote `SURFACE_CONTRACT_AGENT_INSTRUCTIONS.md` incorporating: original process, all 8 hard rules, DQ pre-check, conformance self-check, amount formatting rules, lessons learned table.
3. Copied to ~/Documents for offline access.

## Skills Used

| Skill | How It Was Applied |
|-------|-------------------|
| **Instruction codification** | Converted conversation-embedded instructions + 7 fix iterations into a single durable document. Every rule cites its origin (which version, which fix). |
| **Lessons-learned integration** | The v1.0→v1.2 issues table at the bottom makes the instructions self-documenting — future readers understand not just WHAT to do but WHY each rule exists. |
| **Conformance self-check design** | Added a pre-submission checklist (9 checks) derived from every issue found in v1.0→v1.2. This is the review the agent should run on itself before submitting. |

## Lessons Learned

1. **Every agent needs persistent instructions.** If the process lives only in conversation, it dies when the conversation ends. Rules learned through iteration (v1.0→v1.2) are lost.
2. **Instructions should be written AFTER the first execution, not before.** The original founder instructions were good but couldn't anticipate edge cases (amount formatting, placement checks, OS-vs-founder authority). The persistent file should be written after iteration, when the rules are battle-tested.
3. **Two copies:** project repo (for git history + team access) + Documents (for offline/quick access). Both updated together.

## Pattern: When to Codify Agent Instructions

- First execution uses conversation-embedded instructions (founder provides them inline)
- After first execution + fixes, save as persistent file incorporating all learned rules
- File goes in `docs/reference/{AGENT_NAME}_INSTRUCTIONS.md`
- Copy to Documents for offline access
- Future executions read the file, not the conversation
