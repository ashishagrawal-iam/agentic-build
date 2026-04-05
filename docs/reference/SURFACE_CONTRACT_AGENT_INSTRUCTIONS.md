# Surface Contract Agent — Operating Instructions

**Status:** ACTIVE
**Version:** v1.0
**Created:** 2026-04-05
**Purpose:** Given a filled Module Template + relevant OS docs, produce one file with three sections: Response JSON, Label Key Registry, Invariants.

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
Three sections. Nothing else.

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

## HARD RULES

1. This contract is the **ONLY document** both backend and UX build against.
2. If it's not in this contract, neither side builds it.
3. If it IS in this contract, both sides MUST support it.
4. Every field traces to OS. No invention.
5. Every state uses OS enum value. No renaming.
6. **OS is authoritative over all other inputs — including founder instructions.** If a correction contradicts the OS, follow the OS and flag the discrepancy. Re-verify ALL behavioral claims in corrections against OS.
7. Flag anything ambiguous — do not resolve ambiguity, surface it for founder decision.
8. When an entry type or enum is referenced but absent from the OS's exhaustive table, flag as **PENDING_CONFIRMATION**. Do not invent. Do not silently map to existing type.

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

---

## LESSONS LEARNED (from Wallet v1.0→v1.2)

| Version | Issue | Lesson |
|---------|-------|--------|
| v1.0 | walletStateReason used invented terms | Reason fields mirror OS trigger terms exactly |
| v1.0 | Paise everywhere | Constitution §13 governs — read ALL sections |
| v1.0 | compensationPosture on /wallet | Placement check: does it serve this screen's decision? |
| v1.0 | depositPool on /wallet | Same — wallet home is "withdraw or not", deposit doesn't serve that |
| v1.0 | 4 of 5 DQs answerable from inputs | Run 5-step DQ pre-check before asking founder |
| v1.1 | HOLD described as allowing withdrawal | OS > founder. Re-verify ALL behavioral claims in corrections. |
| v1.2 | WRITE_OFF entry type missing from OS | If not in OS enum table, flag PENDING_CONFIRMATION |

---

*Surface Contract Agent Instructions v1.0 | April 5, 2026*
*Derived from: Wallet Surface Contract v1.0→v1.2 execution + 10 skills learned*
