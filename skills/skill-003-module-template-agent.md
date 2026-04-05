# Skill 003: Module Template Agent — Designing an OS-Grounded Module Filling Agent

**Date:** 2026-04-05
**Task:** Design and configure a Module Template Agent that maps CSP questions to OS truth and fills Module Design Template v1.3

## What Was Done

1. Read Module Design Template v1.3 (303 lines, 10 sections §0–§10)
2. Read Constitution v2.1 §3 (Actor Model: Owner/Admin/Technician permission layers)
3. Copied both reference documents into project's `docs/reference/`
4. Created `MODULE_TEMPLATE_AGENT_INSTRUCTIONS.md` — the full operating procedure
5. Updated STEPS.md and README.md

## Skills Used

| Skill | How It Was Applied |
|-------|-------------------|
| **Agent design** | Defined a 4-phase process (question→OS mapping, load docs, fill template, validate) with hard rules that prevent hallucination |
| **OS-to-module tracing** | Every template field maps to a specific OS section — §3.1 states come from OS §4, §4.1 actions come from OS transitions, etc. |
| **Anti-hallucination rules** | Three critical constraints: never invent states (use exact OS enum), never invent actions (must map to OS transition), flag gaps instead of filling |
| **Permission-aware design** | Constitution §3 defines Owner vs Admin vs Technician — module actions must respect permission boundaries |
| **Template analysis** | Parsed all 10 sections to understand which fields come from OS docs vs which come from CSP input vs which are derived |
| **Reference architecture** | Identified the three reference documents (OS Index, Template, Constitution) and their roles in the agent's workflow |

## Key Design Decisions

1. **OS Index as lookup layer** — Agent reads OS_Index.md first (lightweight) to identify which full OS docs to load, avoiding context overload
2. **Load only relevant OSes** — If a module maps to Asset Custody + Payment, only those two OS docs are loaded. Never read all 14.
3. **Gap flagging over invention** — If a CSP question doesn't trace to any OS authority, it's flagged as a gap. The agent does not fill it with best guesses.
4. **§10 is never filled** — Derived layers (screens, API, copy, UX) come after module lock. Agent stops at §9.
5. **Module output location** — Each module gets its own folder: `/docs/modules/{screen-name}/module-design.md`

## Reusable Pattern

When designing an agent that fills a structured template from source documents:
1. Analyze every template field and identify its source (which document, which section)
2. Build a lookup index (OS_Index) so the agent can identify relevant sources without reading everything
3. Define hard constraints that prevent the agent from generating content outside source documents
4. Define a validation step that checks every filled field traces back to source
5. Define gap behavior — what to do when a field can't be filled from any source
6. Save the instructions as a persistent document in the project (not just conversation context)

## Template Field → Source Mapping (Reference)

| Template Section | Source |
|-----------------|--------|
| §0.A | CSP questions (input) |
| §0.B | OS §1 Objective |
| §0.C | CSP+system+behavior analysis |
| §0.D | Field operations estimate |
| §1.1 | CSP question (input) |
| §1.2 | Synthesized from OS objective |
| §2.1 | OS_Index.md lookup |
| §2.2 | OS §1-§5 (states, counters, signals) |
| §2.3 | OS §2 boundary (NOT statements) |
| §2.4 | OS event universe |
| §3.1 | OS §4 states (exact enum) |
| §3.2 | OS §4 transitions |
| §3.3 | OS §4 consequence analysis |
| §3.4 | OS timers + deadline analysis |
| §3.5 | States with no CSP action |
| §4.1 | OS transitions (exact) |
| §4.2 | OS §2 boundary |
| §5 | OS event universe (cross-OS) |
| §6 | §0.C breakage test |
| §6.2 | DIRECT action rollback |
| §7 | OS §2 + Constitution §11 |
| §8 | Per CSP question |
| §9 | Design principle |
| §10 | NEVER FILLED |
