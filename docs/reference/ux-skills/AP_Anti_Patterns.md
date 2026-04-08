## Anti-Patterns

**If you catch yourself doing any of these, stop and redesign.**

### AP1. Designing from states instead of questions `ALL`

Symptom: one section per system state.
Fix: start from user questions.

### AP2. Applying one module's doctrine to another `ALL`

Symptom: flat-list-no-grouping on an inventory surface.
Fix: classify surface first (B1).

### AP3. Summary bar as dashboard `EXECUTION`

Symptom: 3+ numbers on primary surface.
Fix: one magnitude. Maybe two. Never three.

### AP4. Links above action content `EXECUTION`

Symptom: navigation between summary and first card.
Fix: nothing between summary and first actionable item.

### AP5. Blocking action to preserve architecture `ALL`

Symptom: user sees problem on screen A, must navigate to B to act.
Fix: same action, same component, same call → allow contextual access.

### AP6. False urgency on resolved items `EXECUTION`

Symptom: red/negative on terminal states requiring no action.
Fix: accent maps to decision-relevance, not severity.

### AP7. Showing data instead of answers `EXECUTION`

Symptom: ratios, averages, distributions requiring synthesis.
Fix: show the answer. "₹340/दिन कट रहा है." Synthesis = system's job.

### AP8. Over-engineering early `ALL`

Symptom: filters, sort dropdowns, multi-select, advanced controls in v1.
Fix: grouped lists. Static sections. Scan over interaction. Multiple expanded blocks in drilldown → collapse to ONE.

### AP9. Over-empathizing with the constrained agent `ALL`

Symptom: adding comfort features, flexibility, sorting options, or explanatory text to "help the CSP." Treating the agent as a consumer making lifestyle choices.
Fix: remember the CSP is a constrained agent (see USER_CONTEXT.md). The system decides priority. The system decides actions. The UI makes these visible and executable. Don't optimize for agent comfort — optimize for execution speed within system constraints.

---
