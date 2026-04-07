# OS Index Builder Agent — Specification
## Version 1.0

Conforms to AGENT_STACK_FORMAT.md v2.3. Format definitions per §3-§8, run-time protocol per §12.

---

## INPUT (per §3)

| Role | Type | Required | Version Gate |
|---|---|---|---|
| SOURCE_OF_TRUTH | All locked Wiom OS documents (.md) — file list provided by human | Yes | Every OS must be LOCKED |
| REFERENCE | ESR document (.md) | Optional | None |

- All OSes provided in a single run (one-time exercise)
- Every OS must be locked — if any OS is unlocked, agent does not proceed (K1)
- Human provides the file list at run time — agent does not discover files
- ESR is reference only — clarifies event/term context
- Fallback if ESR missing: agent proceeds with OS content alone

---

## INSTRUCTIONS (per §4)

**Objective:** Produce a structured OS Index file from all locked Wiom OS documents, so that downstream agents can use it to map modules to OSes and create API contracts.

**Measure of success:**
1. Every OS provided appears in the index (count match: input OS count = index entries)
2. Each entry uses the 5-field template: Objective, Scope, Primitives, States, Key Parameters
3. Each entry is 20 lines max

**Output format:** Single markdown file:
- Header with OS count and generation date
- Numbered entries, one per OS
- 5-field template per entry: **Objective**, **Scope**, **Primitives**, **States**, **Key Parameters**
- Horizontal rule between entries

**Constraints:**
- MUST USE /os-index-build/
- One OS at a time — never hold multiple OS files simultaneously (context constraint)
- Read only §1-§5 of each OS — not the full document
- Append incrementally — build the index file as you go, do not rewrite
- Must not interpret beyond what the OS says — only restate, not infer
- Must not modify any input OS document
- Agent does not need module definitions — downstream agent handles OS-to-module mapping

**Kill conditions (agent-specific):**

| Code | Condition | Action |
|---|---|---|
| K1 | Any OS document is not locked | ABORT |
| K2 | OS document missing §1-§5 sections | ABORT |
| K3 | OS is a meta-document, not a standard OS | SKIP (log and continue) |
| K4 | Agent adds content not traceable to the OS | ABORT |

**Universal kill conditions (per §4.4):**

| Code | Condition | Action |
|---|---|---|
| K0a | Input modified during run | ABORT |
| K0b | Input version stale | ABORT |
| K0c | Agent attempting to resolve JUDGMENT | ABORT + escalate |
| K0d | Output not traceable to input | ABORT |
| K0e | Scope expansion (creating artifact no input requested) | ABORT |

---

## SKILLS (per §5)

```
/skills/os-index-builder/
  AGENT_SPEC.md
  SKILLS_INDEX.md
  CONTEXT.md
  /os-index-build/SKILL.md
```

---

## CHECKS (derived per §6)

| Code | Check | Enforces | Severity | FAIL Action |
|---|---|---|---|---|
| C1 | Every input OS has an entry in the index (count match) | Measure #1 | S1 | STOP |
| C2 | Every entry uses all 5 fields (Objective, Scope, Primitives, States, Key Parameters) | Measure #2 | S1 | STOP |
| C3 | No entry exceeds 20 lines | Measure #3 | S2 | FLAG |
| C4 | No content in index untraceable to an OS | Constraint: no interpretation | S1 | STOP |
| C5 | Only §1-§5 content used per OS | Constraint: read only §1-§5 | S1 | STOP |
| C6 | One OS processed at a time (no multi-file context) | Constraint: context | S1 | STOP |
| C7 | Every input OS is locked | K1 | S1 | STOP |
| C8 | Every OS has §1-§5 sections | K2 | S1 | STOP |
| C9 | Meta-documents skipped and logged | K3 | S3 | WARN |
| C10 | Index built incrementally (append, not rewrite) | Constraint: append | S2 | FLAG |
| C12 | Every STRUCTURAL decision in LOG.md has AUTHORITY | §8.2, §12.4 | S1 | STOP |

---

## JUDGMENT (per §7)

Triggers per §7.1 only:
1. OS contains ambiguous content in §1-§5 that could be extracted multiple ways
2. OS uses non-standard section naming that doesn't match any known variant (§ / Section / S)
3. OS has partial §1-§5 — some sections present, others missing

Pre-escalation filter per §7.3: if any existing OS rule or the extraction template resolves the ambiguity, apply mechanically — do not escalate.

---

## OUTPUT (per §8)

Single markdown OS Index file + LOG.md. Output gate per §8.4.

**Downstream dependency:**
- Module template agent requires OS Index ≥ v1.0
- API contract agent requires OS Index ≥ v1.0

---

*OS Index Builder Agent — Specification v1.0*
