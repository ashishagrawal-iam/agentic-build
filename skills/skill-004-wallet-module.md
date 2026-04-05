# Skill 004: Wallet Module — First Module Template Agent Execution

**Date:** 2026-04-05
**Task:** Run Module Template Agent for Wallet screen (all 6 screens) with 5 CSP questions

## What Was Done

1. Phase 1: Mapped 5 CSP questions → OS ownership via OS_Index.md
2. Phase 2: Loaded Payment OS (full), Compensation OS §3, Enforcement OS §3, Asset Custody (index)
3. Phase 3: Filled Module Design Template v1.3 §0-§9
4. Phase 4: Validated all traces, saved, updated project files

## Skills Used

| Skill | How It Was Applied |
|-------|-------------------|
| **Question-to-OS mapping** | Each CSP question matched to OS by checking Objective + Scope + States in index. All 5 mapped to Payment OS as primary. |
| **Selective OS loading** | Only loaded 4 of 14 OSes. Payment OS fully (primary). Three secondaries for specific sections only. |
| **Permission-aware action design** | Constitution §3 applied: Owner-only withdrawal, Admin can transfer. This was a non-obvious constraint that shapes the entire action model. |
| **State enum extraction** | Pulled exact enum values: 5 wallet states, 3 withdrawal states, 5 compensation postures, 8 deposit entry types. Zero invention. |
| **Consequence-driven design** | §3.3 (what happens if no action) drives the real behavioral design — most wallet states require NO CSP action (system runs automatically). |
| **Gate composition** | Withdrawal requires 4 simultaneous gates: wallet_state=ACTIVE + today∈P175 + amount≤AVAILABLE_BALANCE + count<P176. This compound gate came from Payment OS §4. |

## Key Learnings

1. **Payment OS is unusually rich** — it has Appendix A (dashboard spec) and Appendix B (economic matrix) that pre-define what to show. Most OSes don't have this.
2. **Wallet module is mostly read-only** — only 2 actions (withdraw + transfer). The rest is visibility. This matches the OS design: "Payment OS moves money. It does not decide money."
3. **Constitution §3 is critical for action model** — without checking permissions, the module would have allowed Admin withdrawal, which is explicitly prohibited.
4. **Most states are no-action states** — HOLD, FROZEN, SETTLING, CLOSED all have zero CSP actions. This means most card states should have NO CTA (informational only).
5. **Three-balance model is the core confusion resolver** — CSPs currently don't know that WALLET_BALANCE ≠ withdrawable amount. RESERVED_FOR_SETTLEMENT is the missing concept.

## Reusable Pattern

When filling a Wallet/Financial module:
1. Financial modules are primarily read-only (show truth, few actions)
2. Permission model matters more than in operational modules — money actions need Owner/Admin split
3. Settlement schedule and withdrawal windows create time-dependent gates — these must be visible
4. Every deduction must have a line-item trace — "invisible deduction" is the #1 trust killer
5. No-action states outnumber action states — design for informational cards, not CTAs
