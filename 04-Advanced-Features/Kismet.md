# Kismet Instructions and Static Analysis

> **Status: current pipeline reference, refreshed 2026-10-29 at `dev-0.6.0@ecb61e88`.** Availability and completeness remain sample-specific.

## Existing implementation

`kismet/` contains the internal binary/script readers. The package pipeline attaches their results through `parsers/legacy_reader.py`; the current analysis modules are `parsers/blueprint/bytecode.py`, `control_flow.py`, and `correlation.py`.

Read packages through `parse_package_document(...)` and the normal v4 projector. Do not import historical v1 extractors or build another bytecode-to-report pipeline.

## Function facts

`project_function_analysis` in `parsers/blueprint/correlation.py` currently projects function identity/owner, expression count, entrypoint, `instructions`, `cfg`, `reads`, `writes`, `calls`, `native_fields`, `bytecode_status`, and diagnostics. Evidence is filtered by the normal/debug package projection. Confirm exact fields against source and schema before changing a consumer.

Calls and variable-access records contain provenance and resolution state. A parsed script or emitted CFG does not prove full behavioral recovery. Unknown opcodes, opaque tails, ambiguous targets, external implementations and absent node associations remain visible limits.

## Relation to editor graphs

Editor nodes may expand during compilation. Keep graph and bytecode evidence separate, linking only when the current identities/provenance justify it. Do not use function names or equal list positions to force a one-to-one association.

The current direction uses this existing analysis for minimal semantic improvements. There is no parser-side AI or C++/Verse code-generation target in this work. The prior page is preserved at `docs/designs/archive/2026-10-29-wiki-kismet-before-refresh.md` in the independent docs checkout.
