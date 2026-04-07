# OS Index Build
## SKILL.md — Version 1.0

Conforms to AGENT_STACK_FORMAT.md §5.4 (9-section skill format).

---

## Purpose

Sequentially process each locked OS document: locate §1-§5 via header search, read targeted sections, extract into the 5-field template, and append to the growing index file.

---

## When

Executes once per agent run. Processes all OS documents in the human-provided file list, one at a time.

---

## Required Inputs

| Input | Why |
|---|---|
| Human-provided list of OS file paths | Files to process |
| CONTEXT.md §5-Field Extraction Template | Template for each entry |
| CONTEXT.md §Section Header Variants | Header patterns to search |
| ESR document (optional) | Clarifies event/term context during extraction |

---

## Framework

```
Step 1: Initialize index file
  → Create output markdown file with header:
     "# OS Index\n\nStructured summaries of all [N] Operating Standards (§1–§5 only).\nGenerated: [date]"
  → N = count of files in human-provided list
  → Output: index_file (header only), total_os_count

Step 2: Begin sequential loop (for each OS file in list)
  → Load ONE OS file path. Do not load any other OS file.
  → Output: current_file_path, current_os_number

Step 3: Detect document type
  → Grep for section header patterns: §1/§2/§3/§4/§5, Section 1-5, S1-S5
  → IF zero matches for any §1-§5 equivalent → check if meta-document
  → IF meta-document (no standard structure) → K3 fires. Log. Skip to Step 9.
  → IF missing some but not all §1-§5 → K2 fires. ABORT for this OS.
  → Output: header_locations (line numbers per section), document_type (STANDARD / META / PARTIAL)

Step 4: Validate locked status
  → Grep for "LOCKED" in document header/metadata
  → IF not found → K1 fires. ABORT.
  → Output: version_string, locked_status

Step 5: Extract §1 — Objective
  → Read from §1 header to §2 header (using line numbers from Step 3)
  → Condense to 1-2 sentences: what problem it solves, what it produces
  → Do not interpret — restate from OS text
  → Output: objective_text

Step 6: Extract §2 — Scope
  → Read from §2 header to §3 header
  → Capture: what's in scope, key capabilities, explicit out-of-scope items
  → Output: scope_text

Step 7: Extract §3 — Primitives
  → Read from §3 header to §4 header
  → List P/E/F/S primitives with brief implementation note from OS
  → Output: primitives_text

Step 8: Extract §4 — States
  → Read from §4 header to §5 header
  → Capture: state names, key transitions, terminal states
  → Output: states_text

Step 9: Extract §5 — Key Parameters
  → Read from §5 header to end of section (next major header or EOF)
  → Read up to 60 lines after header to capture full parameter tables
  → Capture: parameter IDs with defaults where available
  → Output: parameters_text

Step 10: Assemble entry
  → Format using 5-field template from CONTEXT.md
  → Number: current_os_number
  → Verify line count ≤ 20. IF over → compress scope and parameters (most verbose fields).
     Do not drop any of the 5 fields.
  → Output: formatted_entry, entry_line_count

Step 11: Append to index
  → Append horizontal rule + formatted_entry to index_file
  → Do not rewrite the file — append only
  → Output: updated_index_file

Step 12: Loop or finish
  → IF more OS files in list → return to Step 2 with next file
  → IF all processed → proceed to Step 13

Step 13: Final verification
  → Count entries in index_file
  → Compare to total_os_count minus skipped meta-documents
  → IF mismatch → FAIL (C1)
  → Output: final_index_file, entries_count, skipped_count
```

---

## Rules

R1: IF section header uses `§` format → match on `§1`, `§2`, `§3`, `§4`, `§5`.
R2: IF section header uses `Section` format → match on `Section 1`, `Section 2`, etc.
R3: IF section header uses `S` format → match on `S1`, `S2`, etc.
R4: IF no §1-§5 headers found and document appears to be a meta-document → K3 SKIP. Log: "META_DOCUMENT_SKIPPED: [filename]".
R5: IF some §1-§5 headers found but not all → K2 ABORT. Log: "PARTIAL_SECTIONS: [filename] missing [sections]".
R6: IF "LOCKED" not found in document → K1 ABORT. Log: "UNLOCKED_OS: [filename]".
R7: IF entry exceeds 20 lines after assembly → compress scope and parameters text. Never drop a field.
R8: IF §5 parameters extend beyond 60 lines after header → capture first 60 lines only. Log: "PARAMETERS_TRUNCATED: [filename]".
R9: IF ESR provided and OS references an event → include ESR event name in extraction. IF ESR not provided → use event name as written in OS.
R10: IF OS uses terminology not in ESR → use OS terminology as-is. OS is SOURCE_OF_TRUTH.

---

## Output

Single markdown file — the OS Index. Structure:

```
# OS Index

Structured summaries of all [N] Operating Standards (§1–§5 only).
Generated: [date]

---

## 1. {OS Name} ({version} LOCKED)

**Objective:** ...
**Scope:** ...
**Primitives:** ...
**States:** ...
**Key Parameters:** ...

---

## 2. {OS Name} ({version} LOCKED)
...
```

---

## Fail Conditions

| Condition | Severity | Action |
|---|---|---|
| OS not locked | S1 | STOP (K1) |
| OS missing §1-§5 sections (partial) | S1 | STOP (K2) |
| Meta-document detected | S3 | WARN — skip and log (K3) |
| Entry count mismatch (index vs input minus skips) | S1 | STOP (C1) |
| Entry missing any of 5 fields | S1 | STOP (C2) |
| Entry exceeds 20 lines after compression | S2 | FLAG (C3) |
| Content not traceable to OS | S1 | STOP (C4, K4) |
| Content from outside §1-§5 | S1 | STOP (C5) |
| STRUCTURAL decision without AUTHORITY in LOG.md | S1 | STOP (per §8.2, §12.4) |

---

## Does Not Do

- Does not discover OS files — human provides the file list
- Does not read beyond §1-§5 of any OS
- Does not hold multiple OS files in context simultaneously
- Does not interpret or infer beyond OS text
- Does not modify any input OS document
- Does not perform module mapping (downstream agent)
- Does not create API contracts (downstream agent)
- Does not rewrite the index file — only appends

---

## Traceability

| Implements | Source |
|---|---|
| MUST USE /os-index-build/ | AGENT_SPEC.md §Constraints |
| 5-field template | AGENT_SPEC.md §Output Format, human answer (Layer 2) |
| 20-line max | AGENT_SPEC.md §Measure #3, human answer (Layer 2) |
| One OS at a time | AGENT_SPEC.md §Constraints, human answer (Layer 2) |
| §1-§5 only | AGENT_SPEC.md §Constraints, human answer (Layer 2) |
| Append incrementally | AGENT_SPEC.md §Constraints, human answer (Layer 2) |
| Grep-then-Read technique | Human answer (Layer 3, option A confirmed) |
| Section header variants | Human answer (Layer 3, "yes to all variants") |
| Skip meta-documents | Human answer (Layer 2, K3 confirmed as SKIP) |
| §7.5 — "you decide" is not permission | AGENT_STACK_FORMAT.md §7.5 |
| §12.4 — decision authority rule | AGENT_STACK_FORMAT.md §12.4 |

---

*OS Index Build — SKILL.md v1.0*
