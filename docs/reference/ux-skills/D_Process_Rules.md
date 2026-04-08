## Class D — Process Rules

**How to work. Separate from design output.**

### D1. Constrained agent frame `PROCESS`

CSP is a constrained agent, not a free-choice user. System decides priority and action availability. UI makes these visible and executable.

**Do not require interpretation on primary surfaces.** CSP should see → recognize → act. Not see → read → interpret → decide → act.

**Bounded understanding is allowed on secondary surfaces** (drilldowns, detail screens). Context and explanation live there.

### D2. Start from user, arrive at system `PROCESS`

```
Step 1: What does the user actually say? (their language)
Step 2: What information answers their question?
Step 3: Which system fields provide that?
Step 4: How does the screen render those fields?
```

**Scale question (ask before designing):**
- "What's the realistic upper bound for items on this surface?"
- "What's the typical count? What's the extreme count?"
- "Does this grow over time or stay bounded?"

Then design for the extreme, not the typical.

| Scale | Pattern |
|---|---|
| < 20 items | Flat list. Show all. |
| 20-100 items | Capped window + overflow indicator |
| 100+ items | Execution surface (capped) + separate explore surface |

### D3. Spec → Review → Lock → Build `PROCESS`

Never build before lock. Never lock before consultant review.

| Phase | What happens | Who |
|---|---|---|
| Draft | UX agent produces visual spec | Agent |
| Review Round 1 | Consultant reviews structure | Consultant |
| Amendments | Agent applies fixes, pushes back where needed | Agent + Founder |
| Review Round 2 | User-first evaluation | Consultant + Founder |
| Lock | Spec frozen. No changes without amendment process. | Founder |
| Build | Code + copy in one pass | Agent |

**Consultant feedback — when to override vs accept:**

| Consultant says | Your evaluation |
|---|---|
| "Remove X" | Does X answer one of the user's core questions? If no → remove. If yes → defend with user scenario. |
| "Add Y" | Does Y change the surface type? Does it violate a locked invariant? |
| "This is system-first" | They're probably right. Check: did you start from system states or user questions? |
| "Fix the label" | Say it out loud in Hindi. "Annu Bhaiya nods" test. |

**When to override:** Consultant protects architectural purity at expense of user efficiency.
**When to accept:** You applied task-feed doctrine to an inventory problem. Your scale assumption was wrong.

### D4. Removal/addition test `PROCESS`

Run on every element before locking any spec:

```
If removing doesn't reduce correctness of next action → REMOVE
If missing creates uncertainty about money, timing, or state → ADD
```

### D5. Evolve from last locked spec `PROCESS`

If a locked Visual Spec exists for this module:

1. Treat it as baseline. Read it first.
2. Apply ONLY changes required by:
   - Surface Contract §4 (behavioral assertions)
   - Surface Contract §1 (new/changed data that affects behavior or intent clarity)
3. Every change from the locked spec must cite which SC field OR §4 assertion forced it.

```
If no forcing condition exists → do not change.
No greenfield redesign unless explicitly authorized by founder.
```

**The test:** If Surface Contract adds a new field, but the locked spec does not need it for behavior or intent clarity → it does NOT appear on screen.

### D6. Input hierarchy `PROCESS`

When multiple inputs are present, follow strict read order:

```
1. Last locked Visual Spec          ← baseline
2. Surface Contract §4              ← behavioral assertions (what must change)
3. Surface Contract §1              ← data (what fields exist)
4. UX Skills (this document)        ← design constraints
5. Brand + Tokens                   ← visual values
```

**Rules:**
- Higher priority input overrides lower.
- Lower inputs cannot justify changes that violate higher ones.
- If inputs conflict → do not resolve locally. Flag for founder.

**Goal:** Preserve continuity while applying only necessary changes.

### D7. Prototype before lock `PROCESS`

Always build an interactive prototype of the primary surface before locking the spec. Show it to the founder. Walk through top to bottom.

**The walkthrough test:** Point at every element and answer:

1. What is this?
2. Why is it here?
3. What happens when the user taps it?

If any answer requires "well, it depends on..." → the design needs simplification.

### D8. Behavioral validation `PROCESS`

After spec is created, before lock — validate that the spec produces correct behavior, not just correct rendering.

**For each execution surface, answer:**

1. What is the expected action? (from Surface Contract §4)
2. What is the time budget? (from §4 time constraint)
3. What are the failure signals? (from §4 failure signals)

**Simulate the walkthrough:**

```
Open screen → can user identify the correct action within time budget?
  YES → pass
  NO  → which element caused hesitation?
        → fix that element
        → re-simulate
```

**Behavioral pass/fail (not visual):**

| Check | Pass | Fail |
|---|---|---|
| User finds correct CTA | < time budget | Scrolling, reading, interpreting |
| User understands state | Glance (≤2s for passive) | Asks "मतलब?" or taps where CTA would be |
| User knows why blocked | Reads reason, moves on | Taps disabled CTA repeatedly |
| User trusts numbers | Acts on displayed value | Calls ops to verify |

**If any execution surface fails behavioral validation → fix spec before lock. Do not ship a spec that passes visual review but fails behavioral review.**

---
