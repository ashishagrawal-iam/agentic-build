# Anti-Pattern Detector — Skill 39

**Always loaded. Run last. If any check FAILs → stop and redesign the flagged area.**

---

## Skill 39: Anti-Pattern Detector

**Purpose:** Catch 9 known design anti-patterns in a single pass before lock.

**Trigger:** After all other skills have run, before locking the spec.

**Inputs:**
- Complete screen spec
- All screens, sections, elements, actions, CTAs

**Logic:**
```
// ─── AP1: Designing from states instead of questions ───
for each screen:
    sections = screen.get_sections()
    if sections map 1:1 to system_states:
        FAIL("AP1: Screen '{screen.name}' has one section per system state — redesign from user questions")


// ─── AP2: Applying one module's doctrine to another ───
for each screen:
    if screen.surface_type was not explicitly classified (Skill 14):
        FAIL("AP2: Screen '{screen.name}' has no explicit surface classification — classify before designing")

    if screen.surface_type == "execution" AND screen.has_grouping_or_filtering:
        FAIL("AP2: Execution surface '{screen.name}' has grouping/filtering — forbidden on execution")

    if screen.surface_type == "explore" AND screen.has_execution_style_feed:
        FAIL("AP2: Explore surface '{screen.name}' uses execution-style task feed")


// ─── AP3: Summary bar as dashboard ───
for each execution_surface:
    number_count = count(visible_numbers in summary_area)
    if number_count >= 3:
        FAIL("AP3: Summary on '{screen.name}' has {number_count} numbers — max 2. This is a dashboard, not a summary.")


// ─── AP4: Links above action content ───
for each execution_surface:
    elements_between = get_elements_between(summary, first_actionable_item)
    for each element in elements_between:
        if element.type in ["link", "navigation"]:
            FAIL("AP4: Link '{element.name}' between summary and first card on '{screen.name}' — links always bottom")


// ─── AP5: Blocking action to preserve architecture ───
for each action:
    if action.problem_visible_on_screen_A AND action.cta_on_screen_B:
        if can_provide_contextual_access(action):
            FAIL("AP5: Action '{action.name}' — problem on '{screen_A}' but CTA on '{screen_B}'. Allow contextual access.")


// ─── AP6: False urgency on resolved items ───
for each element:
    if element.state in ["terminal", "resolved", "completed"]:
        if element.accent in ["alert", "negative", "red", "urgent"]:
            if element.requires_no_action:
                FAIL("AP6: '{element.name}' is terminal but has alert accent — accent maps to decision-relevance, not severity")


// ─── AP7: Showing data instead of answers ───
for each execution_surface:
    for each data_element:
        if data_element.type in ["ratio", "average", "distribution", "percentage"]:
            if data_element.requires_user_synthesis:
                FAIL("AP7: '{data_element.name}' shows data requiring synthesis — show the answer (e.g., '₹340/दिन कट रहा है')")


// ─── AP8: Over-engineering early ───
for each screen:
    advanced_controls = ["filter_dropdown", "sort_dropdown", "multi_select",
                        "advanced_search", "configuration_panel", "custom_date_range"]
    for each element on screen:
        if element.type in advanced_controls:
            FAIL("AP8: Advanced control '{element.type}' on '{screen.name}' — not appropriate for v1")

    if screen.surface_type == "drilldown":
        expanded = count(blocks where default_state == "expanded")
        if expanded > 1:
            FAIL("AP8: Drilldown '{screen.name}' has {expanded} expanded blocks — collapse to ONE")


// ─── AP9: Over-empathizing with the constrained agent ───
for each screen:
    comfort_features = ["sorting_options", "flexibility_toggles", "preference_settings",
                       "explanatory_tooltips_on_primary", "comfort_messages",
                       "lifestyle_choice_patterns", "congratulation_messages"]
    for each element on screen:
        if element.purpose in comfort_features:
            FAIL("AP9: '{element.name}' on '{screen.name}' is a comfort feature — CSP is constrained agent. Optimize execution speed, not comfort.")

    if screen.surface_type == "execution":
        for each text_element:
            if text_element.purpose == "explain_to_help_user_decide":
                FAIL("AP9: Explanatory text '{text_element.name}' on execution surface — system decides, UI makes it executable")

    // Celebration check
    for each success_message:
        if success_message.contains_celebration (बधाई, Congratulations, Great job):
            FAIL("AP9: Success message '{success_message.text}' celebrates — work completed is normal, not an achievement")
```

**Output:** PASS / FAIL + list of triggered anti-patterns with specific element and screen.

**Failure handling:**

| AP | Fix |
|---|---|
| AP1 | Restart from user questions, not system states |
| AP2 | Reclassify surface type (Skill 14), redesign |
| AP3 | Reduce to 1-2 numbers. Move rest to drilldown. |
| AP4 | Move links below first actionable item |
| AP5 | Add contextual CTA where problem is visible |
| AP6 | Change accent to neutral for terminal items |
| AP7 | Replace data with pre-computed answer |
| AP8 | Remove advanced controls. Collapse to ONE expanded. |
| AP9 | Remove comfort features. Remove explanatory text. Remove celebrations. |

---
