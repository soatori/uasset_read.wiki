# Kismet Instructions and Static Analysis

> **Status: current pipeline reference for the v0.6.4 candidate.** Availability and completeness remain sample-specific.

## Existing implementation

`kismet/` contains the internal binary/script readers. `EXPR_CLASS_MAP` in `kismet/expressions.py` dispatches 100 expression tokens. The package pipeline attaches their results through `parsers/legacy_reader.py`; the current analysis modules are `parsers/blueprint/bytecode.py`, `control_flow.py`, and `correlation.py`.

Read packages through `parse_package_document(...)` and the normal v4 projector. Do not import historical v1 extractors or build another bytecode-to-report pipeline.

## Function facts

`project_function_analysis` in `parsers/blueprint/correlation.py` currently projects function identity/owner, expression count, entrypoint, `instructions`, `cfg`, `reads`, `writes`, `calls`, `native_fields`, `function_flags`, `bytecode_status`, and diagnostics. Evidence is filtered by the normal/debug package projection. Confirm exact fields against source and schema before changing a consumer.

Calls and variable-access records contain provenance and resolution state. A parsed script or emitted CFG does not prove full behavioral recovery. Unknown opcodes, opaque tails, ambiguous targets, external implementations and absent node associations remain visible limits.

Debug tracers (`EX_Tracepoint`, `EX_WireTracepoint`) are emitted as ordinary instructions and account for roughly 45–55% of instruction counts on tracked samples; filter them by `opcode` when counting real logic.

## v0.6.4 control flow and declarations

- `EX_PopExecutionFlow` ends its block with an unknown jump. For
  `EX_PopExecutionFlowIfNot`, the false branch has an unknown target and the
  true branch continues to the next block when available. The original
  `EX_PushExecutionFlow` operand remains available in the instruction IR.
- A legal empty UFunction script can still have native `FunctionFlags`.
  `confirmed_no_script` explains the empty body; a short Flags tail is reported
  separately as `UFUNCTION_FLAGS_UNAVAILABLE`.
- Projected parameter types retain native const/reference qualifiers. The
  Combat fixtures pin the `in` parameter `const FHitResult& Hit` on `OnLanded`.

## Relation to editor graphs

Editor nodes may expand during compilation. Keep graph and bytecode evidence separate, linking only when the current identities/provenance justify it. Do not use function names or equal list positions to force a one-to-one association.

`instructions[].source_node_id` is always null (`source_node_reason: "debug_mapping_unavailable"`): the only node↔code mapping UE builds (`FBlueprintDebugData`) lives behind `WITH_EDITORONLY_DATA` with no `UPROPERTY` and is never written by `UBlueprintGeneratedClass::Serialize` (UE 5.8.1 source), so no package contains it. To align the two views, address pins by the (node id, pin guid) pair — pin guids repeat across copied nodes within a graph, so a bare guid is not unique.

The current direction uses this existing analysis for minimal semantic improvements. There is no parser-side AI or C++/Verse code-generation target in this work. The prior page is preserved at `docs/designs/archive/2026-10-29-wiki-kismet-before-refresh.md` in the independent docs checkout.
