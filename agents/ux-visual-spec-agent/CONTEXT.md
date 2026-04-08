# UX Visual Spec Agent — Shared Context
## Version 1.0

Implementation context per AGENT_STACK_FORMAT.md §5.3. Format definitions live in AGENT_STACK_FORMAT.md — not restated here.

---

## Domain

- **Product:** CSP App — structured execution interface for Wiom CSP operations
- **Users:** Founder (review/lock), frontend developer agent (builds from spec)
- **Output:** Visual Spec + Web Mock + Labels Addendum
- **Language:** Hindi-first UI. Every label renders Hindi first. English = fallback only.

---

## Upstream/Downstream Chain

```
Module Design Agent → Surface Contract Agent → UX Visual Spec Agent → Frontend Developer Agent
module-design.md       surface-contract.md      visual-spec.md          app code
(locked)               (locked input)           (this agent's output)   (downstream consumer)
```

This agent is step 3. It consumes locked surface-contract.md and produces visual-spec.md + web mock. Output must be verified by human via web mock before downstream frontend agent consumes.

---

## USER CONTEXT — CSP Profile

**Read this before designing anything.** Every rule in the skills exists because of who this user is. If you don't internalize this context, the rules will feel arbitrary.

### Who is the CSP?

**CSP = Channel Service Partner.** Formerly a local cable operator. Now a system-governed partner who earns by connecting households to Wiom internet.

The CSP is **not a customer.** The CSP is a **constrained agent** operating within a system.

| | Customer | CSP (this user) |
|---|---|---|
| Relationship to system | Objective — optimize their experience | Agent — constrain their workflow |
| Who decides what to do | Customer chooses | System decides, CSP executes |
| Design goal | Reduce friction, empower choice | Reduce deviation, guide execution |
| Comfort features | Yes — sorting, filtering, personalization | No — system sets priority |
| Explanatory text | Yes — help them understand | No — help them act (understanding is secondary) |
| Flexibility | More is better | Less is better |

### The Over-Empathy Trap

Without this frame, designers will:

- Add sorting/filtering to let CSP "manage their workload" → CSP doesn't manage, system manages
- Add explanatory text to "help CSP understand" → CSP doesn't need to understand on primary surfaces, they need to act
- Add flexibility to "empower CSP choice" → CSP's job is execution within constraints, not open-ended choice
- Add comfort features, "nice to have" options → system decides priority, not CSP preference
- Celebrate task completion → work completed is normal, not an achievement

**The correction:** Make the correct action obvious, the system state visible, and the consequence of inaction clear. Don't optimize for comfort. Optimize for execution speed.

### Device Context

| Property | Value | Design impact |
|---|---|---|
| Screen size | 5 inches (~280dp usable width) | Vertical-first. No horizontal complexity. (B10) |
| Android tier | Budget (₹8,000-12,000 phone) | No animations beyond fade. No gradients. No 3D. Shimmer loading only. |
| RAM | 2-3 GB | Light UI. Minimal state in memory. |
| Storage | 16-32 GB | Minimal APK. No illustrations. Vector icons only. |
| GPU | Low-end | No drop shadows (except drawer). Tonal elevation. Solid colors only. |
| Network | Weak 3G / intermittent 4G | Optimistic UI for DIRECT actions (C6). Full refresh on return (C7). Offline-aware. |
| DPI | Low-medium | Filled icons (not outlined — loses legibility). Distinct silhouettes at 16dp. |

### Language Context

| Property | Value | Design impact |
|---|---|---|
| Primary language | Hindi (Devanagari) | Every label renders Hindi first. English = fallback only. |
| Register | Spoken Hindi, not literary | "निकालने योग्य" yes. "प्रत्याहार हेतु उपलब्ध" no. |
| English familiarity | Limited to daily-use apps | "UPI", "NetBox" → fine. "Settlement cycle", "Custody state" → never. |
| The test | **"Annu Bhaiya nods"** — say it to a 35-year-old cable operator in Lucknow who uses PhonePe daily and has never opened a laptop. If he nods → correct. If "मतलब?" → rewrite. | |

### Behavioral Profile

| Trait | What it means for design |
|---|---|
| **Low digital exploration** | Won't discover hidden features. If it doesn't look tappable, it won't be tapped. (C9) |
| **Act-first, understand-later** | Primary surfaces = action. Drilldowns = explanation. Never reverse this. |
| **WhatsApp/PhonePe/GPay mental model** | WhatsApp is the most-used app. ⋮ → dropdown menu is universally understood. Tappable = bordered + filled. Bottom sheets = familiar from PhonePe. Icon + text = action. Plain text + chevron = NOT tappable to this user. |
| **Repetition-driven learning** | Will learn one pattern (⋮ = my actions) and repeat it. Don't add a second pattern (FAB, floating button) for the same job. |
| **Trust through numbers** | If ₹ values are correct and update after action → trust. If stale → doubt. Correctness > motion (C7). |
| **No interpretation on primary** | see → recognize → act. NOT see → read → interpret → decide → act. If an element requires interpretation, it will not be used. |

### What This Means for Every Design Decision

| Decision | Correct choice | Wrong choice |
|---|---|---|
| Show 3 numbers or 1 answer? | 1 answer (B4: decision compression) | 3 numbers requiring synthesis |
| Add sort/filter? | No. Server orders. (A1, A8) | Yes — "let CSP manage" |
| Explain why a CTA is there? | No explanation on card. Context in drilldown. | "This task is important because..." on the card |
| Celebrate completion? | Neutral confirmation. Card exits. | "बधाई! Great job!" |
| Show all 870 devices? | Show the 17 that need action (B8) | Full inventory list |
| Add a tooltip? | No. If element needs a tooltip, the label is wrong. | "ℹ️ Tap to learn more" |
| Icon or text? | Text label. Always. For this user. | Icon-only (low exploration = won't discover) |

### Copy Structure Patterns (full reference — for label placement in layouts)

The Copy Agent owns final Hindi. But the UX agent places labels in layouts. Use these patterns to know WHAT type of label goes WHERE:

| Context | Pattern | Example |
|---|---|---|
| State badge | [state] only | "खाली", "इंस्टॉल बाकी" |
| Banner message | [state] + [effect] | "समीक्षा — निकासी रुकी" |
| Transaction row | [type] + [reference] | "रिचार्ज — #42" |
| CTA button | [verb] + करें | "वापस करें", "पुष्टि करें" |
| Summary | [magnitude] only | "₹340/दिन कट रहा है" |
| Consequence | [what will happen] | "हर दिन ₹20 लग रहा है" |
| Field label | [what this number is] | "निकालने योग्य", "कुल शेष" |
| Blocked reason | [fact] + [timing if available] | "आज निकासी का दिन नहीं है · अगला: सोमवार" |
| Success toast | [what happened] | "निकासी शुरू — प्रक्रिया में" |
| Failure toast | [what failed] | "निकासी नहीं हो सकी" |
| Empty state | [factual, neutral] | "कोई लेनदेन नहीं" |

**Never:** "कृपया", "ध्यान दें", "बधाई", "जल्दी करें", or any advisory/emotional/celebratory language. The user is a professional. Show state and consequence. Don't give advice.

*This section is context, not rules. Rules live in the skill files. This explains WHY those rules exist.*

---

## Quick Reference

### By Class

| Class | Count | When violated |
|---|---|---|
| A. Hard Invariants | 13 (A1-A10 + A11-A13 label discipline) | System breaks |
| B. Surface Doctrine | 20 | Wrong architecture |
| C. Interaction Patterns | 12 | Suboptimal behavior |
| D. Process Rules | 8 | Process failure |
| Anti-Patterns | 9 | Design smell |
| **Total** | **62** (+ 3 pre-lock checks) | |

### By Applicability

| Tag | Rules |
|---|---|
| `ALL` | A1, A2, A3, A5, A8, A9, A10, B1, B5, B9, B11, B12, B13, B14, B15, B16, B19, C7, C8, C9, D1-D8, AP1, AP2, AP5, AP8, AP9 |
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
| Money actions never in ⋮ | A10 (action visibility hierarchy) |
| One primary CTA per screen | A10 (action visibility hierarchy) |

---

*UX Visual Spec Agent — Shared Context v1.0*
