# Interaction Patterns (C1–C12)

> Conforms to AGENT_STACK_FORMAT.md §5.4

**Skill version:** 1.0
**Class:** C — Interaction Patterns
**Source:** UX Agent Skills v2.1

---

## 1. PURPOSE

Provide reusable interaction tactics (C1–C12) that govern how the CSP interacts with UI elements — action complexity, progressive disclosure, card lifecycle, temporal behavior, optimistic updates, post-action refresh, timing explicitness, affordance matching, type icons, inaction response, and batch thresholds. These are patterns, not invariants. Apply when the pattern matches. Don't force-apply.

---

## 2. WHEN

- When designing or reviewing any screen that involves user actions (taps, confirmations, flows).
- When deciding how to present an action: inline, bottom sheet, drilldown, or full screen.
- When structuring information layers within a drilldown or detail view.
- When defining card behavior across lifecycle states.
- When specifying timing, refresh, or post-action behavior.
- When choosing icons, affordances, or batch display strategies.
- When reviewing inaction/nudge behavior on execution surfaces.

---

## 3. REQUIRED INPUTS

- Screen spec or wireframe under review.
- Server API contract (actions, states, ordering, flags).
- Action inventory for the screen (what the user can do).
- Card state model (if execution surface).
- Module type (EXECUTION, MONEY, ALL) to determine which patterns apply.
- Target persona context (budget Android, 3G, low-exploration user).

---

## 4. FRAMEWORK

### C1. Action Complexity Tiers (EXECUTION)

Every action falls into exactly one of four tiers. The tier determines the interaction pattern. No mixing.

**4-tier table:**

| Condition | Tier | Pattern |
|---|---|---|
| Nothing needed | DIRECT | One tap → instant. Optimistic UI. |
| Structured input (low stakes) | ACTION_SHEET | Tap → bottom sheet → confirm. Wait for server. No exceptions. |
| Full context before deciding | DRILLDOWN_REQUIRED | Tap → drilldown opens. CTA inside. |
| Financial/irreversible + multi-step | FULL_SCREEN | Tap → full screen flow. Confirmation required. |

**Default escalation:** DIRECT → ACTION_SHEET → DRILLDOWN_REQUIRED → FULL_SCREEN. Escalate only when required.

**Hard rule:** ACTION_SHEET = wait for server response. Show loading on CTA. Never optimistic UI for structured input. DIRECT = optimistic. No mixing.

**FULL_SCREEN — use when ALL conditions are true:**

1. Financial or irreversible consequence.
2. Requires user confirmation.
3. Requires continuous context visibility (balance, limits).
4. Multi-step or cognitive load > 1 input.

**Never use ACTION_SHEET for high-stakes financial actions.** Withdrawal = FULL_SCREEN. Slot picker = ACTION_SHEET.

**Bounded deviations:** Deviations from the primary action are valid ONLY:

- AFTER the primary action is complete, OR
- As preparation that does not delay the primary action (e.g., call customer before dispatch — valid only if dispatch still happens within time constraint).

If a deviation delays the primary action → it is a failure, not a valid path.

---

### C2. Progressive Disclosure (DRILLDOWN)

Three layers of information depth. Each layer answers a different question.

**Layer table:**

| Layer | Content | Default state |
|---|---|---|
| Layer 1 | H1 + State for all sections | ONE worst expanded |
| Layer 2 | Metrics, thresholds, gaps | Collapsed (▸) |
| Layer 3 | Historical, reference | Always collapsed |

**Rules:**

1. Only ONE block expanded at a time.
2. Layer 1 = answer. Layer 2 = explanation. Layer 3 = reference.
3. ▸/▾ chevrons on every collapsible block (12dp, text.hint).

**The trap:** Expanding all degraded sections "for visibility." The CSP doesn't need to see every problem simultaneously — they need the WORST one and act on it. One expanded block focuses attention. Multiple scatter it.

---

### C3. Card Lifecycle (EXECUTION)

One entity = one card throughout its lifecycle. Card morphs through states — forward and backward. Never restarts. Never duplicates.

**Fixed vs Changes table:**

| Aspect | Behavior |
|---|---|
| Fixed | ID + locality, Type icon (🏠🔧📦₹⚠), Accent color (per module) |
| Changes per state | CTA label, Reason line, Timer state |

**Backward transitions valid:** CUSTOMER_DENIED → back to ESCALATED. Same card, same position, updated state.

---

### C4. Passive Awareness (EXECUTION)

Not every card demands action. Some exist for awareness.

1. Zero CTA. Card body tap = only interaction.
2. Reason line: active voice with correct subject ("ग्राहक चुन रहा है", not "waiting").
3. Passive ≠ invisible. Card exists so CSP knows the state.

---

### C5. Temporal Display (EXECUTION)

Terminal states don't linger. Feed is for active work.

1. Display duration: server-configured `dismiss_after_seconds` (typically 3–5s).
2. No "देखें ›" on departing cards. No drilldown.
3. Brief confirmation → exit.

---

### C6. Optimistic-first (EXECUTION)

For DIRECT actions on budget Android + 3G: show success immediately. Rollback + toast if server disagrees.

1. Not for ACTION_SHEET. Wait for server on structured input.
2. On rollback: revert card + toast with reason. Never leave UI showing success while system shows failure.

---

### C7. Post-action Refresh (ALL)

After successful action: navigate back → full server refresh → atomic re-render of ALL dependent elements (cards, summary, aggregates, overflow count). No partial updates. No stale numbers.

**Correctness > motion.** If data is right, user trusts. If stale, user doubts.

**In-flight indicator:** Between success screen and refreshed data (300–600ms), show "अपडेट हो रहा है" text. Non-blocking. Disappears on data arrival.

**No-change guard:** If server data hasn't updated yet, show 2-second ephemeral "स्थिति अपडेट हो गई" message. No retry loops.

**What NOT to do:**

- No optimistic UI for list removal (local decrement of ₹ without server confirmation).
- No card fade/slide animations.
- No per-item staggered removal in batch.
- No partial list patching.

---

### C8. Timing Explicitness (ALL)

Never leave timing implicit.

**Wrong / Right table:**

| Wrong | Right |
|---|---|
| "Processing time varies" | "Withdrawals processed Mon & Thu. Next: Thursday." |
| "Scheduled" | "आज 3-5 PM" |
| "Expiring soon" | "3 दिन बाकी" |
| "Currently restricted" | "28 मार्च से" |

---

### C9. Affordance Matching (ALL)

Tappable elements must look tappable per the user's daily app vocabulary (WhatsApp, PhonePe, GPay, Paytm, JioMart patterns).

**What looks tappable to this user:**

- Bordered elements with background fill (chips, cards, tiles).
- Icon + text combinations (like GPay's action tiles).
- Bottom sheets with list items (like PhonePe's payment options).
- Colored icon circles with labels below (like JioMart category tiles).
- ⋮ in header → dropdown menu (like WhatsApp — most-used app. Universal "more options" pattern.)

**What does NOT look tappable:**

- Plain text with a trailing chevron (looks like static label).
- Underlined text without background (web hyperlink — unfamiliar on mobile).
- Text links stacked vertically without borders (looks like settings description).

**Recognition vs interpretation:** The user's flow must be: see → recognize → tap. NOT: see → read → interpret → decide → tap. If an element requires interpretation, it will not be used by this persona. When in doubt, add text label. Text > icon for low-exploration users.

---

### C10. Type Icons (EXECUTION)

Encode action/destination, not object.

**Wrong / Right table:**

| Wrong | Right | Reason |
|---|---|---|
| Router icon for Install | 🏠 House | Going to a home |
| Router icon for NetBox | 📦 Box | Device logistics |

Distinct silhouettes at 16dp. Filled variant. Type-level, not state-level.

---

### C11. Inaction Response (EXECUTION)

When CSP does not act within time constraint from §4 behavioral assertions, the app MAY respond with client-side visual emphasis. This is NOT server-driven reordering — it is local visual nudging.

**Allowed (client-side, visual only):**

| Trigger | Response |
|---|---|
| No action within N seconds | Pulse or highlight CTA border |
| No action within 2×N seconds | Show nudge text below CTA ("अभी करें") |
| Card visible but no tap | Subtle background emphasis |

**Not allowed (violates A1 renderer + A8 server authority):**

| Forbidden response | Reason |
|---|---|
| Reorder cards | Server owns ordering |
| Add/remove CTAs | Server decides actions |
| Change card data or reason line | Server sends projection |
| Push notification | Separate system, not UI response |
| Sound or vibration | Accessibility concern on budget devices |

**Trigger source:** Client-side timer from card render timestamp. Not a server signal. Resets on any user interaction with the card.

---

### C12. Batch Threshold (EXECUTION)

Batch items are grouped execution. Display depends on count.

| Count | Behavior | Rationale |
|---|---|---|
| ≤6 items | Inline accordion expand | Multi-action speed. Expand → act → act → act. No navigation overhead. |
| >6 items | Drilldown list | Inline becomes unwieldy. Scroll within accordion is worse than a proper list. |

**Label behavior:** "देखें" on batch cards = inline expand (≤6), while "देखें" on individual cards = drilldown. Same label, different behavior. Acceptable because user intent differs: batch = "act on many quickly" vs individual = "understand before acting."

---

## 5. RULES

- IF an action requires structured input AND spec uses optimistic UI → REJECT (C1 violated — ACTION_SHEET must wait for server).
- IF a financial/irreversible action uses ACTION_SHEET instead of FULL_SCREEN → REJECT (C1 violated).
- IF a FULL_SCREEN flow is used but not all four conditions are met (financial/irreversible, confirmation needed, continuous context visibility, multi-step/cognitive load > 1) → REJECT (C1 violated — over-escalation).
- IF a DIRECT action shows a loading spinner instead of optimistic UI → FLAG (C1 — consider optimistic for budget Android + 3G).
- IF a deviation from primary action delays the primary action → REJECT (C1 bounded deviation violated).
- IF more than one block is expanded simultaneously in a drilldown → REJECT (C2 violated).
- IF a collapsible block lacks ▸/▾ chevron (12dp, text.hint) → REJECT (C2 violated).
- IF Layer 2 or Layer 3 content is expanded by default → REJECT (C2 violated).
- IF an entity has multiple cards across its lifecycle instead of one morphing card → REJECT (C3 violated).
- IF a card duplicates or restarts on state change → REJECT (C3 violated).
- IF a passive awareness card has a CTA → REJECT (C4 violated).
- IF a passive card's reason line uses passive voice or wrong subject → REJECT (C4 violated).
- IF a terminal-state card has no `dismiss_after_seconds` and lingers in feed → REJECT (C5 violated).
- IF a departing card shows "देखें ›" or drilldown link → REJECT (C5 violated).
- IF optimistic UI is used for an ACTION_SHEET tier action → REJECT (C6 violated).
- IF rollback leaves UI showing success while system shows failure → REJECT (C6 violated).
- IF post-action navigation does not trigger full server refresh → REJECT (C7 violated).
- IF post-action refresh updates some elements but leaves others stale (partial update) → REJECT (C7 violated).
- IF spec uses card fade/slide animations, per-item staggered removal, or partial list patching on post-action → REJECT (C7 violated).
- IF spec uses optimistic UI for list removal (local ₹ decrement without server confirmation) → REJECT (C7 violated).
- IF timing is implicit ("soon", "varies", "scheduled" without specifics) → REJECT (C8 violated).
- IF a tappable element uses a pattern unfamiliar to the target user (underlined text, plain text + chevron, stacked text links without borders) → REJECT (C9 violated).
- IF an interactive element requires interpretation rather than recognition → REJECT (C9 violated).
- IF an icon-only element has no text label and targets low-exploration users → FLAG (C9 — add text label).
- IF a type icon encodes the object instead of action/destination → REJECT (C10 violated).
- IF type icons lack distinct silhouettes at 16dp → REJECT (C10 violated).
- IF type icons use outline variant instead of filled → REJECT (C10 violated).
- IF inaction response reorders cards, adds/removes CTAs, changes card data, triggers push notification, or uses sound/vibration → REJECT (C11 violated — violates A1/A8).
- IF inaction response is triggered by a server signal instead of client-side timer → REJECT (C11 violated).
- IF batch with ≤6 items uses drilldown instead of inline accordion → FLAG (C12 — inline expand preferred for speed).
- IF batch with >6 items uses inline accordion instead of drilldown list → REJECT (C12 violated — scroll within accordion is worse than proper list).

---

## 6. OUTPUT

For each screen or interaction reviewed, produce:

- **Pattern applicability:** Which of C1–C12 apply to this screen and why.
- **Verdict per pattern:** PASS, FLAG, or REJECT.
- **Violations list:** Each violation cites the pattern ID (C1–C12), the specific sub-rule, and the exact element in the spec that violates it.
- **Flags list:** Non-blocking concerns where the pattern suggests a better approach but the current approach is not a hard violation.
- **Fix directive:** For each violation, state what must change (not how to design it).

---

## 7. FAIL CONDITIONS

- Force-applying a pattern to a screen where it doesn't match (e.g., applying C12 batch threshold to a single-item card).
- Using FULL_SCREEN tier when conditions are not met (over-escalation is a failure, not caution).
- Allowing optimistic UI for ACTION_SHEET actions because "it feels faster."
- Expanding multiple blocks in a drilldown because "user needs to see all problems."
- Duplicating cards across lifecycle states instead of morphing.
- Accepting implicit timing because "the server will fill it in later."
- Treating C11 inaction response as permission to reorder or modify server-owned data.
- Skipping affordance review because "the icon is obvious" — nothing is obvious to a low-exploration user without testing.

---

## 8. DOES NOT DO

- Does not define visual tokens or spacing (that is A5/A9 in Class A).
- Does not write copy or labels (that is [COPY_AGENT] and A2).
- Does not determine action visibility hierarchy (that is A10 in Class A).
- Does not define server API contracts or state models.
- Does not design screen layouts or information architecture (that is Class B).
- Does not override server authority — all patterns respect A1/A8 invariants.
- Does not apply to screens where no interaction occurs (pure display/read-only).

---

## 9. TRACEABILITY

| Pattern | Source | Applies to |
|---|---|---|
| C1 | UX Agent Skills v2.1, Action Complexity Tiers | EXECUTION modules |
| C2 | UX Agent Skills v2.1, Progressive Disclosure | DRILLDOWN surfaces |
| C3 | UX Agent Skills v2.1, Card Lifecycle | EXECUTION modules |
| C4 | UX Agent Skills v2.1, Passive Awareness | EXECUTION modules |
| C5 | UX Agent Skills v2.1, Temporal Display | EXECUTION modules |
| C6 | UX Agent Skills v2.1, Optimistic-first | EXECUTION modules |
| C7 | UX Agent Skills v2.1, Post-action Refresh | ALL modules |
| C8 | UX Agent Skills v2.1, Timing Explicitness | ALL modules |
| C9 | UX Agent Skills v2.1, Affordance Matching | ALL modules |
| C10 | UX Agent Skills v2.1, Type Icons | EXECUTION modules |
| C11 | UX Agent Skills v2.1, Inaction Response | EXECUTION modules |
| C12 | UX Agent Skills v2.1, Batch Threshold | EXECUTION modules |
