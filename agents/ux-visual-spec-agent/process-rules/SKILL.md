# Class D — Process Skills

**If any skill here FAILs → process failure. Fix before lock.**

---

## Skill 35: Design Starting Point

**Purpose:** Ensure design starts from user questions, not system states. Scale assessed before layout.

**Trigger:** Before any screen layout work begins.

**Inputs:**
- Design starting point documentation
- Scale assessment

**Logic:**
```
// D1 + D2: Started from user, not system
starting_point = design.documented_starting_point

if starting_point.type == "system_states":
    FAIL("Design starts from system states — must start from user questions")

if starting_point.type == "api_fields":
    FAIL("Design starts from API fields — must start from user questions")

expected_steps = [
    "what_user_actually_says",     // Step 1: their language
    "what_information_answers",     // Step 2: what they need
    "which_system_fields_provide",  // Step 3: data mapping
    "how_screen_renders_fields"     // Step 4: layout
]

for each step in expected_steps:
    if step not documented:
        FAIL("Design missing step: '{step}'")

if steps are out of order:
    FAIL("Design steps out of order — must go user → information → system → render")

// D1: Constrained agent frame
if design.treats_csp_as_free_choice_user:
    FAIL("Design treats CSP as free-choice user — CSP is a constrained agent. System decides, CSP executes.")

// D2: Scale assessment
if scale_assessment == null:
    FAIL("No scale assessment — must answer: upper bound, typical count, growth trajectory")

scale = scale_assessment
if scale.upper_bound == null: FAIL("Scale missing upper bound")
if scale.typical_count == null: FAIL("Scale missing typical count")
if scale.growth_trajectory == null: FAIL("Scale missing growth trajectory")

// Design for extreme, not typical
if design.targets_typical AND NOT design.targets_extreme:
    FAIL("Design targets typical count — must design for extreme")

// Scale → pattern mapping
if scale.upper_bound < 20 AND display_pattern != "flat_list":
    FAIL("< 20 items should use flat list")
if scale.upper_bound >= 20 AND scale.upper_bound <= 100 AND display_pattern != "capped_window_with_overflow":
    FAIL("20-100 items should use capped window + overflow")
if scale.upper_bound > 100 AND NOT (has_execution_surface AND has_explore_surface):
    FAIL("100+ items need separate execution (capped) + explore surfaces")
```

**Output:** PASS / FAIL + missing steps, wrong order, scale violations, constrained-agent violations.

**Failure handling:** Start from user questions. Document all 4 steps. Complete scale assessment. Design for extreme. Match pattern to scale.

---

## Skill 36: Element Necessity Test

**Purpose:** Run removal/addition test on every element before locking. (D4)

**Trigger:** Before locking any screen spec.

**Inputs:**
- All elements on screen with their contribution to user's next correct action

**Logic:**
```
// Removal test
for each element on screen:
    impact = assess_removal_impact(element)
    if impact.reduces_correctness_of_next_action == false:
        FAIL("Element '{element.name}' can be removed — does not reduce action correctness")

// Addition test
potential_missing = [
    "money_state_visibility",
    "timing_information",
    "blocked_reason_with_timing",
    "state_clarity_indicator"
]

for each potential in potential_missing:
    if absence_creates_uncertainty_about(potential):
        FAIL("Missing element for '{potential}' — creates uncertainty, must add")

// D3: Consultant feedback evaluation
if consultant_recommended_removal:
    if element_answers_core_user_question:
        FAIL("Consultant says remove '{element.name}' but it answers a core user question — defend with scenario")
    else:
        PASS("Consultant removal of '{element.name}' is valid — element doesn't answer core question")

if consultant_recommended_addition:
    if addition_changes_surface_type:
        FAIL("Consultant addition '{element.name}' changes surface type — reject")
    if addition_violates_locked_invariant:
        FAIL("Consultant addition '{element.name}' violates invariant — reject")
```

**Output:** PASS / FAIL + removable elements, missing elements, consultant feedback evaluation.

**Failure handling:** Remove elements that don't affect action. Add elements whose absence creates uncertainty. Evaluate consultant feedback per D3 rules.

---

## Skill 37: Input Hierarchy Compliance

**Purpose:** Design follows strict input priority. Every change from locked spec cites forcing condition. Conflict verification categories applied. (D5 + D6)

**Trigger:** When designing a screen with a prior locked Visual Spec.

**Inputs:**
- Last locked Visual Spec (if exists)
- Surface Contract §4 and §1
- Current design spec
- Change log

**Logic:**
```
// D5: Locked spec as baseline
if locked_spec_exists:
    if design.baseline != locked_spec:
        FAIL("Design does not use locked spec as baseline — D5 violation")

    // Every change cites forcing condition
    changes = diff(locked_spec, current_design)
    for each change:
        if change.citation == null:
            FAIL("Change '{change.description}' has no forcing citation — must cite §4 or §1")

        if change.citation.source not in ["SC_section_4", "SC_section_1"]:
            FAIL("Change '{change.description}' cites '{change.citation.source}' — only §4 or §1 can force changes")

        // D5: Conflict verification categories
        valid_categories = ["no_conflict", "extends", "tightens", "clarifies", "replaces"]
        if change.category not in valid_categories:
            FAIL("Change '{change.description}' has no conflict category — must be one of: {valid_categories}")

        if change.category == "replaces" AND change.forcing_condition == null:
            FAIL("Change '{change.description}' replaces locked spec content but has no §4 forcing condition — locked spec wins")

    // Greenfield detection
    if count(changes) > threshold_for_redesign:
        if NOT founder_authorized:
            FAIL("Too many changes — greenfield redesign without authorization")

// D6: Priority order
// 1. Last locked Visual Spec
// 2. Surface Contract §4
// 3. Surface Contract §1
// 4. UX Skills
// 5. Brand + Tokens

if lower_priority_input overrides higher_priority_input:
    FAIL("Priority violation: '{lower_input}' overrides '{higher_input}'")

// New field visibility test
if SC_section_1 adds new_field:
    if new_field.appears_on_screen AND NOT needed_for_behavior_or_intent:
        FAIL("New field '{new_field}' from §1 on screen but not needed for behavior/intent — do not show")
```

**Output:** PASS / FAIL + uncited changes, missing categories, priority violations, unnecessary fields.

**Failure handling:** Cite every change. Assign conflict category. Revert uncited changes. Respect priority. Remove unnecessary fields.

---

## Skill 38: Behavioral Walkthrough

**Purpose:** Simulate user walkthrough against §4 assertions. Verify user can act within time budget without hesitation. Prototype every element. (D7 + D8)

**Trigger:** After spec is created, before lock.

**Inputs:**
- Final screen spec
- §4 behavioral assertions
- All execution surfaces

**Logic:**
```
// D8: Behavioral validation
for each execution_surface:
    expected_action = surface.section_4.expected_action
    time_budget = surface.section_4.time_budget
    failure_signals = surface.section_4.failure_signals

    simulation = simulate_user_walkthrough(surface)

    // Check 1: User finds correct CTA
    if simulation.time_to_find_cta > time_budget:
        FAIL("'{surface.name}': CTA found in {simulation.time} — budget is {time_budget}")
        FAIL("  Hesitation caused by: '{simulation.hesitation_element}'")

    if simulation.requires_scrolling:
        FAIL("'{surface.name}': CTA requires scrolling")

    if simulation.requires_reading_to_understand:
        FAIL("'{surface.name}': user must read/interpret before acting")

    // Check 2: State comprehension
    if simulation.state_comprehension_time > 2_seconds:
        FAIL("'{surface.name}': state comprehension > 2s")

    // Check 3: Blocked state clarity
    if surface.has_blocked_state:
        if simulation.user_taps_disabled_cta_repeatedly:
            FAIL("'{surface.name}': blocked reason not clear")

    // Check 4: Number trust
    if simulation.user_would_call_ops_to_verify:
        FAIL("'{surface.name}': numbers not trusted — user would call ops")

// D7: Prototype walkthrough
for each element on each surface:
    questions = {
        "what_is_this": element.answer,
        "why_is_it_here": element.answer,
        "what_happens_on_tap": element.answer
    }
    for each question, answer in questions:
        if answer == null:
            FAIL("Element '{element.name}': can't answer '{question}'")
        if answer.starts_with("well, it depends"):
            FAIL("Element '{element.name}': answer to '{question}' is conditional — simplify")
```

**Output:** PASS / FAIL + surfaces failing walkthrough, specific hesitation points, conditional elements.

**Failure handling:** Fix hesitation-causing elements. Re-simulate. Simplify conditional elements. Do not lock until all execution surfaces pass.

---
