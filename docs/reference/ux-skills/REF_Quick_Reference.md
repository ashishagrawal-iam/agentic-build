## Quick Reference

### By class

| Class | Count | When violated |
|---|---|---|
| A. Hard Invariants | 9 | System breaks |
| B. Surface Doctrine | 20 | Wrong architecture |
| C. Interaction Patterns | 12 | Suboptimal behavior |
| D. Process Rules | 8 | Process failure |
| Anti-Patterns | 9 | Design smell |
| **Total** | **58** | |

### By applicability

| Tag | Rules |
|---|---|
| `ALL` | A1, A2, A3, A5, A8, A9, B1, B5, B9, B11, B12, B13, B14, B15, B16, B19, C7, C8, C9, D1-D8, AP1, AP2, AP5, AP8, AP9 |
| `EXECUTION` | A6, A7, B2, B3, B4, B6, B7, B8, B10, B17, B18, B20, C1, C3, C4, C5, C6, C10, C11, C12, AP3, AP4, AP6, AP7 |
| `DRILLDOWN` | C2 |
| `MONEY` | A4 |
| `PROCESS` | D1, D2, D3, D4, D5, D6, D7, D8 |

### Traceability: Rule → Spec Decision

| Spec decision | Rule |
|---|---|
| 2×2 equal chip grid | B7 (equal importance = equal weight) |
| Zero secondary CTA | A7 (exception isolation) + C1 (DIRECT sufficiency) |
| "देखें ›" affordance | C9 (affordance matching) + C2 (▸/▾) |
| Progressive disclosure (ONE expanded) | C2 |
| Wallet: one withdrawable number | B4 (max 1-2 numbers) + A4 (money truth) |
| Pink 12sp exception links | A7 (exception isolation) |
| Timer stacking contrast | A3 (no contradictory signals) |
| Server-driven labels | A1 (renderer) + A2 (labels = reality) |
| Type icons (🏠🔧📦₹⚠) | C10 (encode action, not object) |
| Earnings: earned only, no bonus | A4 (certainty on primary surface) |
| Card morphs through states | C3 (card lifecycle) |
| Optimistic dispatch | C6 (optimistic-first) |
| RESOLVED: 3-5 seconds | C5 (temporal display) |
| CUSTOMER_DENIED → backward | C3 (non-linear lifecycle) |
| AWAITING_CUSTOMER: no CTA | C4 (passive awareness) |
| "काम की स्थिति" (not Exposure) | A2 (labels = reality) |
| Explicit timing on scheduling | C8 (timing explicitness) |
| CTA execution modes | C1 (action complexity tiers) |
| Withdrawal = FULL_SCREEN | C1 (financial + irreversible + multi-step) |
| Spacing uses token names | A9 (spatial determinism) |
| CTA breathing room | B18 (CTA isolation) |
| Max 3 sections above fold | B20 (density control) |
| Batch ≤6 inline, >6 drilldown | C12 (batch threshold) |
| Prototype walkthrough | D7 (prototype before lock) |
| Don't redesign locked spec | D5 (evolve from locked spec) |
| Locked spec > SC > skills | D6 (input hierarchy) |
| Spec validated before lock | D8 (behavioral validation) |

---

*Quick Reference | 49 rules + 9 anti-patterns = 58 total*
