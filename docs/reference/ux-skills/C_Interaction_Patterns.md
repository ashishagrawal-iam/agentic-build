## Class C — Interaction Patterns

**Reusable tactics. Apply when the pattern matches. Don't force-apply.**

### C1. Action complexity tiers `EXECUTION`

| Action needs | Mode | Behavior |
|---|---|---|
| Nothing | DIRECT | One tap → instant. Optimistic UI. |
| Structured input (low stakes) | ACTION_SHEET | Tap → bottom sheet → confirm. **Wait for server. No exceptions.** |
| Full context before deciding | DRILLDOWN_REQUIRED | Tap → drilldown opens. CTA inside. |
| Financial / irreversible + multi-step | FULL_SCREEN | Tap → full screen flow. Confirmation required. |

Default escalation: DIRECT → ACTION_SHEET → DRILLDOWN_REQUIRED → FULL_SCREEN. Escalate only when required.

**Hard rule:** ACTION_SHEET = wait for server response. Show loading on CTA. Never optimistic UI for structured input. DIRECT = optimistic. No mixing.

**FULL_SCREEN — use when ALL conditions are true:**
- Financial or irreversible consequence
- Requires user confirmation
- Requires continuous context visibility (balance, limits)
- Multi-step or cognitive load > 1 input

**Never use ACTION_SHEET for high-stakes financial actions.** Withdrawal = FULL_SCREEN. Slot picker = ACTION_SHEET.

**Bounded deviations:** Deviations from the primary action are valid ONLY:
- AFTER the primary action is complete, OR
- As preparation that does not delay the primary action (e.g., call customer before dispatch — valid only if dispatch still happens within time constraint)

If a deviation delays the primary action → it is a failure, not a valid path.

### C2. Progressive disclosure `DRILLDOWN`

Three layers:

| Layer | Shows | Default state |
|---|---|---|
| Layer 1 | H1 + State for all sections | ONE worst expanded |
| Layer 2 | Metrics, thresholds, gaps | Collapsed (▸) |
| Layer 3 | Historical, reference | Always collapsed |

**Rules:** Only ONE block expanded. Layer 1 = answer. Layer 2 = explanation. Layer 3 = reference. ▸/▾ chevrons on every collapsible block (12dp, `text.hint`).

**The trap:** Expanding all degraded sections "for visibility." The CSP doesn't need to see every problem simultaneously — they need the WORST one and act on it. One expanded block focuses attention. Multiple scatter it.

### C3. Card lifecycle `EXECUTION`

One entity = one card throughout its lifecycle. Card morphs through states — forward and backward. Never restarts. Never duplicates.

| Fixed | Changes per state |
|---|---|
| ID + locality | CTA label |
| Type icon (🏠🔧📦₹⚠) | Reason line |
| Accent color (per module) | Timer state |

**Backward transitions valid:** CUSTOMER_DENIED → back to ESCALATED. Same card, same position, updated state.

### C4. Passive awareness `EXECUTION`

Not every card demands action. Some exist for awareness.

- Zero CTA. Card body tap = only interaction.
- Reason line: active voice with correct subject ("ग्राहक चुन रहा है", not "waiting")
- Passive ≠ invisible. Card exists so CSP knows the state.

### C5. Temporal display `EXECUTION`

Terminal states don't linger. Feed is for active work.

- Display duration: server-configured `dismiss_after_seconds` (typically 3-5s)
- No "देखें ›" on departing cards. No drilldown.
- Brief confirmation → exit.

### C6. Optimistic-first `EXECUTION`

For DIRECT actions on budget Android + 3G: show success immediately. Rollback + toast if server disagrees.

- **Not for ACTION_SHEET.** Wait for server on structured input.
- On rollback: revert card + toast with reason. Never leave UI showing success while system shows failure.

### C7. Post-action refresh `ALL`

After successful action: navigate back → full server refresh → atomic re-render of ALL dependent elements (cards, summary, aggregates, overflow count). No partial updates. No stale numbers.

**Correctness > motion.** If data is right, user trusts. If stale, user doubts.

**In-flight indicator:** Between success screen and refreshed data (300-600ms), show "अपडेट हो रहा है" text. Non-blocking. Disappears on data arrival.

**No-change guard:** If server data hasn't updated yet, show 2-second ephemeral "स्थिति अपडेट हो गई" message. No retry loops.

**What NOT to do:**
- No optimistic UI for list removal (local decrement of ₹ without server confirmation)
- No card fade/slide animations
- No per-item staggered removal in batch
- No partial list patching

### C8. Timing explicitness `ALL`

Never leave timing implicit.

| Wrong | Right |
|---|---|
| "Processing time varies" | "Withdrawals processed Mon & Thu. Next: Thursday." |
| "Scheduled" | "आज 3-5 PM" |
| "Expiring soon" | "3 दिन बाकी" |
| "Currently restricted" | "28 मार्च से" |

### C9. Affordance matching `ALL`

Tappable elements must look tappable per the user's daily app vocabulary (PhonePe, GPay, Paytm, JioMart patterns).

**What looks tappable to this user:**
- Bordered elements with background fill (chips, cards, tiles)
- Icon + text combinations (like GPay's action tiles)
- Bottom sheets with list items (like PhonePe's payment options)
- Colored icon circles with labels below (like JioMart category tiles)

**What does NOT look tappable:**
- Plain text with a trailing chevron (looks like static label)
- Underlined text without background (web hyperlink — unfamiliar on mobile)
- Text links stacked vertically without borders (looks like settings description)

**Recognition vs interpretation:** The user's flow must be: see → recognize → tap. NOT: see → read → interpret → decide → tap. If an element requires interpretation, it will not be used by this persona. When in doubt, add text label. Text > icon for low-exploration users.

### C10. Type icons `EXECUTION`

Encode action/destination, not object.

| Wrong | Right |
|---|---|
| Router icon for Install | 🏠 House (going to a home) |
| Router icon for NetBox | 📦 Box (device logistics) |

Distinct silhouettes at 16dp. Filled variant. Type-level, not state-level.

### C11. Inaction response `EXECUTION`

When CSP does not act within the time constraint specified in §4 behavioral assertions, the app MAY respond with client-side visual emphasis. This is NOT server-driven reordering — it is local visual nudging.

**Allowed (client-side, visual only):**

| Trigger | Response |
|---|---|
| No action within N seconds | Pulse or highlight CTA border |
| No action within 2×N seconds | Show nudge text below CTA ("अभी करें") |
| Card visible but no tap | Subtle background emphasis |

**Not allowed (violates A1 renderer + A8 server authority):**

| Forbidden | Why |
|---|---|
| Reorder cards | Server owns ordering |
| Add/remove CTAs | Server decides actions |
| Change card data or reason line | Server sends projection |
| Push notification | Separate system, not UI response |
| Sound or vibration | Accessibility concern on budget devices |

**Trigger source:** Client-side timer from card render timestamp. Not a server signal. Resets on any user interaction with the card.

### C12. Batch threshold `EXECUTION`

Batch items are grouped execution. Display depends on count:

| Count | Display | Why |
|---|---|---|
| ≤6 items | Inline accordion expand | Multi-action speed. Expand → act → act → act. No navigation overhead. |
| >6 items | Drilldown list | Inline becomes unwieldy. Scroll within accordion is worse than a proper list. |

"देखें" on batch cards = inline expand (≤6), while "देखें" on individual cards = drilldown. Same label, different behavior. Acceptable because user intent differs: batch = "act on many quickly" vs individual = "understand before acting."

---
