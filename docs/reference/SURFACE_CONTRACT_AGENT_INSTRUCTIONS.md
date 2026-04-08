# Surface Contract Agent — Operating Instructions

**Status:** ACTIVE
**Version:** v1.4
**Created:** 2026-04-05
**Updated:** 2026-04-05
**Purpose:** Given a filled Module Template + relevant OS docs, produce one file with four sections: Response JSON, Label Key Registry, Invariants, Behavioral Assertions.

---

## INPUT

- **Filled Module Template** for the screen (must be locked — §0-§9 complete)
- **Primary OS** doc (identified in Module Template §2.1)
- **Secondary OS** docs (identified in Module Template §2.1)
- **Tertiary OS** docs (identified in Module Template §2.1)
- **Constitution v2.1** — read ALL sections, not just §3. §13 (no business logic in app) governs amount formatting.
- **CSP questions** from Module Template §0.A — these are the source for endpoint grouping

## OUTPUT

One file: `docs/modules/{screen-name}/surface-contract.md`
Four sections. Nothing else.

---

## SECTION 1 — RESPONSE JSON

For each CSP question in Module Template §0, define one app-facing endpoint with an annotated example response.

### Process

1. Read Module Template §2.2 (truth types from OS)
2. Group related truths into endpoints **by screen purpose** (not by OS):
   - Each endpoint serves ONE decision or ONE information need
   - Check Module Template §7 (Non-Scope) to exclude fields that don't belong
   - **Placement check:** "Does this field exist in the OS?" is necessary. "Does it belong on THIS endpoint?" is also required.
3. For each endpoint:
   a. Define path: /wallet, /wallet/earnings, etc.
   b. Write one realistic JSON response
   c. **Every field derived from OS** — annotate which OS section (e.g., `[PS §4.4]`)
   d. **Every enum lists ALL values from OS §3/§4** — no subset, no invention
   e. Mark nullable fields explicitly
   f. Mark display-formatted fields ("app renders as-is")
4. For write endpoints (POST):
   a. Define request JSON (amounts in paise int64)
   b. Define success response (display-formatted amounts)
   c. Define failure response (paise amounts for computation context)
   d. Define validation rules table: Gate | Rule | Source | Failure code

### Amount Formatting Rules (Constitution §13 Rule 1)

| Context | Format | Example | Rationale |
|---------|--------|---------|-----------|
| GET responses (what app displays) | Display-formatted strings | `"₹12,500"` | Server owns currency formatting. App renders as-is. No business logic in app. |
| POST requests (what app sends) | Paise integers (int64) | `10000` | App sends raw value. Server validates. |
| Error responses showing amounts | Paise integers | `15250` | Computation context for debugging. |

### Field Naming Rules

- Use OS terminology, camelCase
- States use **exact OS §3/§4 enum values** — never rename
- Reason fields use **exact OS trigger terms** — never interpret (e.g., `FINANCIAL_HOLD` not `FPV_INVESTIGATION`)
- When two states map to the same upstream posture (e.g., SETTLING/CLOSED both → COMP_STATE_SETTLED), use the **distinguishing OS's terms** (Exit OS lifecycle terms, not Compensation posture)
- If Module Template §2.2 has a truth type that doesn't map cleanly to a JSON field → flag as design question, do not guess
- If an entry type or enum is referenced in instructions but absent from the OS's exhaustive table → flag as **PENDING_CONFIRMATION**, do not invent

---

## SECTION 2 — LABEL KEY REGISTRY

Derive exhaustive key list from OS enums, events, and parameters.

### Categories

1. One key per state (from OS §3/§4): `wallet.state.active`, etc.
2. One key per state reason (from OS trigger terms): `wallet.reason.financialHold`, etc.
3. One key per CTA reason (from OS withdrawal/transfer rules): `wallet.blocked.notWithdrawalDay`, etc.
4. One key per transaction type (from OS §5 event universe / Appendix B): `txn.type.basePayout`, etc.
5. One key per deposit type (from OS cross-ledger events): `deposit.type.initialDeposit`, etc.
6. One key per UI element (badges, CTAs, navigation): `wallet.badge.provisional`, `wallet.cta.withdraw`, etc.
7. For each key: provide **Hindi + English**

### Naming Convention

`[surface].[category].[specific]` — e.g., `wallet.state.active`, `txn.type.carryFee`

### Rules

- Every key traces to an OS state, event, or parameter
- Server will only return keys on this list
- Frontend will only expect keys on this list
- If a new key is needed later → contract update required
- If a field is removed from an endpoint (e.g., compensationPosture removed from /wallet), remove its label keys too

---

## SECTION 3 — INVARIANTS

Derive testable assertions from OS states, transitions, rules, and permissions.

### Sources

1. **OS §3/§4 (states):** Each state has defined CTA behavior. State enum is exhaustive.
2. **OS §4.5 (withdrawal schedule):** Schedule field consistency rules. Day/cap/count relationships.
3. **OS §4.6 (cross-ledger transfer):** Supported transfer methods. Atomicity.
4. **Constitution §3 (permissions):** Owner vs Admin — what each can see and do. Server-side enforcement.
5. **Module Template §6 (failure modes):** Each prevented failure = one invariant.
6. **Data integrity:** ID uniqueness. Nullable field rules. Display formatting rules.

### Each Invariant Must Be

- One line
- Testable (can write an automated check)
- Binary (passes or fails, no "maybe")
- Cite OS source in brackets

---

## SECTION 4 — BEHAVIORAL ASSERTIONS

Derive expected user behavior for every active state. This section is COMPILED from the filled Module Template — it does not introduce new logic.

### Source Mapping

| Module Template section | Feeds which §4 field |
|---|---|
| §1 Objective (system objective) | System intent |
| §3.2 State → Action mapping | Expected behavior |
| §3.3 State → Consequence mapping | Failure signals + Structural consequence |
| §3.4 Deadline visibility | Time constraint |
| §3.5 No-action states | Passive behavioral assertions |
| §6 Failure modes | Failure signal taxonomy |
| §8 Success criteria (user criteria) | Acceptance test |

### Process

1. Read Module Template §3.2 (State → Action). For EVERY state that has a CSP action:
   a. Write one behavioral assertion block (format below)
   b. Derive system intent from §1 objective
   c. Derive expected behavior from §3.2 allowed action
   d. Derive time constraint from §3.4 deadline visibility
   e. Derive failure signals from §3.3 consequence + §6 failure modes
   f. Derive structural consequence from §3.3 consequence (what system does when CSP doesn't act — strictly from template, no invented mechanics)

2. Read Module Template §3.5 (No-action states). For EVERY passive state:
   a. Write a passive behavioral assertion block
   b. Expected behavior = "glance, understand, move on"
   c. Failure = CSP tries to act, or CSP doesn't understand state

3. For terminal/departing states:
   a. Expected behavior = "see confirmation, card exits"
   b. Time constraint = display duration (server-configured)

### Assertion Block Format

For each active state:

```
State: [exact OS state enum]

System intent:
  [What the system wants to happen. From Module Template §1.]

Expected behavior:
  [What CSP should do. From Module Template §3.2.]

Time constraint:
  [How fast. From Module Template §3.4. Use specific duration, not "quickly."]

Allowed deviations:
  [Valid alternate paths that are NOT failures. If none, say "None."]
  [RULE: Allowed deviations must be explicitly supported by Module Template §3.2 or §3.5 state-action mapping. No inferred alternate paths. If not in the template, it is not an allowed deviation.]

Failure signals:
  [Observable proof behavior was wrong. From Module Template §3.3 + §6.]
  - [signal 1] → [failure type: DELAY / CONFUSION / INACTION / GAMING / AVOIDANCE]
  - [signal 2] → [failure type]

Structural consequence:
  [What the system does when CSP doesn't act. Strictly from Module Template §3.3. No invented mechanics.]

Acceptance test:
  [Binary pass/fail. From Module Template §8 user criteria, made specific to this state.]
```

For each passive state:

```
State: [exact OS state enum]

System intent:
  [Awareness. CSP should know this state exists but cannot act.]

Expected behavior:
  Glance, understand "[what CSP should understand]", move on.

Time constraint:
  Comprehension ≤ [N] seconds.

Failure signals:
  - CSP taps where CTA would be → CONFUSION (card not communicating passivity)
  - CSP contacts support → reason line unclear
```

For each terminal state:

```
State: [exact OS state enum]

System intent:
  Confirmation. Task is complete. Card exits feed.

Expected behavior:
  CSP sees confirmation, card exits after [N] seconds.

Time constraint:
  Display duration: [dismiss_after_seconds] (server-configured).
```

### Determinism Test (Run After All Assertions Written)

For every active state, answer:

> "Is there exactly ONE correct outcome?"

| Answer | Status | Action |
|---|---|---|
| Strictly yes (one action, one outcome) | ✅ Deterministic | No further work |
| One intent, multiple valid paths | ⚠️ Semi-deterministic | Specify primary path + allowed deviations. Design must prioritize primary (above fold). Alternate path below (exception link). |
| Multiple valid outcomes | ❌ Non-deterministic | Flag for founder. Module may need redesign. System should not present ambiguous choices. |

If ANY state is ❌ non-deterministic → do not proceed to Visual Spec. Resolve in Module Template first.

### What §4 Does NOT Contain

- No visual specification (that's the Visual Spec's job)
- No copy/labels (that's §2)
- No data fields (that's §1)
- No new logic not derivable from the Module Template
- No measurement infrastructure (that's post-deployment instrumentation)

---

## HARD RULES

1. This contract is the **ONLY document** both backend and UX build against.
2. If it's not in this contract, neither side builds it.
3. If it IS in this contract, both sides MUST support it.
4. Every field traces to OS. No invention.
5. Every state uses OS enum value. No renaming.
6. **OS is authoritative for compilation.** If any founder correction contradicts OS, flag as BLOCKED_CONFLICT. Do not silently override OS. Do not silently ignore founder correction. Both are surfaced. Founder resolves by updating OS or confirming override with documented rationale.
7. Flag anything ambiguous — do not resolve ambiguity, surface it for founder decision.
8. When an entry type or enum is referenced but absent from the OS's exhaustive table, flag as **PENDING_CONFIRMATION**. Do not invent. Do not silently map to existing type.
9. **§4 Behavioral Assertions are compiled from the Module Template, not invented.** If a behavioral assertion cannot be traced to a specific Module Template section, it does not belong in the contract.

---

## DESIGN QUESTION PRE-CHECK (Mandatory)

Before surfacing any design question, run these steps against input documents:

```
Step 1: Is the answer in Module Template §7 (Non-Scope)?
        → If yes, the template already excluded it. Don't ask.

Step 2: Is the answer in Module Template §2.3 (What OS does NOT do)?
        → If yes, it's explicitly out of scope. Don't ask.

Step 3: Is the answer in Module Template §2.2 (Truth types)?
        → If yes, the field definition tells you. Don't ask.

Step 4: Is this about a specific parameter VALUE (not shape)?
        → Contract defines shapes and types, not config values.
          Use example values. Don't ask.

Step 5: None of the above apply?
        → This is a REAL design question. Ask it.
```

Only Step 5 questions should reach the founder.

---

## CONFORMANCE SELF-CHECK (Before Submission)

Run before submitting any contract version:

| Check | What to verify |
|-------|----------------|
| **Enum exhaustiveness** | Every enum lists ALL values from OS §3/§4. Grep OS source for exact strings. |
| **Reason term fidelity** | Every walletStateReason / blockedReason uses exact OS trigger term. No interpretations. |
| **Amount formatting** | GET = display-formatted string. POST = paise int64. Error = paise. |
| **Placement** | Every field on an endpoint serves that screen's purpose. Check Module §7. |
| **Permission** | Owner vs Admin gates match Constitution §3. Server-enforced, not app-side hiding. |
| **Label key coverage** | Every enum in Section 1 has a corresponding key in Section 2. No orphans. |
| **Invariant coverage** | Every state, every gate, every permission has at least one invariant. |
| **Missing enum detection** | Any type referenced in instructions but absent from OS exhaustive table → PENDING_CONFIRMATION. |
| **Constitution completeness** | Scanned ALL Constitution sections for relevance, not just §3. |
| **§4 source traceability** | Every behavioral assertion traces to a specific Module Template section. No invented assertions. |
| **§4 terminology vs locked contract** | §4 assertion language must match locked §1-§3 terminology. If Module Template uses pre-fix language (e.g., "investigation") but locked contract uses OS term (e.g., "FINANCIAL_HOLD"), use the contract term. Locked contract supersedes module template for terminology. |
| **§4 citation accuracy** | Every failure signal citation must reference the correct state's §6 row. If §6 doesn't have an entry for a state, derive from §3.3 + §3.5 and note the gap — do not borrow another state's citation. |
| **§4 determinism test** | Every active state has exactly one correct outcome or is flagged semi-deterministic with primary path specified. |
| **Cross-endpoint consistency** | When multiple endpoints share an enum, priority order, or gate logic (e.g., GET blockedReason vs POST rejection reason), verify they use the same canonical order and would report the same value for any given system state. One canonical order — never display-priority for GET and security-priority for POST. |

---

## LESSONS LEARNED (from Wallet v1.0→v1.2)

| Version | Issue | Lesson |
|---------|-------|--------|
| v1.0 | walletStateReason used invented terms | Reason fields mirror OS trigger terms exactly |
| v1.0 | Paise everywhere | Constitution §13 governs — read ALL sections |
| v1.0 | compensationPosture on /wallet | Placement check: does it serve this screen's decision? |
| v1.0 | depositPool on /wallet | Same — wallet home is "withdraw or not", deposit doesn't serve that |
| v1.0 | 4 of 5 DQs answerable from inputs | Run 5-step DQ pre-check before asking founder |
| v1.1 | HOLD described as allowing withdrawal | Flag as BLOCKED_CONFLICT. Re-verify ALL behavioral claims in corrections against OS. |
| v1.2 | WRITE_OFF entry type missing from OS | If not in OS enum table, flag PENDING_CONFIRMATION |
| v3.0 | GET blockedReason priority ≠ POST gate order | Cross-endpoint consistency check (#14): shared enums/priorities must use one canonical order across all endpoints |

---

*Surface Contract Agent Instructions v1.4 | April 6, 2026*
*v1.3 → v1.4 changes: (1) Check #14 added: Cross-endpoint consistency — shared enums/priorities must use one canonical order. (2) Lessons learned: v3.0 GET/POST priority order divergence.*
*v1.2 → v1.3 changes: (1) Hard Rule 6 rewritten — OS authoritative for compilation, founder conflicts flagged as BLOCKED_CONFLICT, not silently resolved. (2) "System response" + "Design implication" removed from §4 assertion block, replaced with "Structural consequence" — prevents agent inventing mechanics. Design implication belongs to UX Agent. (3) Allowed deviations tightened — must be explicitly in Module Template §3.2/§3.5, no inferred paths.*
*v1.1 → v1.2 changes: Removed UX Skills from INPUT and §4 validation. §4 is pure compilation from Module Template.*
*v1.0 → v1.1 changes: Added §4 Behavioral Assertions (process, format, source mapping, determinism test).*
