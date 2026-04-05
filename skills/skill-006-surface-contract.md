# Skill 006: Surface Contract — API + Labels + Invariants from OS Truth

**Date:** 2026-04-05
**Task:** Produce Wallet Surface Contract (Response JSON, Label Key Registry, Invariants) from module design + OS docs

## What Was Done

1. Re-read Payment OS §4 (balance model, withdrawal lifecycle, cross-ledger, deposit ledger, Appendix A/B, all INV-PAY/INV-PS rules)
2. Built 6 endpoints with annotated JSON — every field traced to OS section
3. Built 73-key label registry in Hindi + English — every key traces to OS enum/event/parameter
4. Built 57 invariants — one-line, testable, binary pass/fail
5. Flagged 5 design questions where OS is silent or ambiguous

## Skills Used

| Skill | How It Was Applied |
|-------|-------------------|
| **OS-to-JSON mapping** | Module §2.2 truth types → JSON fields. Each field annotated with `[PS §X.Y]` source. Never created a field without OS authority. |
| **Screen-based endpoint grouping** | Grouped truth types by CSP screen need: Home (balances+state), Earnings (ledger), Deposit (deposit ledger), Withdraw (action), History (lifecycle). Not by OS structure. |
| **Gate composition as validation rules** | Withdrawal has 7 validation gates — each from a different OS rule. Composed into a single validation table with failure codes. |
| **Enum exhaustiveness** | Every enum lists ALL values from OS §3/§4, not a subset. Added comment showing full enum in JSON. |
| **Nullable field discipline** | Marked every nullable field explicitly. Defined when null is allowed and when not (invariants INV-SC-23/24/45/46/47). |
| **Label key naming convention** | `[surface].[category].[specific]` — e.g., `wallet.state.active`, `txn.type.basePayout`. Systematic, grepable, no collisions. |
| **Hindi-first label authoring** | Hindi is primary (CSP's language). English is secondary. Both provided for every key. |
| **Invariant derivation** | Three sources: OS invariants (INV-PAY-*), OS transition rules, and module §6 failure modes. Each becomes a testable assertion. |
| **Ambiguity flagging** | 5 design questions where OS is silent (e.g., exact withdrawal days, deposit cashStatus visibility). Flagged — did not resolve. |

## Key Learnings

1. **Payment OS Appendix A/B are gold** — they pre-define L1 (overview) and L2 (drill-down) fields AND the economic application matrix. Most OSes don't have this. When they do, use them as the starting point for endpoint design.
2. **Write endpoints need 4 things:** request JSON, validation rules table, success response, failure response. Skip any one and the backend dev will guess.
3. **Invariants come from 3 sources:** (a) explicit OS invariants (INV-PAY-*), (b) implicit rules in OS transition logic (e.g., "settlement locks before withdrawal opens"), (c) module §6 failure modes inverted into assertions. Source (b) is the most commonly missed.
4. **Label keys are a contract** — server returns only these keys, frontend renders only these keys. Adding a new key later = contract update. This prevents both sides from inventing display text independently.
5. **Design questions are output, not failure** — flagging ambiguity is part of the job. The agent's role is to surface decisions the founder must make, not to make them silently.
6. **Constitution §3 shapes write endpoints differently than read** — all GET endpoints are Owner+Admin. POST /withdraw is Owner-only. POST /transfer is Owner+Admin. This asymmetry must be explicit in validation rules.

## Reusable Pattern

When building a Surface Contract from a filled module template:
1. Start with module §2.2 (truth types) — these become your JSON fields
2. Group by screen (not by OS) — the CSP thinks in screens, not in OS boundaries
3. For each field: annotate OS source, list full enum, mark nullable
4. For write endpoints: validation table (gate + rule + source + failure code)
5. Label keys: one per state, one per reason, one per entry type, one per CTA, one per UI element
6. Invariants: drain OS invariants first, then derive from transition rules, then from module failure modes
7. Flag ambiguities as DQ-* — never resolve silently
