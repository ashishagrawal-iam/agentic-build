# Agentic Build

A structured repository for Wiom's Operating Standards (OS), reference architecture, and build specifications. This project serves as the single source of truth for all system governance documents used in agentic build workflows.

## Repository Structure

```
agentic-build/
├── README.md              # This file (living project overview)
├── STEPS.md               # Running log of all steps done
├── docs/                  # All reference documents
│   ├── os/                # 14 Operating Standard domains
│   │   ├── asset-custody/
│   │   ├── capability-intervention/
│   │   ├── capacity-coverage/
│   │   ├── compensation/
│   │   ├── connection-lifecycle/
│   │   ├── customer-access-entitlement/
│   │   ├── demand-allocation/
│   │   ├── enforcement/
│   │   ├── execution-tracker/
│   │   ├── exit/
│   │   ├── payments/
│   │   ├── quality/
│   │   ├── support-resolution/
│   │   └── visibility/
│   ├── esr/               # Execution Standard Reference (v2.19 LOCKED)
│   ├── spr/               # Service Provider Reference (v1.17 LOCKED)
│   ├── reference/         # Architecture reference docs + agent instructions
│   │   ├── OS_Index.md                        # Structured summaries of all 14 OS
│   │   ├── Module_Design_Template_v1_3.md     # Template for module design
│   │   ├── Constitution_v2_1.md               # Permission model + urgency logic
│   │   └── MODULE_TEMPLATE_AGENT_INSTRUCTIONS.md  # Agent operating procedure
│   ├── modules/           # Filled module designs (one folder per screen)
│   ├── architecture/      # System architecture, routing, L4 specs
│   ├── os-specs/          # OS implementation specs (CS, PS, XS)
│   ├── governance/        # Build execution instructions, testing standards
│   ├── config/            # System config (prompts, workflows)
│   ├── root/              # Root docs (vision, preamble, doctrines)
│   └── read-interface-docs/ # Read interface & API standards
└── skills/                # Skill files — how each task was accomplished
```

## Document Inventory

| Category | Count | Key Versions |
|----------|-------|-------------|
| OS Domains | 14 folders | Each with base (LOCKED) + amendments + build-specs |
| ESR | 1 | v2.19 LOCKED |
| SPR | 1 | v1.17 LOCKED |
| Architecture | 20+ docs | Navigation guide, routing, backend arch, L4 series |
| OS Specs | 3 | CS v2.1, PS v1.5, XS v1.0 (all DRAFT) |
| Governance | 12+ docs | Build instructions, testing, amendment process |
| Reference | 6 docs | Architecture rationale, rule placement, taxonomy |
| OS Index | 1 | Structured summaries of all 14 OS (§1-§5) |
| Module Template | 1 | v1.3 LOCKED — 10-section module design template |
| Constitution | 1 | v2.1 — Actor model, permission layers, urgency logic |
| Agent Instructions | 1 | Module Template Agent operating procedure |
| Total Files | 138 | |

## Module Template Agent

Automated agent for filling Module Design Template v1.3 from OS truth.

**How to use:**
1. Provide: screen name + CSP questions
2. Agent maps questions → OS ownership via OS_Index
3. Loads only relevant OS docs (Primary + Secondary)
4. Fills template §0–§9 (exact OS enums, no invention)
5. Output: `/docs/modules/{screen-name}/module-design.md`

See `docs/reference/MODULE_TEMPLATE_AGENT_INSTRUCTIONS.md` for full procedure.

## Workflow

Every task performed in this project produces:
1. The actual work output
2. An entry in `STEPS.md` logging what was done
3. A skill file in `skills/` documenting how it was accomplished

## Repo

- **GitHub**: https://github.com/satyamdarmora/agentic-build (private)
- **Created**: 2026-04-05
