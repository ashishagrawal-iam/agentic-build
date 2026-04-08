# Class B — Surface Doctrine Skills

**If any skill here FAILs → spec has architectural issues. Fix ALL before proceeding to Class C.**

---

## Skill 14: Surface Classification Gate

**Purpose:** Every screen has exactly one surface type, one stated intent, and correct endpoint mapping.

**Trigger:** Before any layout work begins on any screen.

**Inputs:**
- Screen name and purpose

**Logic:**
```
// B1: Classify first
if screen.surface_type not in ["execution", "explore", "hybrid"]:
    FAIL("Screen '{screen.name}' has no surface classification — classify before designing")

// B1: Intent lock
if screen.intent == null OR screen.intent == "":
    FAIL("Screen '{screen.name}' has no stated intent — must state ONE intent before layout")

if screen.intent contains "AND" or describes multiple jobs:
    FAIL("Screen '{screen.name}' intent '{screen.intent}' has multiple jobs — one intent per screen")

// B1: Surface type validation
if screen.surface_type == "execution":
    forbidden = ["grouping", "filtering", "comparison", "analytics", "strategy_selection"]
    for each feature in forbidden:
        if screen.has(feature):
            FAIL("Execution surface '{screen.name}' has forbidden feature: {feature}")

// B1: Identifier search exception
if screen.surface_type == "execution" AND screen.has_search:
    if search.type != "identifier_lookup":
        FAIL("Search on execution surface '{screen.name}' is not identifier lookup — category/browse search = explore only")

// B1: Hybrid negative test
if screen.surface_type == "hybrid":
    hybrid_violations = ["compare_items", "choose_between_strategies", "interpret_ratios",
                        "read_explanation_before_deciding", "multi_step_selection_before_action"]
    for each violation in hybrid_violations:
        if screen.requires(violation):
            FAIL("Screen '{screen.name}' classified hybrid but requires '{violation}' — reclassify as explore")

// B8: Separate changing from stable
if screen.surface_type == "execution":
    for each data_element:
        if data_element.is_stable AND data_element.on_primary_surface:
            FAIL("Stable data '{data_element.name}' on execution surface — move to explore/secondary")

// B9: Endpoint ≠ screen
if screen.maps_1_to_1_to_api_endpoint:
    // Not necessarily wrong, but flag for review
    if multiple_endpoints_serve_same_user_intent:
        FAIL("Screen '{screen.name}' maps 1:1 to endpoint — consider combining per user intent (B9)")

// Ordering convention check (ecosystem expectation)
for each list_element on screen:
    if list_element.data_type in ["financial_ledger", "transaction_history", "withdrawal_history", "deposit_ledger"]:
        if list_element.ordering != "latest_first":
            FLAG("List '{list_element.name}' on '{screen.name}' is not latest-first — every Indian financial app (GPay, PhonePe, Paytm) uses latest-first. Server ordering likely wrong. FLAG as server-side issue.")
    // Note: FLAG not FAIL — client cannot override server (A8). But server should be informed.
```

**Output:** PASS / FAIL / FLAG + missing classification, multiple intents, forbidden features, wrong surface type, ordering convention violations.

**Failure handling:** Classify surface type. State one intent. Remove forbidden features from execution surfaces. Reclassify hybrid → explore if negative test triggers. Combine endpoints per user intent. For ordering FLAG: raise to backend team — client does not override, but convention should be latest-first.

---

## Skill 15: 2-Second Scan

**Purpose:** CSP can answer the screen's primary question within 2 seconds. Layout follows problem → fix → everything else.

**Trigger:** Every execution surface.

**Inputs:**
- Screen layout with all elements
- Screen's primary question

**Logic:**
```
// B2: 2-second test
primary_question = screen.intent
answer_element = screen.get_element_that_answers(primary_question)

if answer_element == null:
    FAIL("Screen '{screen.name}' has no element answering its primary question '{primary_question}'")

if answer_element.position != "above_fold":
    FAIL("Answer to '{primary_question}' is below fold on '{screen.name}' — must be visible immediately")

// B2: Inline failure signals
for each section_4_failure_signal:
    if failure_signal.location == "appendix" OR failure_signal.location == "separate_table":
        FAIL("Failure signal '{failure_signal.name}' is in appendix — must be inline with the screen it applies to")

// B3: Layout hierarchy
layout_order = screen.get_vertical_order()
expected = ["summary/magnitude", "action_cards", "links/navigation"]
if layout_order[0].type not in ["summary", "magnitude", "problem_statement"]:
    FAIL("Top of screen '{screen.name}' is not summary/problem — must follow: problem → fix → everything else")

elements_between_summary_and_first_card = screen.get_elements_between("summary", "first_actionable")
for each element in elements_between_summary_and_first_card:
    if element.type in ["link", "navigation", "informational_block"]:
        FAIL("'{element.name}' between summary and first card on '{screen.name}' — nothing between summary and first actionable item")
```

**Output:** PASS / FAIL + answer not visible, wrong layout order, elements between summary and cards, failure signals in appendix.

**Failure handling:** Move answer element above fold. Reorder: problem → fix → everything else. Remove elements between summary and first card. Move failure signals inline.

---

## Skill 16: Number Density Check

**Purpose:** Max 1-2 numbers on primary surface. Every number leads to action in one step.

**Trigger:** Every execution and decision surface. **NOT glance surfaces** (where each number is a separate self-contained answer — e.g., Assurance Strip's 4 chips).

**Inputs:**
- All visible numbers on primary surface
- Surface type (execution/decision/glance)

**Logic:**
```
// EXEMPTION: Glance surfaces where each number is a self-contained answer
if screen.surface_type == "glance" AND each_number.is_self_contained_answer:
    PASS  // 4 chips with 4 separate answers ≠ 4 competing numbers

// B4: Decision compression (execution/decision surfaces only)
numbers = screen.get_visible_numbers_on_primary()
if count(numbers) > 2:
    FAIL("Screen '{screen.name}' has {count} numbers on primary — max 2")

for each number in numbers:
    if NOT number.leads_to_action_in_one_step:
        FAIL("Number '{number.name}' doesn't lead to action in one step — user must synthesize → system failed")

// B4: Entry-point parity
for each action_available_in_multiple_contexts:
    if NOT same_component:
        FAIL("Action '{action.name}' — different component in different contexts. Must be identical CTA atom.")
    if NOT same_server_call:
        FAIL("Action '{action.name}' — different API call in different contexts. Must be same endpoint + payload.")
    if has_logic_duplication:
        FAIL("Action '{action.name}' — duplicated logic. Must be one handler, multiple triggers.")
```

**Output:** PASS / FAIL + number count, numbers not leading to action, parity violations.

**Failure handling:** Reduce to 1-2 numbers. Replace synthesis-requiring numbers with pre-computed answers. Fix entry-point parity: same component, same call, no duplication.

---

## Skill 17: Header Compliance

**Purpose:** One question per header. Correct header type per screen type.

**Trigger:** Every screen.

**Inputs:**
- Screen type, header content

**Logic:**
```
header_rules = {
    "home":   {"question": "Who am I?",           "shows": "CSP name + badge"},
    "module": {"question": "Where am I?",          "shows": "Section name + ⋮"},
    "flow":   {"question": "What am I doing?",     "shows": "‹ back + title"}
}

expected = header_rules[screen.type]
if screen.header.answers != expected.question:
    FAIL("Header on '{screen.name}' answers wrong question — should answer '{expected.question}'")

// Width discipline
if screen.header.element_count > 2:
    FAIL("Header on '{screen.name}' has {count} elements — max: 1 text + 1 action")

// ⋮ placement on module screens
if screen.type == "module":
    if screen.header.overflow_icon.position != "right_aligned":
        FAIL("⋮ not right-aligned on '{screen.name}'")
    if screen.header.overflow_icon.visual_weight > "24dp":
        FAIL("⋮ visual weight > 24dp — must not compete with content")
```

**Output:** PASS / FAIL + wrong header question, excess elements, ⋮ placement issues.

**Failure handling:** Match header to screen type. Limit to 2 elements. Right-align ⋮ with ≤24dp weight.

---

## Skill 18: Action Channel Validation

**Purpose:** Actions separated by impact (state-changing vs non-critical), not by initiator. Dynamic visibility enforced. Context binding verified.

**Trigger:** Every execution surface with overflow menu.

**Inputs:**
- All actions on screen (main flow + overflow)
- System state context

**Logic:**
```
// B6: Channel split validation
for each action in main_flow:
    if NOT action.changes_system_state AND NOT action.required_now:
        FAIL("Non-critical action '{action.name}' in main flow — move to overflow unless state requires it")

for each action in overflow:
    if action.changes_system_state AND action.required_now:
        FAIL("State-changing required action '{action.name}' in overflow — move to main flow")

// B6: Dynamic visibility
for each action:
    if action.visibility is static (always same tier regardless of state):
        if action.should_change_tier_based_on_state:
            FAIL("Action '{action.name}' has static visibility — should be dynamic based on state")
            FAIL("  State A (non-critical): overflow. State B (required): main flow.")

// B6: Context binding
for each action in overflow:
    if action.has_specific_state_context AND action.is_detached_from_context:
        FAIL("Action '{action.name}' — state exists in feed but action is in global menu. Bind action to context.")

// B6: Request classification
for each request_action:
    if request_action.classified_as_tier_1:
        if NOT request_action.required_for_progression:
            FAIL("Request '{request_action.name}' in Tier 1 but not required for progression — should be Tier 3 unless blocking")

// B6: One-line lock test
for each action:
    if action.changes_system_state_now AND action.in_overflow:
        FAIL("Lock violation: '{action.name}' changes system state now but is in overflow")
```

**Output:** PASS / FAIL + misplaced actions, static visibility, detached context, misclassified requests.

**Failure handling:** Move state-changing to main flow. Make visibility dynamic. Bind actions to context. Classify requests as Tier 3 unless blocking.

---

## Skill 19: Visual Weight Encoding

**Purpose:** Height, accent, tint encode decision-relevance. Inconsistency IS information.

**Trigger:** Every execution surface with multiple items.

**Inputs:**
- All items with their visual properties (height, accent, tint, content)

**Logic:**
```
// B7: Equal importance = equal weight
for each group of same-importance items:
    if visual_weights_differ:
        FAIL("Items in '{group.name}' have unequal visual weight — equal importance must have equal weight")

// B7: Accent = decision-relevance, not severity
for each item:
    if item.accent == "alert" AND item.requires_no_action:
        FAIL("Item '{item.name}' has alert accent but requires no action — accent must map to 'can you act?'")

// B7: Never normalize heights
if all_items_same_height AND items_have_different_urgency:
    FAIL("All items normalized to same height — tall = needs attention, short = fine. Inconsistency is information.")
```

**Output:** PASS / FAIL + weight mismatches, accent-severity confusion, normalized heights.

**Failure handling:** Equalize weight for same-importance items. Map accent to decision-relevance. Allow height variation for different urgency.

---

## Skill 20: Layout Direction Check

**Purpose:** Vertical-first layout. No horizontal complexity on constrained screens.

**Trigger:** Every execution surface.

**Inputs:**
- Layout structure

**Logic:**
```
// B10: Vertical-first
if screen.has_horizontal_layout AND screen.width <= 280:
    if horizontal_elements.count > 2:
        // EXCEPTION: Short numeric preset chips in flow screens (e.g., ₹1000, ₹2000, ₹5000)
        if all_horizontal_elements.are_numeric_chips AND each.label.length <= 6:
            if horizontal_elements.count <= 3:
                PASS  // max 3 short numeric chips per row is acceptable in flow screens
            else:
                FAIL("More than 3 numeric chips per row — split into 2 rows")
        else:
            FAIL("Horizontal layout with {count} elements on {screen.width}dp screen — use vertical stack")

    for each horizontal_element:
        if horizontal_element.hindi_text.length > 15:
            FAIL("Horizontal element '{horizontal_element.name}' has long Hindi text — truncation risk on 280dp. Use vertical.")
```

**Output:** PASS / FAIL + horizontal layout issues, truncation risks.

**Failure handling:** Stack vertically. Reserve horizontal for max 2 equal-width elements with short labels. Exception: max 3 short numeric chips (≤6 chars each) per row in flow screens.

---

## Skill 21: CTA Flow Completeness

**Purpose:** Every CTA has a complete lifecycle: entry → input → confirm → success → failure → exit.

**Trigger:** Every CTA on every screen.

**Inputs:**
- All CTAs and their flow definitions

**Logic:**
```
required_flow_steps = ["entry", "input_or_action", "confirmation", "success", "failure", "exit"]

for each cta:
    for each step in required_flow_steps:
        if cta.flow[step] == null:
            FAIL("CTA '{cta.name}' missing flow step: '{step}'")

    // Success and failure must have different screens/states
    if cta.flow.success == cta.flow.failure:
        FAIL("CTA '{cta.name}' — success and failure states are identical")

    // Exit must return to a defined screen
    if cta.flow.exit.destination == null:
        FAIL("CTA '{cta.name}' — exit destination undefined")
```

**Output:** PASS / FAIL + missing flow steps per CTA.

**Failure handling:** Complete all 6 flow steps for every CTA. Define distinct success/failure states. Define exit destination.

---

## Skill 22: Screen State Coverage

**Purpose:** Every screen defines all mandatory states. Only states that affect behavior are specified.

**Trigger:** Every screen.

**Inputs:**
- Screen state definitions

**Logic:**
```
mandatory_states = ["LOADED", "LOADING", "ERROR", "EMPTY"]
optional_states = ["OFFLINE", "ERROR_CACHE", "PERMISSION_VARIANT"]

for each mandatory in mandatory_states:
    if screen.states[mandatory] == null:
        FAIL("Screen '{screen.name}' missing mandatory state: '{mandatory}'")

// B16: Relevance over completeness
for each defined_state:
    if state_change_would_not_affect_user_behavior_on_this_screen:
        FAIL("State '{defined_state}' on '{screen.name}' doesn't affect behavior here — remove (B16)")

// Rendering pattern compliance (REF_RENDERING_PATTERNS)
if screen.states.LOADING.pattern != "shimmer_skeleton":
    FAIL("LOADING state on '{screen.name}' doesn't use shimmer skeleton — see REF_RENDERING_PATTERNS")

if screen.states.ERROR.has_no_retry_cta:
    FAIL("ERROR state on '{screen.name}' has no retry CTA — must show 'पुनः प्रयास'")

if screen.states.EMPTY.uses_emotional_language:
    FAIL("EMPTY state on '{screen.name}' uses emotional language — must be neutral, factual")
```

**Output:** PASS / FAIL + missing states, irrelevant states, rendering pattern violations.

**Failure handling:** Add all mandatory states. Remove states that don't affect behavior on THIS screen. Follow rendering patterns from REF.

---

## Skill 23: Navigation Completeness

**Purpose:** Every screen defines entry points, exit paths, and CTA destinations.

**Trigger:** Every screen.

**Inputs:**
- Navigation definitions

**Logic:**
```
if screen.entry_points == null OR count(screen.entry_points) == 0:
    FAIL("Screen '{screen.name}' has no defined entry points")

if screen.exit_paths == null:
    FAIL("Screen '{screen.name}' has no defined exit paths (where does ← go?)")

for each cta on screen:
    if cta.destination == null:
        FAIL("CTA '{cta.name}' on '{screen.name}' has no defined destination")
```

**Output:** PASS / FAIL + missing entry points, exit paths, CTA destinations.

**Failure handling:** Define all entry points, exit paths, and CTA destinations.

---

## Skill 24: Edge Case Coverage

**Purpose:** Every dynamic element handles zero, extreme, and max text scenarios.

**Trigger:** Every screen with dynamic content.

**Inputs:**
- All dynamic elements

**Logic:**
```
for each dynamic_element:
    if dynamic_element.zero_items_state == null:
        FAIL("Element '{dynamic_element.name}' — zero items not handled")
    if dynamic_element.extreme_count_state == null:
        FAIL("Element '{dynamic_element.name}' — extreme count not handled")
    if dynamic_element.max_text_length_state == null:
        FAIL("Element '{dynamic_element.name}' — max text length not handled")
```

**Output:** PASS / FAIL + missing edge case definitions.

**Failure handling:** Define zero, extreme, and max text states for every dynamic element.

---

## Skill 25: Expansion Loop

**Purpose:** Run B15 surface expansion until no CTA is unexpanded.

**Trigger:** After initial spec is complete, before lock.

**Inputs:**
- Complete screen spec with all CTAs and sections

**Logic:**
```
iteration = 0
loop:
    iteration += 1
    unexpanded_ctas = []
    missing_states = []

    for each screen:
        for each cta:
            if cta.flow is incomplete (Skill 21):
                unexpanded_ctas.append(cta)
        for each section:
            if section.screen_states incomplete (Skill 22):
                missing_states.append(section)

    if count(unexpanded_ctas) == 0 AND count(missing_states) == 0:
        PASS("Expansion loop complete after {iteration} iterations")
        break

    if iteration > 10:
        FAIL("Expansion loop exceeded 10 iterations — spec is diverging, simplify")
        break

    FAIL("Expansion loop iteration {iteration}: {count(unexpanded_ctas)} unexpanded CTAs, {count(missing_states)} missing states")
    // Fix and re-run
```

**Output:** PASS / FAIL + unexpanded CTAs and missing states per iteration.

**Failure handling:** Expand all CTAs. Add missing states. Re-run until clean. If >10 iterations, simplify the spec.

---

## Skill 26: Layout Density & Spacing

**Purpose:** Section spacing, CTA isolation, edge padding, and density control all within constraints.

**Trigger:** Every execution surface.

**Inputs:**
- Layout with spacing annotations

**Logic:**
```
// B17: Section spacing
for each pair of major_sections:
    if gap_between != "space.lg":
        FAIL("Gap between '{section_a}' and '{section_b}' is '{gap}' — must be space.lg")

for each pair of sub_elements_in_section:
    if gap_between != "space.md":
        FAIL("Gap between '{elem_a}' and '{elem_b}' within section is '{gap}' — must be space.md")

// B18: CTA isolation
for each cta:
    if gap_above_cta != "space.lg":
        FAIL("Gap above CTA '{cta.name}' is '{gap}' — must be space.lg")
    if gap_below_cta != "space.lg":
        FAIL("Gap below CTA '{cta.name}' is '{gap}' — must be space.lg")

// B19: Edge padding
if screen.top_padding != "space.lg":
    FAIL("Top padding is '{screen.top_padding}' — must be space.lg")
if screen.bottom_padding != "space.lg":
    FAIL("Bottom padding is '{screen.bottom_padding}' — must be space.lg")
if screen.horizontal_margin != "space.lg":
    FAIL("Horizontal margin is '{screen.horizontal_margin}' — must be space.lg")

// B20: Density control + viewport
if screen.surface_type == "execution":
    sections_above_fold = count(screen.sections_in_first_640dp)
    if sections_above_fold > 3:
        FAIL("Screen '{screen.name}' has {sections_above_fold} sections above fold — max 3")

    if screen.primary_cta.position == "below_fold":
        FAIL("Primary CTA on decision surface '{screen.name}' is below fold — too dense above")

    if screen.primary_action_not_visible_in_640dp:
        FAIL("First actionable item not visible in 640dp viewport — redesign")
```

**Output:** PASS / FAIL + spacing violations, CTA isolation issues, density/viewport violations.

**Failure handling:** Fix all spacing to token values. Isolate CTAs with space.lg. Set all edges to space.lg. Reduce above-fold density to max 3 sections.

---

## Skill 43: Input Constraint Enforcement

**Purpose:** If the system has constraints on an input (date windows, amount limits, enum values), the UI must enforce them — not allow free text where structured input exists.

**Trigger:** Every input field in every action flow.

**Inputs:**
- All input fields
- System constraints per field (from OS parameters, Surface Contract)

**Logic:**
```
for each input_field in action_flow:
    system_constraints = get_constraints(input_field)

    // Check: does UI enforce system constraints?
    if system_constraints.has_date_window:
        if input_field.type != "date_picker" OR input_field.picker_range != system_constraints.date_window:
            FAIL("Input '{input_field.name}' has date window constraint (P{param}) but uses free text — must use date picker with constrained range")

    if system_constraints.has_enum_values:
        if input_field.type != "radio" AND input_field.type != "selection_list":
            FAIL("Input '{input_field.name}' has enum constraint but allows free text — must use radio/selection")

    if system_constraints.has_amount_range:
        if NOT input_field.has_inline_validation:
            FAIL("Input '{input_field.name}' has amount constraints but no inline validation — must validate before submit")
        if input_field.allows_value_outside_range:
            FAIL("Input '{input_field.name}' allows values outside system range — must constrain")

    if system_constraints.has_different_day_rule:
        if NOT input_field.enforces_different_day:
            FAIL("Input '{input_field.name}' has different-day constraint but doesn't enforce — dates must be on different days")

    // Free text check
    if input_field.type == "free_text":
        if system_constraints exist for this field:
            FAIL("Free text input '{input_field.name}' where system constraints exist — must use structured input (picker, radio, selection)")

    // Keyboard check
    if input_field.expects_numeric_value:
        if input_field.keyboard != "numeric":
            FAIL("Numeric input '{input_field.name}' doesn't force numeric keyboard — must set inputType = numberDecimal")
```

**Output:** PASS / FAIL + unconstrained inputs where constraints exist, wrong input types, missing validation.

**Failure handling:** Replace free text with structured input (date picker, radio, selection list). Add inline validation for amounts. Force numeric keyboard for money. Match UI constraints to system constraints exactly.

---

## Skill 44: Flow Compression

**Purpose:** Every step in a flow must add a new decision or new information. Steps that add neither must be removed.

**Trigger:** Every multi-step flow (ACTION_SHEET, DRILLDOWN_REQUIRED, FULL_SCREEN).

**Inputs:**
- All steps in every flow
- What decision or information each step adds

**Logic:**
```
for each flow:
    steps = flow.get_all_steps()

    for each step in steps:
        // What does this step add?
        new_decision = step.adds_new_decision()    // CSP must choose something
        new_information = step.adds_new_information()  // CSP sees something they need before deciding

        if NOT new_decision AND NOT new_information:
            FAIL("Step '{step.name}' in flow '{flow.name}' adds no new decision or information — remove step")

        // Redundant confirmation screen check
        if step.type == "confirmation" AND step.only_repeats_previous_input:
            if flow.is_low_stakes:
                FAIL("Confirmation step in '{flow.name}' only repeats input — unnecessary for low-stakes action. Use ACTION_SHEET with inline confirm.")

        // Redundant cancel button check
        if step.has_cancel_button AND step.has_back_navigation:
            FAIL("Step '{step.name}' has both cancel CTA and back navigation — redundant. Back = cancel. Remove cancel CTA.")

    // Flow step count check
    if flow.mode == "ACTION_SHEET" AND count(steps) > 2:
        FLAG("ACTION_SHEET flow '{flow.name}' has {count} steps — ACTION_SHEET should be 1-2 steps max. Consider if mode is correct.")

    if flow.mode == "FULL_SCREEN" AND count(steps) > 4:
        FLAG("FULL_SCREEN flow '{flow.name}' has {count} steps — review if all steps add decisions")
```

**Output:** PASS / FAIL / FLAG + steps that add no decision/information, redundant confirmations, redundant cancel buttons, flows with excessive steps.

**Failure handling:** Remove steps that add nothing. Replace redundant confirmation screens with inline confirm (ACTION_SHEET). Remove cancel CTAs where back navigation exists. If ACTION_SHEET has >2 steps, question mode choice.

---
