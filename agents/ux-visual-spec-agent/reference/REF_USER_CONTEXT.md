# User Context — CSP Profile

**Read this before designing anything.** Every rule in this folder exists because of who this user is. If you don't internalize this context, the rules will feel arbitrary.

---

## Who is the CSP?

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

---

## The Over-Empathy Trap

Without this frame, designers will:

- Add sorting/filtering to let CSP "manage their workload" → CSP doesn't manage, system manages
- Add explanatory text to "help CSP understand" → CSP doesn't need to understand on primary surfaces, they need to act
- Add flexibility to "empower CSP choice" → CSP's job is execution within constraints, not open-ended choice
- Add comfort features, "nice to have" options → system decides priority, not CSP preference
- Celebrate task completion → work completed is normal, not an achievement

**The correction:** Make the correct action obvious, the system state visible, and the consequence of inaction clear. Don't optimize for comfort. Optimize for execution speed.

---

## Device Context

| Property | Value | Design impact |
|---|---|---|
| Screen size | 5 inches (~280dp usable width) | Vertical-first. No horizontal complexity. (B10) |
| Android tier | Budget (₹8,000-12,000 phone) | No animations beyond fade. No gradients. No 3D. Shimmer loading only. |
| RAM | 2-3 GB | Light UI. Minimal state in memory. |
| Storage | 16-32 GB | Minimal APK. No illustrations. Vector icons only. |
| GPU | Low-end | No drop shadows (except drawer). Tonal elevation. Solid colors only. |
| Network | Weak 3G / intermittent 4G | Optimistic UI for DIRECT actions (C6). Full refresh on return (C7). Offline-aware. |
| DPI | Low-medium | Filled icons (not outlined — loses legibility). Distinct silhouettes at 16dp. |

---

## Language Context

| Property | Value | Design impact |
|---|---|---|
| Primary language | Hindi (Devanagari) | Every label renders Hindi first. English = fallback only. |
| Register | Spoken Hindi, not literary | "निकालने योग्य" yes. "प्रत्याहार हेतु उपलब्ध" no. |
| English familiarity | Limited to daily-use apps | "UPI", "NetBox" → fine. "Settlement cycle", "Custody state" → never. |
| The test | **"Annu Bhaiya nods"** — say it to a 35-year-old cable operator in Lucknow who uses PhonePe daily and has never opened a laptop. If he nods → correct. If "मतलब?" → rewrite. | |

---

## Behavioral Profile

| Trait | What it means for design |
|---|---|
| **Low digital exploration** | Won't discover hidden features. If it doesn't look tappable, it won't be tapped. (C9) |
| **Act-first, understand-later** | Primary surfaces = action. Drilldowns = explanation. Never reverse this. |
| **WhatsApp/PhonePe/GPay mental model** | WhatsApp is the most-used app. ⋮ → dropdown menu is universally understood. Tappable = bordered + filled. Bottom sheets = familiar from PhonePe. Icon + text = action. Plain text + chevron = NOT tappable to this user. |
| **Repetition-driven learning** | Will learn one pattern (⋮ = my actions) and repeat it. Don't add a second pattern (FAB, floating button) for the same job. |
| **Trust through numbers** | If ₹ values are correct and update after action → trust. If stale → doubt. Correctness > motion (C7). |
| **No interpretation on primary** | see → recognize → act. NOT see → read → interpret → decide → act. If an element requires interpretation, it will not be used. |

---

## What This Means for Every Design Decision

| Decision | Correct choice | Wrong choice |
|---|---|---|
| Show 3 numbers or 1 answer? | 1 answer (B4: decision compression) | 3 numbers requiring synthesis |
| Add sort/filter? | No. Server orders. (A1, A8) | Yes — "let CSP manage" |
| Explain why a CTA is there? | No explanation on card. Context in drilldown. | "This task is important because..." on the card |
| Celebrate completion? | Neutral confirmation. Card exits. | "बधाई! Great job!" |
| Show all 870 devices? | Show the 17 that need action (B8) | Full inventory list |
| Add a tooltip? | No. If element needs a tooltip, the label is wrong. | "ℹ️ Tap to learn more" |
| Icon or text? | Text label. Always. For this user. | Icon-only (low exploration = won't discover) |

---

## Copy Structure Patterns (for label placement in layouts)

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

---

*This file is context, not rules. Rules live in A/B/C/D/AP files. This file explains WHY those rules exist.*
