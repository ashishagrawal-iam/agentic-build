# Cross-OS Audit Decisions — LOCKED
## April 6, 2026

---

## S1-C: ACS auto-writes-off on EXIT_COMPLETED
Option B. When Exit forces S6, ACS receives EXIT_COMPLETED, auto-writes-off any unresolved RETRIEVAL_PENDING devices, emits ASSET_LIABILITY_SETTLED, Payment records POST_EXIT_RECOVERABLE_DUE. Clean closure.

## S1-D: Enforcement does NOT consume custody patterns
Remove CUSTODY_PATTERN_UPDATED/BREACH/CLEAR from Enforcement Reads-From, ACS Writes-To (Enforcement row), and ESR consumer list. Custody is not an enforcement signal path. If custody becomes enforcement-relevant, route through Quality OS.

## S2-4: E05 is always true
E05=false is not a supported configuration. FPV investigations must always terminate. Add defensive terminal path as guard. Remove E05 as a configurable boolean — hardcode to true or remove the parameter.

---

## MECHANICAL FIXES (apply all)

- S1-A: Add QUAL_STATE_INSUFFICIENT_DATA handling to Enforcement, Compensation, Exit, CI. Add to ESR.
- S1-B: Exit OS Writes-To — change EXIT_INITIATED target from CL OS to CI OS.
- S1-E: ESR — change COMP_CONNECTION_CREDIT_ISSUED amount validation to "non-zero."
- S1-F: ESR — add correction_ref field to COMP_CONNECTION_CREDIT_ISSUED payload.
- S2-1: Add EVALUATION_CYCLE_CLOSED to Enforcement + Compensation Reads-From.
- S2-2: DAS — fix to canonical ENFORCEMENT_POSTURE_UPDATED name + 4-value enum (add TERMINATED).
- S2-3: Enforcement Writes-To — add CS and DAS as ENFORCEMENT_POSTURE_UPDATED consumers.
- S2-5: CI OS — add P101 <= E02 constraint reference.
- S2-6: Payment OS — add explicit credit_sequence ordering statement.
- S3-1: Same as S1-B (EXIT_INITIATED target fix).
- S3-2: D&A + ACS — add CL_DEACTIVATION_INITIATED canonical name to Reads-From.
- S3-3: ESR — add explicit event_version=2 to ASSET_LIABILITY_SETTLED header.

*Locked by founder. April 6, 2026.*
