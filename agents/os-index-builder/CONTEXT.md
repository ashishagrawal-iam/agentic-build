# OS Index Builder — Shared Context
## Version 1.0

Implementation context per AGENT_STACK_FORMAT.md §5.3. Format definitions live in AGENT_STACK_FORMAT.md — not restated here.

---

## Domain

- **Product:** Structured OS Index for the Wiom build pipeline
- **Users:** Downstream agents (module template agent, API contract agent), founder, engineering leads
- **Output:** Single markdown OS Index file

---

## Key Terms

- **OS:** Operating System document — a Wiom governance document defining states, transitions, invariants, rules, and parameters for a specific domain
- **Locked:** An OS version that has been finalized and approved. No further edits. This agent only accepts locked versions.
- **ESR:** Event Schema Registry — reference document defining event names, payloads, and schemas
- **§1-§5:** The five standard sections of a Wiom OS document: §1 Objective, §2 Scope, §3 Primitives, §4 States/Transitions, §5 Parameters
- **Meta-document:** A document in the OS collection that is not a standard OS (e.g., Execution Tracker). Detected by absence of §1-§5 structure.

---

## 5-Field Extraction Template

Every standard OS entry in the index uses this template:

```
## N. {OS Name} ({version} {status})

**Objective:** {1-2 sentences from §1 — what problem it solves, what it produces, one-line lock}

**Scope:** {from §2 — what's in scope, key capabilities, explicit out-of-scope items}

**Primitives:** {from §3 — list of P/E/F/S primitives with brief implementation note}

**States:** {from §4 — state names with key transitions, terminal states marked}

**Key Parameters:** {from §5 — parameter IDs with defaults where available}
```

---

## Section Header Variants

OS documents may use different header formats. The agent must recognize all:
- `§1`, `§2`, `§3`, `§4`, `§5`
- `Section 1`, `Section 2`, etc.
- `S1`, `S2`, etc.

---

## Downstream Consumers

This agent's output feeds into:
1. **Module template agent** — maps OS Index entries to app modules
2. **API contract agent** — uses OS Index + module requirements to create frontend-backend contracts

This agent does NOT perform module mapping or API contract creation.

---

*OS Index Builder — Shared Context v1.0*
