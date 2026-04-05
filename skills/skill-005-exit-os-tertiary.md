# Skill 005: Adding a Tertiary OS to an Existing Module

**Date:** 2026-04-05
**Task:** Add Exit OS v1.7 as tertiary to Wallet module, update OS Index cross-references, update agent instructions

## What Was Done

1. Verified Exit OS trigger chain from source doc (EXIT_TRIGGER_TRANCHE_1/2 → Payment OS)
2. Updated Wallet module-design.md in 7 places (§2.1, §2.2, §2.4, §3.2, §5.1, §5.2, validation trace)
3. Found OS Index missing Exit OS → Payment OS downstream triggers — added explicit section
4. Updated agent instructions v1.0→v1.1 with Tertiary OS concept + rules

## Skills Used

| Skill | How It Was Applied |
|-------|-------------------|
| **Cross-OS trigger verification** | Read Exit OS §6.3 to find exact trigger IDs (EXIT_TRIGGER_TRANCHE_1, TRANCHE_2, OFFBOARD_EXTEND) before updating module |
| **Tertiary OS classification** | Defined a new category: OS that doesn't answer CSP questions but triggers Primary OS state changes. Neither primary nor secondary. |
| **3-place minimum rule** | Tertiary trigger must appear in §2.4 events + §3.2 trigger chain + §5.1 upstream consequences — otherwise the module has an invisible dependency |
| **OS Index gap detection** | Checked if Exit OS index entry listed Payment OS as downstream. It didn't — added explicit Downstream triggers section. |
| **Instruction versioning** | Bumped agent instructions v1.0→v1.1 with changelog. Rules learned in execution feed back into the agent's operating procedure. |
| **Multi-file amendment** | Single correction touched 5 files (module, index, instructions, steps, skill). Tracked all edits before committing. |

## Lessons Learned

1. **Always check OS Index when adding a new OS to a module** — the index was built from §1-§5 summaries and may not include all downstream cross-references from §6/§7
2. **Tertiary is a real category** — not every OS that appears in a module answers a CSP question. Some are pure trigger sources. Classify them differently.
3. **Amendment = new skill, not skill update** — even if it's the same module, a correction is a separate step with its own learnings (this skill exists because of that rule change)

## Reusable Pattern

When adding a new OS to an existing module:
1. Read the source OS doc to verify exact trigger IDs and transition chain
2. Update module in all required places (minimum: §2.1 ownership, §2.4 events, §3.2 triggers, §5 consequences, validation trace)
3. Check OS Index for missing cross-references — update if needed
4. Update agent instructions if the amendment reveals a new rule
5. Create a new skill file (don't update the original module's skill)
