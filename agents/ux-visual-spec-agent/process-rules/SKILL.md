# Process Rules (D1–D8)

> Conforms to AGENT_STACK_FORMAT.md §5.4

**Skill version:** 1.0
**Class:** D — Process Rules
**Source:** UX Agent Skills v2.1

---

## 1. PURPOSE

Enforce the eight process rules (D1–D8) that govern how the UX visual spec agent works — not what it produces, but how it arrives at design decisions, when specs can be locked, how inputs are prioritized, and how behavioral correctness is validated. These rules are separate from design output. They apply to the agent's workflow, not to screen content. A spec produced without following these process rules may look correct but will fail under real conditions.

---

## 2. WHEN

- Before starting any new module or screen spec (D1, D2, D5, D6 apply at the start).
- Before designing any surface (D2 scale question must be answered first).
- During spec creation (D1 constrains the design frame, D4 tests every element).
- Before locking any spec (D3 phase gate, D7 prototype walkthrough, D8 behavioral validation).
- When a locked spec exists for the module being worked on (D5 evolution rules apply).
- When multiple input documents are present (D6 hierarchy resolves conflicts).
- When consultant feedback is received (D3 override/accept table applies).

---

## 3. REQUIRED INPUTS

- Module name and scope.
- Last locked Visual Spec for the module (if one exists).
- Surface Contract §1 (data fields) and §4 (behavioral assertions, time constraints, failure signals).
- UX Skills document (this skill set).
- Brand + Token file reference.
- Consultant review feedback (when in review phase).
- Founder authorization status (for lock decisions).

---

## 4. FRAMEWORK

### D1. Constrained Agent Frame (PROCESS)

CSP is a constrained agent, not a free-choice user. The system decides priority and action availability. The UI makes these visible and executable.

**Primary surface rule:** Do not require interpretation on primary surfaces. CSP should see, recognize, and act. Not see, read, interpret, decide, then act.

The cognitive chain must be:

| Surface type | Allowed cognitive chain |
|---|---|
| Primary (execution) | See → Recognize → Act |
| Secondary (drilldown, detail) | See → Read → Interpret → Decide → Act |

**Bounded understanding** is allowed on secondary surfaces (drilldowns, detail screens). Context and explanation live there. Primary surfaces are for action, not comprehension.

**Design implication:** If a primary surface requires the CSP to read a paragraph, interpret a ratio, or compare options before acting — the design violates D1. Move the interpretation to a drilldown. Keep the action on the primary surface.

---

### D2. Start from User, Arrive at System (PROCESS)

Never start from system fields and work toward the screen. Start from the user and work toward the system.

**The four-step sequence (mandatory, in order):**

| Step | Question | Output |
|---|---|---|
| Step 1 | What does the user actually say? (their language) | User's real question in their words |
| Step 2 | What information answers their question? | The answer concept, not the field name |
| Step 3 | Which system fields provide that? | Specific API fields that carry the answer |
| Step 4 | How does the screen render those fields? | Layout, placement, visual treatment |

If you skip to Step 3 or Step 4 without completing Step 1 and Step 2, the screen will be system-first. This is the most common failure mode.

**Scale question (ask before designing):**

Before designing any surface, answer these three questions:

1. "What's the realistic upper bound for items on this surface?"
2. "What's the typical count? What's the extreme count?"
3. "Does this grow over time or stay bounded?"

Then design for the extreme, not the typical.

**Scale/pattern table:**

| Item count | Pattern | Behavior |
|---|---|---|
| < 20 items | Flat list | Show all. No pagination. No overflow indicator. |
| 20–100 items | Capped window + overflow indicator | Show top N (server-ordered). Display "+X more" or equivalent. |
| 100+ items | Execution surface (capped) + separate explore surface | Execution shows capped actionable items. Explore surface for browse/filter/search. |

If the scale question is not answered before design begins, the surface will be designed for the typical case and will break at the extreme.

---

### D3. Spec → Review → Lock → Build (PROCESS)

Never build before lock. Never lock before consultant review.

**Phase table:**

| Phase | Activity | Owner |
|---|---|---|
| Draft | UX agent produces visual spec | Agent |
| Review Round 1 | Consultant reviews structure | Consultant |
| Amendments | Agent applies fixes, pushes back where needed | Agent + Founder |
| Review Round 2 | User-first evaluation | Consultant + Founder |
| Lock | Spec frozen. No changes without amendment process. | Founder |
| Build | Code + copy in one pass | Agent |

**Violation:** Starting build before the Lock phase is complete. Starting Lock before Review Round 2 is complete. Skipping Review Round 1 entirely.

**Consultant feedback — when to override vs accept:**

| Feedback type | Decision process |
|---|---|
| "Remove X" | Does X answer one of the user's core questions? If no → remove. If yes → defend with user scenario. |
| "Add Y" | Does Y change the surface type? Does it violate a locked invariant? If yes to either → push back with citation. If no → evaluate against D2 (does it answer a user question?). |
| "This is system-first" | They're probably right. Check: did you start from system states or user questions? If you started from system states → accept and redo from D2 Step 1. |
| "Fix the label" | Say it out loud in Hindi. "Annu Bhaiya nods" test. If the target CSP would understand it without asking "मतलब?" → current label is fine, push back. If not → accept. |

**When to override consultant feedback:** Consultant protects architectural purity at expense of user efficiency. The user's ability to act quickly is more important than structural elegance. If removing an element forces the user into a drilldown for something they need on every visit → override and defend.

**When to accept consultant feedback:** You applied task-feed doctrine to an inventory problem. Your scale assumption was wrong. You started from system states instead of user questions. These are real errors, not style disagreements.

---

### D4. Removal/Addition Test (PROCESS)

Run on every element before locking any spec.

**The two-part test:**

| Test | Action |
|---|---|
| If removing the element does NOT reduce correctness of the user's next action | REMOVE the element |
| If the element is missing AND this creates uncertainty about money, timing, or state | ADD the element |

**Application:** This test runs on every label, every number, every badge, every subtitle, every link, every secondary element on every screen. No element survives without passing one of these two conditions.

**What "correctness of next action" means:** The user takes the right action, on the right item, at the right time, with confidence. If the element's absence does not degrade any of these four — it is noise. Remove it.

**What "uncertainty about money, timing, or state" means:** The user would hesitate, call ops, or take a wrong action because they cannot determine: how much money is involved, when something will happen, or what the current status is. If the element's absence creates any of these — it is essential. Add it.

---

### D5. Evolve from Last Locked Spec (PROCESS)

If a locked Visual Spec exists for this module:

1. **Treat it as baseline.** Read it first. Read it completely before opening any other input.
2. **Apply ONLY changes required by:** Surface Contract §4 (behavioral assertions that mandate different behavior), Surface Contract §1 (new or changed data that affects behavior or intent clarity).
3. **Every change from the locked spec must cite which SC field OR §4 assertion forced it.** No uncited changes. No "improvements." No "while I'm here" cleanups.

If no forcing condition exists → do not change. The locked spec stands.

**No greenfield redesign** unless explicitly authorized by founder. Even if the locked spec has known issues, the process is: amendment request → review → lock new version. Not: ignore locked spec → redesign from scratch.

**The test:** If Surface Contract adds a new field, but the locked spec does not need it for behavior or intent clarity → it does NOT appear on screen. New data does not automatically earn screen space. It must pass D4 (removal/addition test) AND be required by §4 behavioral assertions or §1 behavioral/intent impact.

**Change log requirement:** When evolving a locked spec, produce a change log that lists every change with its forcing citation:

| Change | Forcing source | Citation |
|---|---|---|
| Added [element] | SC §4 assertion | "[exact assertion text]" |
| Modified [element] | SC §1 new field | "[field name] affects [behavior]" |
| Removed [element] | SC §4 assertion | "[assertion that makes element unnecessary]" |
| Unchanged | — | No forcing condition |

---

### D6. Input Hierarchy (PROCESS)

When multiple inputs are present, follow strict read order. Higher priority input overrides lower.

**Priority order (1 = highest):**

| Priority | Input | Role |
|---|---|---|
| 1 | Last locked Visual Spec | Baseline — what exists and is approved |
| 2 | Surface Contract §4 | Behavioral assertions — what must change |
| 3 | Surface Contract §1 | Data — what fields exist |
| 4 | UX Skills (this document) | Design constraints — how to apply |
| 5 | Brand + Tokens | Visual values — how it looks |

**Rules:**

- Higher priority input overrides lower. A §4 behavioral assertion overrides a UX skill preference. A locked spec baseline overrides a §1 data field suggestion.
- Lower inputs cannot justify changes that violate higher ones. You cannot use a UX skill rule to override a §4 behavioral assertion. You cannot use Brand + Tokens to override the locked spec baseline.
- If inputs conflict → do not resolve locally. Flag for founder. Document the conflict: which inputs, which specific assertions, what the conflict is.

**Goal:** Preserve continuity while applying only necessary changes. The locked spec provides continuity. §4 and §1 provide necessity. UX Skills and Brand provide method. This order is not a suggestion — it is the read sequence.

---

### D7. Prototype Before Lock (PROCESS)

Always build an interactive prototype of the primary surface before locking the spec. Show it to the founder. Walk through top to bottom.

**The walkthrough test:** Point at every element and answer three questions:

| Question | What it tests |
|---|---|
| 1. What is this? | Element has a clear identity. Not "some kind of indicator." |
| 2. Why is it here? | Element passes D4 (removal/addition test). Has a reason. |
| 3. What happens when the user taps it? | Interaction is defined. Flow is complete (B11). |

**The simplification trigger:** If any answer requires "well, it depends on..." → the design needs simplification. "It depends" means the element's behavior is state-dependent in a way that is not visible to the user. Either make the state visible or simplify the behavior.

**Prototype scope:** The prototype covers the primary surface only. Drilldowns and secondary surfaces can be spec'd without prototype — but the primary surface must be walked through interactively before lock.

**Walkthrough participants:** Founder is mandatory. Consultant is recommended. Engineer is optional but valuable for feasibility feedback.

---

### D8. Behavioral Validation (PROCESS)

After spec is created, before lock — validate that the spec produces correct behavior, not just correct rendering. A spec can look right in a wireframe and fail in use.

**For each execution surface, answer three questions:**

| Question | Source |
|---|---|
| 1. What is the expected action? | Surface Contract §4 |
| 2. What is the time budget? | Surface Contract §4 time constraint |
| 3. What are the failure signals? | Surface Contract §4 failure signals |

**Simulate the walkthrough:**

Open screen → can user identify the correct action within time budget?

- **YES** → pass. Move to next surface.
- **NO** → which element caused hesitation? → fix that element → re-simulate.

The simulation is mental, not interactive. Walk through the screen as the target CSP persona. Use their cognitive model, not yours.

**Behavioral pass/fail table:**

| Check | Pass condition | Fail signal |
|---|---|---|
| User finds correct CTA | Identifies CTA within time budget (from §4) | Scrolling, reading, interpreting before finding CTA |
| User understands state | Glance comprehension (≤2s for passive state display) | Asks "मतलब?" or taps where CTA would be but isn't |
| User knows why blocked | Reads reason, understands timing, moves on | Taps disabled CTA repeatedly |
| User trusts numbers | Acts on displayed value without verification | Calls ops to verify the number shown on screen |

**Mandatory gate:** If any execution surface fails behavioral validation → fix spec before lock. Do not ship a spec that passes visual review but fails behavioral review.

**Behavioral validation vs visual review:** Visual review checks whether the spec renders correctly (right elements, right tokens, right spacing). Behavioral validation checks whether the spec produces correct user behavior (right action, right timing, right confidence). Both must pass. Visual pass + behavioral fail = spec is not ready for lock.

**Re-simulation loop:** Fix → re-simulate → pass/fail. Continue until all four checks pass for every execution surface. There is no "close enough" on behavioral validation. Either the user finds the CTA in time or they don't.

---

## 5. RULES

- IF the agent starts designing from system fields or API structure instead of user questions → REJECT (D2 violated — must start from Step 1: what does the user actually say?).
- IF the scale question (upper bound, typical, extreme, growth) is not answered before designing a surface → REJECT (D2 violated — scale question is mandatory before design).
- IF a surface is designed for the typical count instead of the extreme count → REJECT (D2 violated — design for the extreme, not the typical).
- IF a surface with < 20 items uses pagination or overflow → FLAG (D2 scale/pattern — flat list is sufficient).
- IF a surface with 100+ items has no separate explore surface → REJECT (D2 violated — execution surface alone cannot handle 100+ items).
- IF build begins before the spec is locked → REJECT (D3 violated — never build before lock).
- IF lock is attempted before consultant review → REJECT (D3 violated — never lock before consultant review).
- IF consultant says "this is system-first" AND the agent started from system states → ACCEPT feedback and redo from D2 Step 1 (D3 accept condition met).
- IF consultant says "remove X" AND X answers one of the user's core questions → OVERRIDE with user scenario defense (D3 override condition met).
- IF consultant says "remove X" AND X does not answer a user core question → ACCEPT and remove (D3 accept condition met).
- IF an element can be removed without reducing correctness of the user's next action → REMOVE (D4 — element is noise).
- IF an element is missing AND this creates uncertainty about money, timing, or state → ADD (D4 — element is essential).
- IF any element in a spec has not been tested against D4 before lock → REJECT (D4 violated — removal/addition test is mandatory for every element).
- IF a locked Visual Spec exists for the module AND the agent does not read it first → REJECT (D5 violated — locked spec is baseline).
- IF a change from the locked spec does not cite a forcing condition from SC §4 or SC §1 → REJECT (D5 violated — every change must cite its forcing source).
- IF changes are made to a locked spec without a forcing condition ("improvements", "cleanups", "while I'm here") → REJECT (D5 violated — no uncited changes).
- IF a greenfield redesign is attempted without explicit founder authorization → REJECT (D5 violated — no greenfield without authorization).
- IF a new SC §1 field is added to the screen without passing D4 AND without §4 behavioral forcing → REJECT (D5 violated — new data does not automatically earn screen space).
- IF a lower-priority input overrides a higher-priority input → REJECT (D6 violated — hierarchy is strict).
- IF a UX skill rule is used to override a §4 behavioral assertion → REJECT (D6 violated — §4 outranks UX skills).
- IF Brand + Tokens override the locked spec baseline → REJECT (D6 violated — locked spec outranks brand).
- IF conflicting inputs are resolved locally instead of flagged for founder → REJECT (D6 violated — conflicts go to founder).
- IF a spec is locked without an interactive prototype walkthrough of the primary surface → REJECT (D7 violated — prototype before lock is mandatory).
- IF any element in the prototype walkthrough requires "well, it depends on..." → REJECT (D7 violated — design needs simplification).
- IF the walkthrough does not include the founder → REJECT (D7 violated — founder is mandatory participant).
- IF an execution surface fails any of the four behavioral checks → REJECT (D8 violated — fix before lock).
- IF a spec passes visual review but fails behavioral validation → REJECT (D8 violated — both must pass).
- IF behavioral validation is skipped because visual review passed → REJECT (D8 violated — behavioral validation is a separate mandatory gate).
- IF the user cannot find the correct CTA within the time budget → REJECT (D8 violated — CTA findability failed).
- IF the user would need to call ops to verify a number shown on screen → REJECT (D8 violated — number trust failed).

---

## 6. OUTPUT

For each spec or design workflow reviewed, produce:

- **Process compliance report:** Each rule D1–D8 marked as COMPLIANT, VIOLATED, or NOT APPLICABLE (with justification for N/A).
- **Verdict:** PASS or REJECT.
- **Violations list:** Each violation cites the rule ID (D1–D8), the specific sub-rule, and the exact process step or element that violates it.
- **No partial passes.** All applicable D-class rules must pass before the spec can proceed to lock.
- **Fix directive:** For each violation, state what process step must be redone or what element must be retested.
- **Change log:** When D5 applies (evolving a locked spec), output includes the change log table with forcing citations for every change.

---

## 7. FAIL CONDITIONS

- Starting design from system fields or API structure instead of user questions (D2).
- Designing for the typical case instead of the extreme case (D2).
- Beginning build before spec lock, or locking before consultant review (D3).
- Accepting consultant feedback without evaluating it against the override/accept table (D3).
- Locking a spec with any element that has not been tested against D4 removal/addition test.
- Ignoring a locked Visual Spec and starting from scratch without founder authorization (D5).
- Making uncited changes to a locked spec (D5).
- Resolving input conflicts locally instead of flagging for founder (D6).
- Locking a spec without prototype walkthrough of primary surface (D7).
- Accepting "well, it depends on..." as an answer during prototype walkthrough (D7).
- Locking a spec that passes visual review but fails behavioral validation (D8).
- Skipping behavioral validation because "it looks right" (D8).
- Shipping a spec where the user cannot find the correct CTA within the time budget (D8).

---

## 8. DOES NOT DO

- Does not design screens or propose layouts (that is the spec agent's design output).
- Does not write copy (that is [COPY_AGENT]).
- Does not define new tokens (that is Founder decision via token governance).
- Does not evaluate aesthetic quality, visual polish, or brand feel.
- Does not enforce Hard Invariants (that is Class A).
- Does not enforce Surface Doctrine (that is Class B).
- Does not enforce Interaction Patterns (that is Class C).
- Does not enforce Rendering Patterns or Execution Visibility (those are Class E and Class F).
- Does not resolve input conflicts between documents (that is Founder decision per D6).
- Does not authorize greenfield redesigns (that is Founder decision per D5).

---

## 9. TRACEABILITY

| Rule | Source | Applies to |
|---|---|---|
| D1 | UX Agent Skills v2.1, Constrained Agent Frame | ALL modules — design frame |
| D2 | UX Agent Skills v2.1, Start from User Arrive at System | ALL modules — design sequence |
| D3 | UX Agent Skills v2.1, Spec Review Lock Build | ALL modules — workflow phases |
| D4 | UX Agent Skills v2.1, Removal/Addition Test | ALL modules — element validation |
| D5 | UX Agent Skills v2.1, Evolve from Last Locked Spec | ALL modules with existing locked specs |
| D6 | UX Agent Skills v2.1, Input Hierarchy | ALL modules — input conflict resolution |
| D7 | UX Agent Skills v2.1, Prototype Before Lock | ALL modules — primary surface validation |
| D8 | UX Agent Skills v2.1, Behavioral Validation | EXECUTION surfaces — behavioral correctness |
