# Class A — Hard Invariant Skills

**If any skill here FAILs → STOP. Spec is broken. Fix before continuing.**

---

## Skill 1: Server Data Fidelity

**Purpose:** Ensure app renders server-sent data only. No client-side derivation, computation, sorting, or visibility decisions.

**Trigger:** Every screen, every element.

**Inputs:**
- All data fields on screen
- All display values (₹, dates, lists, states)

**Logic:**
```
for each data_field on screen:
    // A1: Renderer principle
    if field.value is derived_from_other_fields:
        FAIL("Field '{field.name}' derived client-side — server must send this value")

    if field.value is computed (rates × units, balance arithmetic):
        FAIL("Field '{field.name}' computed client-side — server must send display value")

    if field.list is sorted_or_filtered_by_client:
        FAIL("List '{field.name}' sorted/filtered by client — server must send in order")

    if field.visibility is decided_by_client_logic:
        FAIL("Field '{field.name}' visibility decided by client — server must send show/hide flag")

    // A1: Fallback hierarchy
    if field.missing_data_shows == "₹0":
        FAIL("Missing data shows ₹0 — must show '—'")
    if field.missing_data_shows == "blank" OR field.missing_data_shows == "hidden":
        FAIL("Missing data is blank or hidden — must show '—'")

    // A1: Money surface stale data
    if screen.tags contains "MONEY":
        if screen.data_state == "stale" AND field.is_CTA AND field.is_enabled:
            FAIL("Money CTA '{field.name}' enabled on stale data — disable on money surfaces")

// A8: Server authority
for each ordering_decision on screen:
    if ordering.owner == "client":
        FAIL("Ordering '{ordering.context}' decided by client — server owns ordering")

for each visibility_decision on screen:
    if visibility.owner == "client":
        FAIL("Visibility '{visibility.context}' decided by client — server owns visibility")

// A1: Acceptable client computation
// ONLY: display math (overflow = total - cap). Flag anything else.
```

**Output:** PASS / FAIL + list of client-side derivations, computations, ordering, and visibility violations.

**Failure handling:** Move all computation to server. Replace derived fields with server-sent values. Replace blank/₹0/hidden with "—". Disable money CTAs on stale data.

---

## Skill 2: Label Reality Check

**Purpose:** Every label must be understood by the CSP without explanation. No system abstractions exposed.

**Trigger:** Every label, badge, reason, title on screen.

**Inputs:**
- All visible text strings
- Target user profile (REF_USER_CONTEXT.md)

**Logic:**
```
for each label on screen:
    // A2: Say it out loud test
    if label matches system_enum_pattern (UPPERCASE_UNDERSCORE, camelCase internal name):
        FAIL("Label '{label.text}' exposes system enum — translate to user language")

    // "Annu Bhaiya nods" test
    if label.hindi uses literary_register (e.g., "प्रत्याहार", "अवरोध", "स्थानांतरण"):
        FAIL("Label '{label.text}' uses literary Hindi — use spoken register")

    if label.would_cause_user_to_ask_matlab:
        FAIL("Label '{label.text}' fails Annu Bhaiya test — user would ask 'मतलब?'")

    // Labels describe structure (what IS), not perception (how it FEELS)
    if label.uses_emotional_framing:
        FAIL("Label '{label.text}' uses emotional framing — describe structure, not perception")
```

**Output:** PASS / FAIL + list of labels failing reality check with proposed alternatives.

**Failure handling:** Replace system enums with user-language labels. Replace literary Hindi with spoken register. Replace emotional framing with structural description.

---

## Skill 3: Copy Structure Validation

**Purpose:** Every label follows the correct structural pattern for its context.

**Trigger:** Every label, CTA, badge, banner, field label, blocked reason.

**Inputs:**
- All visible text elements with their context type

**Logic:**
```
patterns = {
    "state_badge":    "[state] only",
    "banner":         "[state] + [effect]",
    "cta_button":     "[verb] + करें",
    "summary":        "[magnitude] only",
    "field_label":    "[what this number is]",
    "blocked_reason": "[fact] + [timing if available]"
}

for each text_element:
    expected_pattern = patterns[text_element.context]
    if text_element does not follow expected_pattern:
        FAIL("'{text_element.text}' in context '{text_element.context}' — expected pattern: {expected_pattern}")

    // CTA grammar check
    if text_element.context == "cta_button":
        if NOT text_element.hindi.ends_with("करें"):
            FAIL("CTA '{text_element.text}' doesn't end with 'करें' — all CTAs must follow [verb]+करें")
```

**Output:** PASS / FAIL + pattern mismatches.

**Failure handling:** Rewrite labels to match context pattern. All CTAs must end with करें.

---

## Skill 4: Tone Consistency

**Purpose:** Same register across modules. No mixed abstraction. No advisory/emotional language.

**Trigger:** All labels across all screens in the spec.

**Inputs:**
- All label keys and Hindi strings across all screens

**Logic:**
```
// Cross-module register check
for each pair of labels in same list context (e.g., ledger entry types):
    if label_A.register != label_B.register:
        FAIL("Mixed register: '{label_A.text}' ({label_A.register}) vs '{label_B.text}' ({label_B.register})")

// CTA grammar uniformity
for each cta_label:
    if NOT cta_label.follows_verb_kare_pattern:
        FAIL("CTA '{cta_label.text}' breaks [verb]+करें uniformity")

// Forbidden words
forbidden = ["कृपया", "ध्यान दें", "बधाई", "जल्दी करें", "Oops", "Uh oh", "आपका", "आपकी"]
for each label:
    for each word in forbidden:
        if label.contains(word):
            FAIL("Label '{label.text}' contains forbidden word '{word}'")

// English terms check
english_allowed = ["NetBox", "UPI", "OTP", "Recharge", "Network", "Online", "Offline"]
for each english_word in labels:
    if english_word not in english_allowed:
        FAIL("English word '{english_word}' used — not in CSP daily vocabulary. Use Hindi equivalent.")

// No advisory language
for each label:
    if label.gives_advice OR label.creates_urgency OR label.celebrates:
        FAIL("Label '{label.text}' is advisory/emotional — show state + consequence, don't advise")
```

**Output:** PASS / FAIL + register mismatches, forbidden words, unauthorized English, advisory language.

**Failure handling:** Unify register within same-context labels. Remove forbidden words. Replace unauthorized English with Hindi. Remove advisory/emotional framing.

---

## Skill 5: Signal Coherence

**Purpose:** All visual signals in one unit point the same direction. No color-only information.

**Trigger:** Every visual unit (card, badge, banner, CTA).

**Inputs:**
- All visual elements with their signals (color, icon, text, position)

**Logic:**
```
for each visual_unit:
    signals = visual_unit.get_all_signals()  // color, icon, text, position

    // A3: All signals same direction
    directions = [signal.meaning for signal in signals]
    if conflicting_meanings(directions):
        FAIL("Visual unit '{visual_unit.name}': signals conflict — {directions}")

    // A3: Color-only prohibition
    for each signal in signals:
        if signal.type == "color" AND signal.has_no_text_or_shape_backup:
            FAIL("Signal on '{visual_unit.name}' uses color only — add text/shape. Credit = '+' prefix + state.positive. Debit = '-' prefix + state.negative.")

    // Timer + escalation stacking contrast
    if visual_unit.has_timer AND visual_unit.has_escalation:
        if visual_unit.bg == "bg.overdue" AND visual_unit.text_color != "state.negative":
            FAIL("Timer overdue + escalation on '{visual_unit.name}' — text must switch to state.negative for contrast")

// A3 Extension: Homonym check (one label, two meanings)
for each label in module:
    contexts_using_label = get_all_contexts_where_label_appears()
    if count(distinct_meanings(contexts_using_label)) > 1:
        FAIL("Label '{label.text}' has {count} different meanings within module — e.g., 'शेड्यूल' for both 'proposed times' and 'deadline countdown'. One word must have one meaning.")

// A3 Extension: Cross-surface behavioral consistency
for each data_type used on multiple surfaces (e.g., ledger entries, device lists):
    surfaces = get_surfaces_showing(data_type)
    for each pair of surfaces:
        if surface_a.ordering != surface_b.ordering:
            FAIL("'{data_type}' ordered differently on '{surface_a}' vs '{surface_b}' — same data type must use same ordering")
        if surface_a.interaction_pattern != surface_b.interaction_pattern:
            FAIL("'{data_type}' uses different interaction on '{surface_a}' vs '{surface_b}' — same card/row type must behave the same")
```

**Output:** PASS / FAIL + conflicting signals, color-only violations, contrast failures, homonyms, cross-surface inconsistencies.

**Failure handling:** Align all signals in one direction. Add text/shape backup for every color signal. Fix timer+escalation contrast per REF_RENDERING_PATTERNS §14. Rename homonyms (one word = one meaning). Unify ordering and interaction across surfaces for same data type.

---

## Skill 6: Financial Display Integrity

**Purpose:** Backend owns all financial values. Frontend never computes or hides money state.

**Trigger:** Every MONEY-tagged screen.

**Inputs:**
- All ₹ values on screen
- All financial states (balance, eligibility, settlement, liability)

**Logic:**
```
for each money_value on screen:
    if money_value.is_client_computed:
        FAIL("₹ value '{money_value.name}' computed client-side — server must send")

    if money_value.is_eligibility AND computed_locally:
        FAIL("Eligibility '{money_value.name}' derived locally — server computes all gates")

// Never hide money state
for each money_state in [held, locked, deducted, delayed, reserved, liability]:
    if money_state.exists AND NOT money_state.visible:
        FAIL("Money state '{money_state.name}' exists but not visible — must show explicitly")

// Primary surface: show certainty
for each primary_money_surface:
    if shows_provisional_amounts_without_badge:
        FAIL("Provisional amount shown without badge — must indicate provisional vs committed")
```

**Output:** PASS / FAIL + client-computed money, hidden money states, missing certainty indicators.

**Failure handling:** Move all ₹ computation to server. Make all money states visible. Add provisional/committed badges.

---

## Skill 7: Token Compliance

**Purpose:** Zero hardcoded values. Every visual value uses tokens from Home v2.3 §1.

**Trigger:** Every element on every screen.

**Inputs:**
- All spacing, color, typography, radius values in spec

**Logic:**
```
token_file = "Home_v2.3_Section_1"
valid_tokens = load(token_file)

for each visual_value in spec:
    if visual_value is hardcoded (raw dp, hex color, raw sp):
        FAIL("Hardcoded value '{visual_value}' — must use token from {token_file}")

    if visual_value not in valid_tokens:
        FAIL("Token '{visual_value}' not in token file — flag, don't invent")

// No token tables in module specs
if spec contains token_definition_table:
    FAIL("Module spec defines its own tokens — reference Home v2.3 §1 only")

// Every Hindi string is a [COPY_AGENT] key
for each hindi_string in spec:
    if NOT hindi_string.is_copy_agent_placeholder:
        FAIL("Hindi string '{hindi_string}' is not a [COPY_AGENT] key — must be placeholder")
```

**Output:** PASS / FAIL + hardcoded values, unauthorized tokens, inline Hindi strings.

**Failure handling:** Replace hardcoded values with tokens. Flag missing tokens for founder (don't invent). Replace Hindi strings with [COPY_AGENT:key] placeholders.

---

## Skill 8: Blocked Action Reason

**Purpose:** If a user cannot perform an action, the reason AND timing must be explicitly shown.

**Trigger:** Every disabled CTA, every absent CTA, every blocked state.

**Inputs:**
- All CTAs and their states (enabled, disabled, absent)
- All blocked reasons

**Logic:**
```
for each cta on screen:
    if cta.state == "disabled":
        if cta.blocked_reason == null OR cta.blocked_reason == "":
            // EXCEPTION: Banner dedup — if state banner visible with [state]+[effect], reason line not required
            if screen.has_state_banner AND banner.shows_state_and_effect:
                PASS  // banner already communicates why CTA is disabled
            else:
                FAIL("Disabled CTA '{cta.name}' has no blocked reason — must show why")

        if cta.blocked_reason.has_timing == false:
            if timing_is_available_from_server:
                FAIL("Blocked reason '{cta.blocked_reason}' missing timing — add when it resolves")

    // Absent CTAs in passive states must have clear state indicator
    if cta.state == "absent" AND screen.wallet_state in ["HOLD", "FROZEN"]:
        if state_banner_not_visible:
            FAIL("CTA absent due to {screen.wallet_state} but no state banner visible — add banner")
```

**Output:** PASS / FAIL + CTAs without reasons, missing timing, absent CTAs without state explanation.

**Failure handling:** Add blocked reason below every disabled CTA. Add timing when available. Add state banner when CTA is absent.

---

## Skill 9: Exception Path Isolation

**Purpose:** Exception paths never appear on execution surfaces. Accessible only through drilldowns.

**Trigger:** Every execution surface.

**Inputs:**
- All actions/links on execution surfaces
- Exception paths (dispute, appeal, escalate, "I can't do this")

**Logic:**
```
for each execution_surface:
    for each element:
        if element.is_exception_path:
            FAIL("Exception path '{element.name}' on execution surface '{screen.name}' — move to drilldown")

// Exception link styling in drilldowns
for each drilldown:
    exception_links = drilldown.get_exception_links()
    if count(exception_links) > 1:
        FAIL("Drilldown '{drilldown.name}' has {count} exception links — max 1")

    for each link in exception_links:
        if link.style != "brand.primary, type.bodySmall (12sp/400)":
            FAIL("Exception link '{link.name}' wrong style — must be brand.primary, 12sp/400")
        if link.position_below_primary_cta < "space.lg":
            FAIL("Exception link '{link.name}' too close to primary CTA — must be ≥space.lg below")
```

**Output:** PASS / FAIL + exception paths on execution surfaces, styling violations in drilldowns.

**Failure handling:** Move exception paths to drilldowns. Fix styling. Limit to 1 per drilldown.

---

## Skill 10: Spacing Token Enforcement

**Purpose:** All spacing explicitly defined using token names. No implicit gaps. No raw dp values.

**Trigger:** Every wireframe, every gap annotation.

**Inputs:**
- All gap/spacing annotations in spec

**Logic:**
```
valid_spacing_tokens = ["space.sm", "space.md", "space.lg", "space.xl"]

for each gap_annotation in spec:
    if gap_annotation is null OR gap_annotation == "":
        FAIL("Gap between '{element_above}' and '{element_below}' has no annotation — must specify token")

    if gap_annotation contains raw_dp_value (e.g., "16dp", "12dp", "8dp"):
        FAIL("Gap annotation uses raw dp '{gap_annotation}' — must use token name (e.g., space.lg)")

    if gap_annotation contains vague_term (e.g., "gap", "some space", "auto"):
        FAIL("Gap annotation is vague: '{gap_annotation}' — must use token name")

    if gap_annotation not in valid_spacing_tokens:
        FAIL("Token '{gap_annotation}' not in valid spacing tokens — use space.sm/md/lg/xl")
```

**Output:** PASS / FAIL + unannotated gaps, raw dp values, vague annotations, invalid tokens.

**Failure handling:** Annotate every gap with token name. Replace raw dp with tokens. Replace vague terms with specific tokens.

---

## Skill 11: Action Visibility Gate

**Purpose:** UI exposes next required action. Required actions surfaced, not discovered. One dominant action path per screen.

**Trigger:** Every screen, every action.

**Inputs:**
- All actions on screen with their system state requirements
- Screen intent

**Logic:**
```
// A10 Rule 1: One dominant action path
action_paths = screen.get_distinct_action_paths()
if count(action_paths) > 1:
    if paths_compete_for_same_intent:
        FAIL("Screen '{screen.name}' has {count} competing action paths — must have ONE dominant path")

// A10 Rule 2: Secondary actions are state-driven
for each visible_secondary_action:
    if secondary_action.reason != "required_for_progression" AND secondary_action.reason != "prevents_error_or_loss":
        FAIL("Secondary action '{secondary_action.name}' is feature-driven, not state-driven — remove or justify")

// A10 Rule 3: State transitions never in overflow (→ Skill 13 for detail)

// A10 Rule 4: Visibility follows system state
for each action:
    if action.visibility is hardcoded (always visible regardless of state):
        if action.should_be_state_driven:
            FAIL("Action '{action.name}' visibility is hardcoded — should follow system state")

// A10 Rule 4b: Disabled vs absent for impossible states
for each cta:
    if cta.action_is_permanently_impossible_in_current_state:
        // HOLD, FROZEN = action cannot happen regardless of CSP behavior
        if cta.state == "disabled":
            FAIL("CTA '{cta.name}' is disabled but action is impossible in state '{screen.state}' — should be ABSENT. Disabled implies 'will be enabled later.' Absent = 'not available in this state.'")
    if cta.action_is_temporarily_blocked:
        // Not withdrawal day, daily cap, insufficient balance = will resolve
        if cta.state == "absent":
            FAIL("CTA '{cta.name}' is absent but action is only temporarily blocked — should be DISABLED + reason + timing")

// A10 Rule 5: 2-second hesitation = design failure
// (Checked in Skill 38 behavioral walkthrough with simulation)

// Accessibility rule
for each required_action:
    if required_action.requires_navigation_to_find:
        FAIL("Required action '{required_action.name}' requires navigation to reach — must be visible without navigation")

    if required_action.requires_menu_or_search_to_find:
        FAIL("Required action '{required_action.name}' hidden behind menu/search — must be surfaced")

// Affordance override
for each action:
    if action.placement_justification cites "C9 familiarity" AND action violates A10:
        FAIL("Action '{action.name}' — affordance familiarity cannot override execution visibility. A10 wins.")
```

**Output:** PASS / FAIL + competing paths, feature-driven secondaries, hardcoded visibility, hidden required actions, affordance overrides.

**Failure handling:** Merge competing paths into one dominant path. Make secondary actions state-driven. Make required actions visible without navigation. A10 overrides C9.

---

## Skill 12: Action Decision Test

**Purpose:** Run Q1-Q6 decision test for every action on every screen.

**Trigger:** Every action on every screen.

**Inputs:**
- All actions with their state-change characteristics

**Logic:**
```
for each action on screen:
    // Q1: Does this action change system state now?
    q1 = action.changes_system_state_now
    if NOT q1:
        action.tier = "secondary_or_overflow"
        continue  // can be secondary

    // Q2: Is this action required now by current system state?
    q2 = action.required_by_current_state
    if NOT q2:
        action.tier = "secondary"
        continue  // may be secondary

    // Q3: Does failure to act create loss, blockage, or delay now?
    q3 = action.failure_creates_loss_or_blockage
    if q3:
        action.tier = "main_flow_elevated"

    // Q4: Does the system already know this action is needed?
    q4 = system.knows_action_needed
    if q4 AND action.requires_user_discovery:
        FAIL("Action '{action.name}' — system knows it's needed but user must discover it. Surface it.")

    // Q5: Already another primary action path on this screen?
    q5 = screen.has_existing_primary_path
    if q5 AND action.creates_second_primary:
        FAIL("Action '{action.name}' creates second primary path on '{screen.name}' — integrate or reprioritize")

    // Q6: Would a low-exploration actor find this without searching?
    q6 = action.findable_without_searching
    if NOT q6 AND (q1 AND q2):
        FAIL("Action '{action.name}' is state-changing + required but not findable without searching — design fails")
```

**Output:** PASS / FAIL + tier assignment per action, discovery failures, competing path violations.

**Failure handling:** Surface required actions. Eliminate discovery requirements for required actions. Integrate competing paths. Assign correct tier per Q1-Q6 results.

---

## Skill 13: Overflow Boundary

**Purpose:** State-changing actions never in overflow when required now. Overflow contains only non-critical, non-blocking items.

**Trigger:** Every overflow menu (⋮ bottom sheet).

**Inputs:**
- All items in overflow/bottom sheet
- All items in main flow
- System state context

**Logic:**
```
for each item in overflow:
    // A10 Rule 3: Prohibited in overflow
    if item.changes_money_state:
        FAIL("Money action '{item.name}' in overflow — must be main flow")
    if item.changes_custody_state:
        FAIL("Custody action '{item.name}' in overflow — must be main flow")
    if item.changes_eligibility_state:
        FAIL("Eligibility action '{item.name}' in overflow — must be main flow")
    if item.is_state_transition AND item.required_now:
        FAIL("Required state transition '{item.name}' in overflow — must be main flow")
    if item.blocks_progression:
        FAIL("Blocking action '{item.name}' in overflow — must be main flow")

// B6: Max 4 items in overflow
if count(overflow.items) > 4:
    FAIL("Overflow has {count} items — max 4. Move lowest-frequency to secondary screen.")

// B6: No elevated primary in overflow
if overflow.has_elevated_primary_item:
    FAIL("Overflow has elevated primary — if one item is more important, it belongs in main flow, not overflow")

// B6: All items equal weight
for each pair in overflow.items:
    if pair.A.visual_weight != pair.B.visual_weight:
        FAIL("Overflow items have unequal visual weight — all must be equal (64dp, same style)")
```

**Output:** PASS / FAIL + prohibited items in overflow, count violations, elevated items.

**Failure handling:** Move state-changing/money/custody/blocking actions to main flow. Remove excess items. Equalize visual weight.

---

## Skill 14: SC Key Discipline

**Purpose:** Surface Contract §2 label keys are the single source of truth for all labels in the Visual Spec. No renaming, no invention, no parallel keys. Frontend and backend must reference identical keys.

**Trigger:** Every label key used anywhere in the Visual Spec.

**Tag:** ALL

**Three rules. No exceptions.**

**Rule 1: SC §2 keys are immutable.**
Use every label key exactly as spelled in SC §2. No renaming, no shortening, no aliases, no parallel keys for the same data point. If layout makes a label too long → raise PC. Do not invent a new key.

**Rule 2: New keys need SC amendment, not invention.**
If you need a key that doesn't exist in SC §2 → raise PC. SC gets amended before Visual Spec uses the key. Only exception: keys that are 100% frontend with zero backend dependency (pure copy strings like `withdraw.title`). Any key that maps to a system state, enum, or data field → must be in SC.

**Rule 3: State labels are OS decisions, not UX decisions.**
The choice of display string (e.g., "रुका हुआ" for HOLD) is a Copy Agent decision expressed through an SC key. UX renders the key. UX never writes the string. Path: OS defines state → SC defines key → Copy Agent produces Hindi value → UX renders key.

**Logic:**
```
for each label_key in visual_spec:
    // Rule 1: Must exist in SC §2 or be pure frontend copy
    if label_key in SC_section_2:
        PASS  // exact match required
    elif label_key.maps_to_state OR label_key.maps_to_enum OR label_key.maps_to_data_field:
        FAIL("Key '{label_key}' maps to system data but not in SC §2 — raise PC for SC amendment")
    elif label_key.is_pure_frontend_copy:
        PASS  // e.g., withdraw.title — no backend dependency
    else:
        FAIL("Key '{label_key}' not in SC §2 and not clearly frontend-only — raise PC")

    // Rule 1: No aliases
    if label_key.is_alias_of(any SC_section_2_key):
        FAIL("Key '{label_key}' is alias of SC key '{original}' — use exact SC key")

    // Rule 3: State display strings
    if label_key.renders_state_display:
        if label_key.hardcodes_hindi_string:
            FAIL("Key '{label_key}' hardcodes display string — must render SC key, Copy Agent provides value")
```

**§0 Governance declaration (mandatory in every Visual Spec):**

> Label discipline: Every key in this spec exists in SC §2 or is listed as PC. Keys touching system state/enum/data that are not in SC §2 = build blocker.

**Output:** PASS / FAIL + list of non-SC keys, aliases, hardcoded state strings.

**Failure handling:** Replace with exact SC §2 key. If key doesn't exist in SC → raise PC for SC amendment. If pure frontend copy → document as frontend-only in Labels Addendum.

---
