# Class C — Interaction Skills

**If any skill here FAILs → spec has behavioral issues. Fix before lock.**

---

## Skill 27: Action Mode Assignment

**Purpose:** Every CTA has one locked execution mode. Mode declared by module spec. Correct failure behavior per mode. Interaction timing met. Visibility binding enforced.

**Trigger:** Every CTA on every execution surface.

**Inputs:**
- All CTAs with their declared modes
- Module spec CTA mode declarations

**Logic:**
```
valid_modes = ["DIRECT", "ACTION_SHEET", "DRILLDOWN_REQUIRED", "FULL_SCREEN"]

for each cta:
    // C1: Mode must be declared
    if cta.mode == null:
        FAIL("CTA '{cta.name}' has no declared mode — STOP. Module spec must declare mode.")

    if cta.mode not in valid_modes:
        FAIL("CTA '{cta.name}' mode '{cta.mode}' invalid — must be one of {valid_modes}")

    // C1: FULL_SCREEN for financial/irreversible
    if cta.is_financial OR cta.is_irreversible:
        if cta.mode == "ACTION_SHEET":
            FAIL("CTA '{cta.name}' is financial/irreversible but uses ACTION_SHEET — must use FULL_SCREEN")

    // C1: ACTION_SHEET = wait for server
    if cta.mode == "ACTION_SHEET":
        if cta.uses_optimistic_ui:
            FAIL("CTA '{cta.name}' is ACTION_SHEET but uses optimistic UI — ACTION_SHEET must wait for server")

    // C6: DIRECT = optimistic
    if cta.mode == "DIRECT":
        if NOT cta.uses_optimistic_ui:
            FAIL("CTA '{cta.name}' is DIRECT but not optimistic — DIRECT must be optimistic")

    // C1: Failure behavior per mode
    failure_rules = {
        "DIRECT":             "revert_to_pre_action + error_toast_2s",
        "ACTION_SHEET":       "sheet_stays_open + inline_error",
        "FULL_SCREEN":        "failure_screen + reassurance_line + return_cta",
        "DRILLDOWN_REQUIRED": "inline_error_inside_drilldown"
    }
    if cta.failure_behavior != failure_rules[cta.mode]:
        FAIL("CTA '{cta.name}' failure behavior doesn't match mode '{cta.mode}' — expected: {failure_rules[cta.mode]}")

// Interaction timing
for each interaction:
    if interaction.feedback_delay > 100ms:
        FAIL("Interaction '{interaction.name}' feedback > 100ms — must be < 100ms")
    if interaction.loading_without_spinner > 300ms:
        FAIL("Interaction '{interaction.name}' loading > 300ms without spinner — add spinner")

// Visibility binding
for each cta where A10 says "required now":
    if cta.mode adds unnecessary interaction depth:
        // Test: can this be fewer steps?
        if cta.can_be_completed_with_simpler_mode:
            FAIL("CTA '{cta.name}' is required now but mode '{cta.mode}' adds unnecessary depth — simplify")
        // Is current mode strictly necessary?
        if NOT cta.mode_is_system_required (proof, multi-input, continuous context):
            FAIL("CTA '{cta.name}' mode '{cta.mode}' not justified by system constraints — reduce interaction depth")
```

**Output:** PASS / FAIL + undeclared modes, wrong modes for financial actions, optimistic/wait violations, failure behavior mismatches, timing violations, unnecessary depth.

**Failure handling:** Declare mode in module spec. Use FULL_SCREEN for financial. ACTION_SHEET waits. DIRECT is optimistic. Match failure behavior to mode. Keep feedback <100ms. Simplify mode when depth is unnecessary.

---

## Skill 28: Disclosure Layer Check

**Purpose:** Drilldowns use 3-layer progressive disclosure. Only ONE block expanded.

**Trigger:** Every drilldown surface.

**Inputs:**
- Drilldown structure with all blocks

**Logic:**
```
// C2: Three layers
for each block in drilldown:
    if block.layer not in [1, 2, 3]:
        FAIL("Block '{block.name}' in drilldown '{drilldown.name}' has no layer assignment")

// C2: Only ONE expanded
expanded_count = count(blocks where default_state == "expanded")
if expanded_count == 0:
    FAIL("Drilldown '{drilldown.name}' has no expanded block — worst section must be expanded")
if expanded_count > 1:
    FAIL("Drilldown '{drilldown.name}' has {expanded_count} expanded blocks — max 1 (worst only)")

// Layer 1 = answer, Layer 2 = explanation, Layer 3 = reference
for each block:
    if block.layer == 1 AND block.content_type != "answer":
        FAIL("Layer 1 block '{block.name}' is not an answer — Layer 1 must be the answer")
    if block.layer == 3 AND block.default_state != "collapsed":
        FAIL("Layer 3 block '{block.name}' is not collapsed — Layer 3 is always collapsed")

// Chevrons
for each collapsible_block:
    if NOT block.has_chevron:
        FAIL("Collapsible block '{block.name}' missing ▸/▾ chevron (12dp, text.hint)")

// Structure per REF_RENDERING_PATTERNS §15
if drilldown.structure != "header → body → footer":
    FAIL("Drilldown '{drilldown.name}' doesn't follow header/body/footer structure")

// The trap check
if expanded_count > 1:
    FAIL("AP8 trap: expanding all degraded sections. CSP needs WORST one, not all.")
```

**Output:** PASS / FAIL + missing layers, multiple expanded, wrong layer content, missing chevrons.

**Failure handling:** Assign layers. Collapse to ONE expanded (worst). Layer 1 = answer. Add chevrons. Follow header/body/footer.

---

## Skill 29: Card Lifecycle Integrity

**Purpose:** One entity = one card. Cards morph, never restart. Passive states, time-limited display, backward transitions handled.

**Trigger:** Every execution surface with cards.

**Inputs:**
- All cards and their lifecycle definitions

**Logic:**
```
// C3: One entity = one card
for each entity:
    cards = entity.get_cards()
    if count(cards) > 1:
        FAIL("Entity '{entity.id}' has {count} cards — must be ONE card that morphs")

// C3: Fixed vs changing
for each card:
    if card.id_changes_between_states:
        FAIL("Card '{card.name}' ID changes between states — ID + locality must be fixed")
    if card.type_icon_changes_between_states:
        FAIL("Card '{card.name}' type icon changes — must be fixed")

// C3: Backward transitions
if card.lifecycle does not allow backward:
    FAIL("Card '{card.name}' lifecycle is forward-only — backward transitions must be valid (e.g., CUSTOMER_DENIED → ESCALATED)")

// C3: देखें exclusion on departing
for each card in terminal_or_departing_state:
    if card.has_drilldown_affordance:
        FAIL("Card '{card.name}' in departing state has 'देखें ›' — excluded on RESOLVED/RECLASSIFIED/PLATFORM_TAKEOVER")

// C3: Time-limited display
for each terminal_card:
    if terminal_card.auto_dismiss != true:
        FAIL("Terminal card '{terminal_card.name}' has no auto_dismiss — server must send auto_dismiss: true + dismiss_after_seconds: N")
    if terminal_card.has_cta OR terminal_card.is_tappable:
        FAIL("Terminal confirmation card '{terminal_card.name}' has CTA or is tappable — must be pure confirmation")

// C4: Passive card state
for each passive_card:
    if passive_card.has_cta:
        FAIL("Passive card '{passive_card.name}' has CTA — passive = zero CTA, card body tap only")
    if passive_card.reason_line.uses_passive_voice:
        FAIL("Passive card '{passive_card.name}' reason uses passive voice — use active voice with correct subject")
    if passive_card.sinks_to_bottom:
        FAIL("Passive card '{passive_card.name}' sinks to bottom — must stay in server order")

// C5: Temporal display
for each resolved_card:
    if resolved_card.display_duration > 5_seconds:
        FAIL("Resolved card '{resolved_card.name}' shows for > 5 seconds — 3-5 seconds then exit")
```

**Output:** PASS / FAIL + duplicate cards, changing IDs, missing backward transitions, departing cards with drilldown, missing auto_dismiss, passive cards with CTAs.

**Failure handling:** One card per entity. Fix IDs. Allow backward. Remove drilldown on departing. Add auto_dismiss. Remove CTAs from passive.

---

## Skill 30: Post-Action Refresh

**Purpose:** After action: full server refresh → atomic re-render. No partial updates. No stale numbers.

**Trigger:** Every action that changes state.

**Inputs:**
- All post-action behaviors defined in spec

**Logic:**
```
// C7: Full refresh
for each action:
    if action.post_success_behavior != "full_server_refresh":
        FAIL("Action '{action.name}' doesn't do full server refresh after success")

    if action.refreshes_partial_elements_only:
        FAIL("Action '{action.name}' does partial refresh — must refresh ALL dependent elements atomically")

// C7: In-flight indicator
if action.has_delay_between_success_and_refresh:
    if NOT action.shows_in_flight_indicator:
        FAIL("Action '{action.name}' has refresh delay but no in-flight indicator ('अपडेट हो रहा है')")

// C7: What NOT to do
for each action:
    if action.uses_optimistic_list_removal:
        FAIL("Action '{action.name}' uses optimistic list removal — no local ₹ decrement without server confirmation")
    if action.uses_card_fade_animation:
        FAIL("Action '{action.name}' uses card fade — no card fade/slide animations")
    if action.uses_partial_list_patching:
        FAIL("Action '{action.name}' uses partial list patching — no partial updates")
```

**Output:** PASS / FAIL + partial refreshes, missing in-flight indicators, prohibited animations.

**Failure handling:** Full server refresh after every action. Atomic re-render. Add in-flight indicator. Remove partial updates and animations.

---

## Skill 31: Timing Explicitness

**Purpose:** Never leave timing implicit. Every time reference must be specific.

**Trigger:** Every time-related element.

**Inputs:**
- All timing/scheduling/deadline elements

**Logic:**
```
implicit_timing = ["varies", "soon", "shortly", "scheduled", "expiring soon", "currently"]

for each timing_element:
    for each vague_term in implicit_timing:
        if timing_element.text.contains(vague_term):
            FAIL("Timing '{timing_element.text}' is vague — replace with specific time/date")

    // Must be specific
    if NOT timing_element.has_specific_date_or_time:
        FAIL("Timing element '{timing_element.name}' has no specific date/time")

    // Hindi date format (REF_RENDERING_PATTERNS §2)
    if timing_element.date_format not in ["day month_hindi", "relative"]:
        FAIL("Date '{timing_element.text}' not in Hindi format — use '7 अप्रैल' or 'कल'")
```

**Output:** PASS / FAIL + vague timing, missing specific dates, wrong date format.

**Failure handling:** Replace vague timing with specific dates/times. Use Hindi date format per REF_RENDERING_PATTERNS §2.

---

## Skill 32: Affordance Recognition

**Purpose:** Tappable elements look tappable per CSP's daily app vocabulary. Type icons encode action, not object. Passive glance elements have different rules than actionable elements.

**Trigger:** Every interactive element.

**Inputs:**
- All interactive elements with their visual treatment
- All type icons
- Surface type (execution/glance/drilldown)

**Logic:**
```
// C9: Tappable must look tappable
for each interactive_element:
    tappable_patterns = ["bordered_with_fill", "icon_plus_text", "bottom_sheet_item",
                        "colored_circle_with_label", "overflow_menu_dropdown"]
    non_tappable_patterns = ["underlined_text_no_bg",
                            "stacked_text_links_no_border"]

    // Plain text + chevron: non-tappable to this user UNLESS bordered + filled
    // Field test: Wallet v1.3 had plain text + chevron nav links. Consultant v3.0 redesigned
    // them as bordered (brand.tint bg + brand.stroke border). The plain pattern was wrong.
    if interactive_element.visual_pattern == "plain_text_with_chevron":
        if interactive_element.has_border AND interactive_element.has_bg_fill:
            PASS  // bordered + filled + chevron = tappable (e.g., brand.tint bg nav links)
        else:
            FAIL("Plain text + chevron '{interactive_element.name}' without border/fill — not tappable to this user. Add border + bg fill.")

    if interactive_element.visual_pattern in non_tappable_patterns:
        FAIL("Interactive element '{interactive_element.name}' uses non-tappable pattern — CSP won't tap it")

// TUNE 7: Flag tappable elements without visible tap affordance
for each tappable_element:
    if NOT tappable_element.has_visible_affordance (border, ›, fill, bg change):
        FLAG("Tappable element '{tappable_element.name}' has no visible tap affordance — low-exploration user may not discover. Add border, ›, or bg fill.")

// C10: Type icons
for each type_icon:
    if type_icon.encodes_object (e.g., router icon for router):
        FAIL("Icon '{type_icon.name}' encodes object — must encode action/destination")

    if type_icon.is_outlined:
        FAIL("Icon '{type_icon.name}' is outlined — use filled variant (outlined loses legibility at 16dp)")

    if NOT type_icon.has_distinct_silhouette_at_16dp:
        FAIL("Icon '{type_icon.name}' silhouette not distinct at 16dp")

// Icon-only prohibition
for each element with icon:
    // Passive glance elements: shape-distinct icons without text
    if element.surface_type == "glance" AND element.is_passive (no action):
        if element.icon.is_shape_distinct (✓/⚠/✗/↑ — distinct without color):
            FLAG("Passive icon '{element.name}' is shape-distinct but has no text label. Low-exploration user may not understand on first use. Consider adding text (ठीक/ध्यान/समस्या). Founder decides.")
        else:
            FAIL("Passive icon '{element.name}' not shape-distinct — add text label or use distinct shape")
    else:
        // Actionable elements: icon-only prohibited
        if element.has_icon AND NOT element.has_text_label:
            FAIL("Element '{element.name}' is icon-only — CSP is low-exploration. Every actionable icon must have text label.")

    // Exception: header ⋮ icon — allowed with short label (≤4 chars) per B5
    if element.is_header_overflow AND element.has_short_label:
        PASS
```

**Output:** PASS / FAIL / FLAG + non-tappable interactives, missing affordances, object-encoding icons, icon-only actionable elements.

**Failure handling:** Use tappable patterns (bordered+filled, icon+text). Plain text + chevron needs border + bg fill to be tappable. Add visible affordance to all tappable elements. Shape-distinct icons on passive glance → FLAG for founder decision. Text label required on all actionable icons.

---

## Skill 33: Inaction Response Boundary

**Purpose:** When CSP doesn't act within time budget, app provides client-side nudge within renderer bounds.

**Trigger:** Every execution surface where CSP can act.

**Inputs:**
- Screen's time budget (from §4)
- Inaction response definition

**Logic:**
```
// C11: Inaction response defined
for each execution_surface where cta.state == "enabled":
    if surface.inaction_response == null:
        FAIL("Surface '{surface.name}' has enabled CTA but no inaction response defined")

    // Nudge must be client-side only
    if surface.inaction_response.requires_server_call:
        FAIL("Inaction response on '{surface.name}' requires server call — must be client-side only")

    // Nudge must be within renderer bounds (no new UI patterns)
    if surface.inaction_response.creates_new_ui_element:
        FAIL("Inaction response on '{surface.name}' creates new UI element — use existing patterns (pulse CTA, nudge text)")
```

**Output:** PASS / FAIL + missing inaction responses, server-dependent nudges, new UI elements.

**Failure handling:** Define inaction response for every enabled-CTA surface. Keep client-side only. Use existing patterns.

---

## Skill 34: Batch Display Mode

**Purpose:** ≤6 items inline accordion. >6 items drilldown list.

**Trigger:** Every batch/grouped display.

**Inputs:**
- Batch elements with item counts

**Logic:**
```
// C12: Batch threshold
for each batch_element:
    if batch_element.item_count <= 6 AND batch_element.display_mode != "inline_accordion":
        FAIL("Batch '{batch_element.name}' has {batch_element.item_count} items (≤6) — must use inline accordion, not drilldown")

    if batch_element.item_count > 6 AND batch_element.display_mode != "drilldown_list":
        FAIL("Batch '{batch_element.name}' has {batch_element.item_count} items (>6) — must use drilldown list, not inline")

    // Scroll within accordion is worse than drilldown
    if batch_element.display_mode == "inline_accordion" AND batch_element.requires_scroll_within:
        FAIL("Batch '{batch_element.name}' requires scroll within accordion — switch to drilldown")
```

**Output:** PASS / FAIL + wrong display mode for batch size.

**Failure handling:** ≤6 → inline accordion. >6 → drilldown. No scroll within accordion.

---

## Skill 40: Consequence Visibility

**Purpose:** Before any state-changing action, CSP must know what will happen. Not just CAN they act — WHAT happens when they do.

**Trigger:** Every state-changing CTA (identified by SK12 Q1=YES).

**Inputs:**
- All state-changing CTAs
- Consequence information visible before tap

**Logic:**
```
for each state_changing_cta:
    // Check: is consequence visible BEFORE tap?
    consequence_info = screen.get_consequence_info_for(cta)

    if consequence_info == null:
        FAIL("CTA '{cta.name}' changes system state but consequence is not visible before tap — CSP doesn't know what will happen")

    // What "consequence visible" means:
    // - Financial: amount that will be deducted/transferred + destination
    // - Custody: what changes hands + what happens to charges
    // - Commitment: what CSP is agreeing to (scheduling = accepting job)
    // - Irreversible: explicit "this cannot be undone" or equivalent

    if cta.is_financial:
        if NOT screen.shows_amount_and_destination:
            FAIL("Financial CTA '{cta.name}' — amount and destination not visible before tap")

    if cta.is_custody_change:
        if NOT screen.shows_what_changes_hands:
            FAIL("Custody CTA '{cta.name}' — what changes hands not visible before tap")

    if cta.is_commitment:
        if NOT screen.shows_commitment_implication:
            FAIL("Commitment CTA '{cta.name}' — CSP doesn't know this is a commitment (e.g., scheduling = accepting job)")

    if cta.is_irreversible:
        if NOT screen.shows_irreversibility:
            FAIL("Irreversible CTA '{cta.name}' — no indication this cannot be undone")

    // Consequence must be visible, not discovered
    if consequence_info.requires_scroll_or_expand_to_see:
        FAIL("Consequence for '{cta.name}' requires scroll/expand to see — must be visible in same viewport as CTA")
```

**Output:** PASS / FAIL + CTAs without visible consequences, missing financial/custody/commitment/irreversibility info.

**Failure handling:** Add consequence information adjacent to CTA. Financial = show amount + destination. Custody = show what moves. Commitment = show what CSP is agreeing to. Irreversible = state explicitly. Consequence must be visible without scroll in same viewport as CTA.

---

## Skill 41: Contradiction Resolution

**Purpose:** When two true signals appear contradictory, the UI must explain the relationship — not hide either signal.

**Trigger:** Every screen where two signals could appear contradictory to the user.

**Inputs:**
- All visible signals (state badges, charges, status labels)
- System truth for each

**Logic:**
```
// Detect apparent contradictions
contradictions = [
    {"signal_a": "device_empty/idle",     "signal_b": "charge_running",     "explanation_needed": "charge runs BECAUSE device is idle"},
    {"signal_a": "withdrawal_paused",     "signal_b": "credits_accumulating", "explanation_needed": "credits continue but can't withdraw yet"},
    {"signal_a": "balance_positive",      "signal_b": "liability_present",    "explanation_needed": "liability will auto-deduct from future credits"},
    {"signal_a": "device_dispatched",     "signal_b": "charge_started",       "explanation_needed": "charge starts from dispatch, not installation"}
]

for each pair of signals on screen:
    if signals_appear_contradictory(signal_a, signal_b):
        if both_signals_are_system_truth:
            // A3 says "no contradiction" — but both are true
            // Resolution: explain, don't remove
            if NOT screen.has_explanation_connecting(signal_a, signal_b):
                FAIL("Signals '{signal_a}' and '{signal_b}' appear contradictory but both are true — add explanation connecting them. E.g., '{explanation}'")
        else:
            // One signal is wrong — standard A3 violation
            FAIL("Contradictory signals: '{signal_a}' vs '{signal_b}' — A3 violation. Fix the incorrect signal.")

// Explanation format
// Right: "खाली — ₹20/दिन लग रहा है क्योंकि इंस्टॉल नहीं हुआ"
// Wrong: "खाली" + "₹20/दिन" (no connection)
// Wrong: Hide "₹20/दिन" to avoid confusion
```

**Output:** PASS / FAIL + contradictory signal pairs without explanation.

**Failure handling:** Add explanation connecting the two signals. Use format: "[signal_a] — [signal_b] + [because/reason]." Never hide a true signal to avoid apparent contradiction. Never leave two contradictory-looking signals unexplained.

---

## Skill 42: Outcome Confirmation

**Purpose:** Success screen must state WHAT CHANGED, not just "done." CSP needs proof that the action had effect.

**Trigger:** Every success/completion screen after a state-changing action.

**Inputs:**
- All success/completion screens
- What system state changed because of the action

**Logic:**
```
for each success_screen:
    // Check: does success screen state what changed?
    if success_screen.only_shows_generic_confirmation:
        FAIL("Success screen for '{action.name}' shows generic 'done' — must state what changed")

    // What "outcome confirmation" means per action type:
    outcome_checks = {
        "withdrawal":    "amount transferred + to which bank + balance after",
        "return_device": "carry fee stopped + ₹/दिन savings stated",
        "transfer":      "amount moved + from where + to where + new balances",
        "scheduling":    "committed time + next step",
        "status_report": "what was reported + what happens next"
    }

    expected_outcome = outcome_checks[action.type]
    if NOT success_screen.shows(expected_outcome):
        FAIL("Success screen for '{action.name}' missing outcome: {expected_outcome}")

    // Must show consequence that resolved, not just action that completed
    // Right: "₹20/दिन बंद हो गया" (consequence resolved)
    // Wrong: "वापसी पूर्ण" (action completed — but what changed?)

    if success_screen.shows_action_completed BUT NOT consequence_resolved:
        FAIL("Success for '{action.name}' shows action but not resolved consequence — add what changed")
```

**Output:** PASS / FAIL + success screens without outcome information.

**Failure handling:** Add outcome to every success screen. Show what changed (₹ saved, charge stopped, balance updated), not just what was done (return complete, withdrawal processed). Consequence resolved > action completed.

---
