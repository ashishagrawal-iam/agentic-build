# Anti-Patterns (AP1-AP9)

> Conforms to AGENT_STACK_FORMAT.md §5.4

**Skill version:** 1.0
**Class:** AP — Anti-Patterns
**Source:** UX Agent Skills v2.1

---

## 1. PURPOSE

Define the nine anti-patterns (AP1-AP9) that UX visual spec agents fall into repeatedly. These are not edge cases. They are gravitational defaults — the thing you will do if you are not actively resisting it. If you catch yourself doing any of these, stop and redesign. Every anti-pattern has a named symptom and a concrete fix. This skill is a self-check gate, not a review tool.

---

## 2. WHEN

- Before locking any screen spec — run the full AP1-AP9 checklist against the design.
- During design when you feel resistance or uncertainty — check if the resistance is an anti-pattern pulling you toward a bad default.
- When reviewing a spec that "feels right" but has no clear justification — anti-patterns feel natural. That is the danger.
- When adding a new feature, control, or data element to a surface — check AP3, AP7, AP8, AP9.
- When structuring a screen around system states or API responses — check AP1, AP2, AP5.

---

## 3. REQUIRED INPUTS

- Screen spec or wireframe under review (or in-progress design).
- Surface classification (B1) for the screen.
- List of system states the screen handles.
- List of user questions the screen answers.
- All CTAs, controls, and interactive elements on the screen.
- Data elements displayed and their source (server fields).

---

## 4. FRAMEWORK

### AP1. Designing from States Instead of Questions (ALL)

**Symptom:** The screen has one section per system state. Layout mirrors the state machine. Sections are named after states or state transitions.

**Why it happens:** The API contract lists states. The spec agent organizes the screen to match. This feels systematic and complete. It is neither — it is inside-out design.

**Fix:** Start from user questions, not system states. The user does not think in states. The user thinks: "What do I need to do?" "How much am I losing?" "What happened?" Design sections that answer questions. States determine content within those sections, not the sections themselves.

**Test:** Read the section headers. If they map 1:1 to an enum → AP1 is active.

---

### AP2. Applying One Module's Doctrine to Another (ALL)

**Symptom:** A flat-list-no-grouping pattern is applied to an inventory surface. Or a grouped-card pattern is applied to a transaction feed. The pattern was correct somewhere else. Here it is wrong.

**Why it happens:** The agent learned a pattern from a previous module and applied it without re-classifying. Pattern transfer without surface classification.

**Fix:** Classify the surface first (B1). Every module gets its own classification. The correct pattern follows from the surface type, not from what worked last time.

**Test:** Is the layout pattern justified by THIS surface's classification, or inherited from another module?

---

### AP3. Summary Bar as Dashboard (EXECUTION)

**Symptom:** 3+ numbers on the primary surface. The summary section has become a mini-dashboard with multiple metrics, ratios, or KPIs competing for attention.

**Why it happens:** Every number feels important. Removing any feels like hiding information. The agent conflates "available data" with "necessary data."

**Fix:** One magnitude. Maybe two. Never three. The summary exists to answer ONE question: "How big is the problem?" If the user needs to synthesize multiple numbers to understand magnitude → the summary has failed.

**Test:** Count the numbers in the summary. If >= 3 → AP3 is active.

---

### AP4. Links Above Action Content (EXECUTION)

**Symptom:** Navigation links, tabs, or secondary access points appear between the summary and the first actionable card. The user must scroll past or mentally skip non-actionable elements to reach the first thing they can act on.

**Why it happens:** Information architecture logic says "provide navigation context before content." On execution surfaces, this is wrong. The user came to act, not to navigate.

**Fix:** Nothing between summary and first actionable item. Links go at the bottom. Always. No exceptions on execution surfaces.

**Test:** Is there ANY non-actionable element between the summary and the first card? If yes → AP4 is active.

---

### AP5. Blocking Action to Preserve Architecture (ALL)

**Symptom:** User sees a problem on screen A but must navigate to screen B to act on it. The action exists in the system but is architecturally separated from the context where the need is visible.

**Why it happens:** Clean architecture. Each screen has a defined scope. Actions belong to their "home" screen. This is correct for code organization. It is wrong for user execution.

**Fix:** Same action, same component, same server call → allow contextual access. If the user can see the problem here, they must be able to act here. Use entry-point parity (B4): identical CTA atom, identical API call, no logic duplication.

**Test:** Can the user see a problem on this screen but NOT act on it here? If yes → AP5 is active.

---

### AP6. False Urgency on Resolved Items (EXECUTION)

**Symptom:** Red/negative visual treatment on terminal states that require no action. Items that are done, resolved, or past are styled with alert colors because the original state was severe.

**Why it happens:** The state WAS urgent. The accent was set when it was urgent. Nobody updated the accent when the state resolved. Or: severity is treated as a permanent property of the item rather than a property of the current decision context.

**Fix:** Accent maps to decision-relevance, not severity. If the user cannot act on it → neutral accent. A resolved critical issue and a resolved minor issue look the same: resolved. The visual weight belongs to items that need action NOW.

**Test:** Are there any red/alert-styled elements that require no user action? If yes → AP6 is active.

---

### AP7. Showing Data Instead of Answers (EXECUTION)

**Symptom:** The screen shows ratios, averages, distributions, or multi-variable displays that require the user to synthesize an answer. The user must do mental math or comparison to understand what the data means.

**Why it happens:** The data is available from the API. Showing it feels transparent and complete. The agent assumes the user will interpret it. The CSP will not. They need the answer, not the inputs.

**Fix:** Show the answer. Not the data. "Rs.340/din kat raha hai." Synthesis is the system's job. The user's job is to act on the answer. If the screen shows inputs and expects the user to compute the conclusion → the system has abdicated its responsibility.

**Test:** Does the user need to do ANY mental math or comparison to understand what to do? If yes → AP7 is active.

---

### AP8. Over-Engineering Early (ALL)

**Symptom:** Filters, sort dropdowns, multi-select, advanced search, tabbed views, or interactive controls in v1. Multiple expanded blocks in a drilldown where one would suffice.

**Why it happens:** Anticipating future needs. "They'll need to filter eventually." "Power users will want sorting." This is premature optimization of interaction complexity. In v1, the system knows enough to present the right order. The user does not need to customize.

**Fix:** Grouped lists. Static sections. Scan over interaction. The system decides order (A8). The user scans, not searches. Multiple expanded blocks in drilldown → collapse to ONE. Add interaction controls only when data proves the static order is insufficient.

**Test:** Are there any interactive controls (filter, sort, multi-select, tabs) that could be replaced by a static server-ordered list? If yes → AP8 is active.

---

### AP9. Over-Empathizing with the Constrained Agent (ALL)

**Symptom:** Adding comfort features, flexibility, sorting options, choice architecture, or explanatory text to "help the CSP." Treating the agent as a consumer making lifestyle choices. Designing for autonomy when the system provides direction.

**Why it happens:** Empathy. The designer imagines the CSP's stress and wants to give them control, options, and gentle guidance. This instinct is correct for consumer products. It is wrong here. The CSP is a constrained agent operating within system rules. More options = more cognitive load = slower execution = worse outcomes.

**Fix:** Remember the CSP is a constrained agent. The system decides priority. The system decides actions. The UI makes these visible and executable. Do not optimize for agent comfort — optimize for execution speed within system constraints. Remove every element that exists to make the user "feel good" rather than act fast.

**Test:** For each element on the screen, ask: "Does this help the user act faster, or does it help the user feel better?" If the answer is "feel better" → AP9 is active.

---

## 5. RULES

- IF a screen has sections that map 1:1 to system state enums → REJECT (AP1 violated — designing from states instead of questions).
- IF section headers are named after states or state transitions rather than user questions → REJECT (AP1 violated).
- IF a layout pattern is carried from another module without re-classifying the surface (B1) → REJECT (AP2 violated — applying one module's doctrine to another).
- IF a flat-list pattern is used on a surface that requires grouping, or a grouped pattern on a surface that requires flat ordering → REJECT (AP2 violated).
- IF 3 or more numbers appear in the summary section of an execution surface → REJECT (AP3 violated — summary bar as dashboard).
- IF the user must synthesize multiple summary numbers to understand magnitude → REJECT (AP3 violated).
- IF any non-actionable element (link, tab, navigation) appears between the summary and the first actionable card on an execution surface → REJECT (AP4 violated — links above action content).
- IF navigation or secondary access points precede the first actionable item → REJECT (AP4 violated).
- IF the user can see a problem on one screen but must navigate to another screen to act on it → REJECT (AP5 violated — blocking action to preserve architecture).
- IF an action is architecturally separated from the context where the need is visible → REJECT (AP5 violated).
- IF red/alert/negative visual treatment is applied to a terminal state requiring no user action → REJECT (AP6 violated — false urgency on resolved items).
- IF accent color reflects historical severity rather than current decision-relevance → REJECT (AP6 violated).
- IF the screen shows ratios, averages, or distributions that require user synthesis to reach a conclusion → REJECT (AP7 violated — showing data instead of answers).
- IF the user must perform mental math or comparison to determine what to do → REJECT (AP7 violated).
- IF v1 includes filters, sort dropdowns, multi-select, or advanced interactive controls that could be replaced by server-ordered static lists → REJECT (AP8 violated — over-engineering early).
- IF a drilldown has multiple expanded blocks where one collapsed block would suffice → REJECT (AP8 violated).
- IF any element exists to provide user comfort, flexibility, or choice rather than execution speed → REJECT (AP9 violated — over-empathizing with the constrained agent).
- IF explanatory text, sorting options, or choice architecture is added to "help" a constrained agent → REJECT (AP9 violated).

---

## 6. OUTPUT

For each screen reviewed, produce:

- **Anti-pattern scan result:** List of AP1-AP9 with CLEAR or TRIGGERED for each.
- **For each TRIGGERED anti-pattern:**
  - The specific symptom observed in the spec.
  - The exact element(s) exhibiting the anti-pattern.
  - The fix directive (what must change, referencing the fix from the framework).
- **Self-check verdict:** If ANY anti-pattern is triggered → stop and redesign the affected section before proceeding with other review classes.
- **No exceptions.** Anti-patterns are not warnings. They are redesign triggers.

---

## 7. FAIL CONDITIONS

- Proceeding with a design after detecting an active anti-pattern without redesigning.
- Treating an anti-pattern as a "known issue" or "acceptable trade-off."
- Skipping the AP checklist because the design "feels right."
- Detecting AP1 (designing from states) but keeping the state-based layout because "it maps cleanly to the API."
- Detecting AP8 (over-engineering) but keeping controls because "users might need them later."
- Detecting AP9 (over-empathizing) but keeping comfort elements because "it improves UX."
- Running the AP checklist after locking the spec instead of before.
- Applying the checklist selectively (checking some APs but not all).

---

## 8. DOES NOT DO

- Does not design screens or propose layouts (that is the spec agent's job).
- Does not replace surface classification (that is B1 in Surface Doctrine).
- Does not enforce Hard Invariants (that is Class A).
- Does not enforce Surface Doctrine rules (that is Class B).
- Does not enforce Interaction Patterns (that is Class C).
- Does not enforce Process Rules (that is Class D).
- Does not define what the correct design IS. Only identifies what it is NOT.
- Does not provide partial credit. An anti-pattern is either active or it is not.

---

## 9. TRACEABILITY

| Anti-Pattern | Source | Applies to |
|---|---|---|
| AP1 | UX Agent Skills v2.1, Designing from States Instead of Questions | ALL surfaces |
| AP2 | UX Agent Skills v2.1, Applying One Module's Doctrine to Another | ALL surfaces |
| AP3 | UX Agent Skills v2.1, Summary Bar as Dashboard | EXECUTION surfaces |
| AP4 | UX Agent Skills v2.1, Links Above Action Content | EXECUTION surfaces |
| AP5 | UX Agent Skills v2.1, Blocking Action to Preserve Architecture | ALL surfaces |
| AP6 | UX Agent Skills v2.1, False Urgency on Resolved Items | EXECUTION surfaces |
| AP7 | UX Agent Skills v2.1, Showing Data Instead of Answers | EXECUTION surfaces |
| AP8 | UX Agent Skills v2.1, Over-Engineering Early | ALL surfaces |
| AP9 | UX Agent Skills v2.1, Over-Empathizing with the Constrained Agent | ALL surfaces |
