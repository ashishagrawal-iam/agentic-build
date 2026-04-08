# Surface Contract Agent — Shared Context
## Version 1.1

Implementation context per AGENT_STACK_FORMAT.md §5.3. Format definitions live in AGENT_STACK_FORMAT.md — not restated here.

---

## Domain

- **Product:** CSP App — structured execution interface for Wiom CSP operations
- **Users:** Founder, backend engineers (API endpoints), UX designers (screen design)
- **Output:** Surface contract — the single document both backend and UX build against
- **Language:** Label keys are bilingual (Hindi + English). Contract itself in English.

---

## Upstream/Downstream Chain

```
Module Design Agent → Surface Contract Agent → UX Agent (Visual Spec)
module-design.md       surface-contract.md      visual-spec.md
(locked input)         (this agent's output)    (downstream consumer)
```

This agent is step 2 of 3. It consumes locked module-design.md and produces surface-contract.md. Output must be locked before UX Agent can consume it.

---

## Key Decisions Already Locked

| Decision | Source | Impact on this agent |
|---|---|---|
| Contract has exactly 4 sections | Instructions doc | Response JSON, Label Key Registry, Invariants, Behavioral Assertions |
| This contract is the ONLY document both sides build against | Instructions Hard Rule 1 | If not in contract, neither side builds it |
| States from OS enum — no invention | Instructions Hard Rule 5 | Every state in JSON/keys/invariants matches OS exactly |
| OS terms used exactly — no renaming | Instructions Hard Rule 5 | Reason fields mirror OS trigger terms |
| Amount formatting: GET=display, POST=paise, Error=paise | Constitution §13 Rule 1 | All amount fields follow this rule |
| OS authoritative for compilation | Instructions Hard Rule 6 | Founder conflicts → BLOCKED_CONFLICT |
| §4 compiled from Module Template only | Instructions Hard Rule 9 | No invented behavioral assertions |
| Locked contract terminology supersedes Module Template | Conformance check 11 | §4 uses contract terms, not pre-fix language |
| Allowed deviations only from §3.2/§3.5 | Instructions §4 process | No inferred alternate paths |
| Label key naming: [surface].[category].[specific] | Instructions §2 convention | Consistent key format |
| 22-check conformance gate before submission | Instructions self-check | Output not emitted without passing |
| §0E behavioral constraints → §4 assertions | Template v1.5 §0E instruction | Every constraint row becomes an assertion with SK40/41/42 |
| Temporal signals (§3.8) in JSON | Template v1.4 | UX Agent needs dates/deadlines as fields |
| Execution mode per CTA (§4.1) | Template v1.4 | Module declares mode — UX enforces |
| Blocked reasons (§3.2) as label keys | Template v1.4 | UX Agent shows why CTA is disabled |
| Data cardinality (§3.6) and volatility (§3.7) | Template v1.4 | UX Agent decides card vs list, refresh strategy |
| CSP-visible events (§5.3) as assertions | Template v1.4 | UX Agent knows what events to surface and how |
| Rollback assertions (§6.2) for DIRECT actions | Template v1.4 | UX Agent implements optimistic UI safely |
| Data dependencies (§2.5) as loading metadata | Template v1.4 | UX Agent designs skeleton states and progressive disclosure |

---

## Canonical Sources

| Data type | Where to find it |
|---|---|
| State enums | Primary OS §3/§4 |
| Transition rules | Primary OS §4 |
| Event universe | Primary OS §5, Secondary/Tertiary OS |
| Permissions (Owner/Admin) | Constitution v2.1 §3 |
| Architecture rules (no business logic) | Constitution v2.1 §13 |
| Amount formatting | Constitution v2.1 §13 Rule 1 |
| CSP questions (endpoint grouping) | Module Template §0.A |
| Truth types (field sources) | Module Template §2.2 |
| Non-scope (field exclusion) | Module Template §7 |
| State → Action mapping | Module Template §3.2 |
| State → Consequence mapping | Module Template §3.3 |
| Deadline visibility | Module Template §3.4 |
| No-action states | Module Template §3.5 |
| Failure modes | Module Template §6 |
| Success criteria | Module Template §8 |
| Behavioral constraints | Module Template §0E (v1.5) |
| Data dependencies | Module Template §2.5 (v1.4) |
| Blocked reasons (Hindi) | Module Template §3.2 (v1.4) |
| Data cardinality | Module Template §3.6 (v1.4) |
| Volatility | Module Template §3.7 (v1.4) |
| Temporal signals | Module Template §3.8 (v1.4) |
| Display format rules | Module Template §3.9 (v1.4) |
| Execution mode per CTA | Module Template §4.1 (v1.4) |
| Permission matrix | Module Template §4.3 (v1.4) |
| CSP-visible events | Module Template §5.3 (v1.4) |
| Optimistic UI rollback | Module Template §6.2 (v1.4) |

---

## Lessons Learned (from prior builds)

| Issue | Lesson | Check |
|---|---|---|
| Invented reason terms (v1.0) | Reason fields mirror OS trigger terms exactly | C13 |
| Paise everywhere (v1.0) | Constitution §13 governs — read ALL sections | C7 |
| Wrong field on wrong endpoint (v1.0) | Placement check: does it serve this screen's decision? | Conformance check 4 |
| Resolvable DQs surfaced (v1.0) | Run 5-step pre-check before asking | C8 |
| HOLD described as allowing withdrawal (v1.1) | Flag as BLOCKED_CONFLICT. Re-verify ALL claims against OS. | C14 |
| Missing entry type from OS (v1.2) | Flag PENDING_CONFIRMATION, do not invent | C9 |
| GET/POST priority order divergence (v3.0) | Cross-endpoint consistency: one canonical order | C18 |

---

*Surface Contract Agent — Shared Context v1.1*
