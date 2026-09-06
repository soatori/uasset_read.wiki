# Kismet Decompilation

> **Status: current.** `kismet/` is implemented and is wired into the v2
> package pipeline: `v2/package/legacy.py` imports
> `extract_kismet_decompiled` from `kismet/decompile_bridge.py`, and
> `BlueprintFamilyHandler` surfaces the result as `semantic.functions`. It is
> covered by `tests/test_blueprint_decode.py in the main repository`.
> Kismet decompilation is **not** a planned or unmigrated feature.

`kismet/` is an internal package: it is not part of `uasset_read.__all__`
(`__all__` is `__version__`, `LogConfig`, `parse_package_document`,
`ParseError`, `FArchive`). Reach it through `parse_package_document(...,
depth="decode")` or `python -m uasset_read file.uasset --depth decode`.

## Module Structure

Real contents of `src/uasset_read/kismet/` (verified against the tree):

```
kismet/
├── archive.py              # FKismetArchive(FArchive) — bytecode archive reader
├── body_builder.py         # function body construction (structured blocks, for-loops)
├── bytecode_extractor.py   # extract + parse bytecode from exports
├── decompile_bridge.py     # extract_kismet_decompiled — the v2 entry point
├── jump_analyzer.py        # jump/call target analysis
├── native_fields.py        # FField/UFunction native field reader
├── property_pointer.py     # property pointer resolution
├── result.py               # KismetDecompiledResult, infer_bytecode_confidence
├── tokens.py               # EExprToken definitions
├── translator.py           # MathFunctionCleaner, KismetTranslator (AST → C++ text)
├── ufunction_reader.py     # serialized UFunction script reader (#77)
├── value_types.py          # value type definitions
└── expressions/            # 15 expression modules + __init__
    ├── assignments.py      # EX_LetBase, EX_Let, ...
    ├── base.py             # KismetExpression (abstract base)
    ├── casts.py            # EX_CastBase, EX_Cast, ...
    ├── containers.py
    ├── context.py          # EX_Context, EX_InterfaceContext, EX_StructMemberContext
    ├── control_flow.py     # EX_Jump, EX_JumpIfNot, EX_Return, switches
    ├── delegates.py
    ├── functions.py        # EX_FinalFunction, ...
    ├── literals.py
    ├── rtfm.py
    ├── special.py
    ├── string_consts.py
    ├── structs.py
    ├── variables.py        # EX_VariableBase, ...
    └── vector_consts.py
```

Removed from earlier versions of this page: `diagnostics.py`,
`function_resolver.py`, `pipeline.py` and `semantic.py` **do not exist** in
`kismet/`, and `decompile_bridge.py` (the actual v2 entry point) was missing
from the listing.

## API (internal, verified signatures)

```python
# kismet/decompile_bridge.py
def extract_kismet_decompiled(
    path: str,
    archive: "FArchive",
    summary,
    name_map: List[str],
    import_map,
    export_map,
    tolerant: bool = True,
) -> List[KismetDecompiledResult]: ...

# kismet/bytecode_extractor.py
def parse_bytecode_stream(
    bytecode_bytes: bytes,
    name_map: list[str],
    summary: "PackageFileSummary | None" = None,
    *,
    bytecode_buffer_size: int = 0,
    tolerant: bool = False,
) -> list[KismetExpression]: ...
```

Earlier versions of this page listed `decompile_uasset(path, tolerant)` and
`extract_bytecode_bytes(archive, export, summary, name_map, import_map,
export_map)`; **neither name exists anywhere in `src/`** and neither example
would run.

Tolerant behaviour is a documented contract of the bridge, not an accident: a
per-function failure yields an empty result for that function and never aborts
the parse.

## Result model

`KismetDecompiledResult` (`kismet/result.py`) fields:

| Field | Notes |
| --- | --- |
| `function_name` | e.g. `ExecuteUbergraph_MyBP` |
| `signature` | e.g. `void ExecuteUbergraph_MyBP(int32 EntryPoint)` |
| `cpp_code` | multi-line indented C++-style pseudocode |
| `expressions` | raw `KismetExpression` list, for debugging |
| `bytecode_source`, `bytecode_status` | provenance / outcome of the bytecode read |
| `translation_status` | outcome of the AST → text step |
| `parameters`, `return_type`, `native_signature` | native-signature data when available |
| `local_variables` | declared `[{name, type}]` but **currently unpopulated** (source comment) |
| `error_code` | `str | None` |

`infer_bytecode_confidence(bytecode_status="unknown",
logic_source="current_asset")` classifies a function body's confidence;
`logic_source` may be `"graph_topology"`.

## How it reaches the v2 document

1. `v2/package/legacy.py` calls `extract_kismet_decompiled(...)` and keys each
   result to its owning graph export via `_resolve_graph_owner(...)`.
2. `BlueprintFamilyHandler` emits, at decode depth,
   `semantic.functions[] = [{function_name, signature, cpp_code,
   bytecode_status, translation_status}]`.
3. A coverage entry `blueprint.kismet` (or `anim_blueprint.kismet`) is appended
   with `status="present"` and `detail` built as `f"{len(kismet)} functions"`
   (`v2/handlers.py:1168`) — e.g. `export:1` of
   `tests/samples/BP_CombatCharacter.uasset` at `depth="decode"` yields
   `feature="blueprint.kismet"`, `status="present"`, `detail="3 functions"`.

Note the name collision, which is real and verified:
`semantic.declaration.functions` is the **declared** graph-function list
(`{id, name}`), while `semantic.functions` is the **decompiled Kismet** list.

## Expression hierarchy

```
KismetExpression (kismet/expressions/base.py)
├── EX_VariableBase   → variables.py
├── EX_LetBase        → assignments.py (EX_Let, ...)
├── EX_FinalFunction  → functions.py
├── EX_CastBase       → casts.py (EX_Cast, ...)
└── context.py        → EX_Context, EX_InterfaceContext, EX_StructMemberContext
```

`EX_ContextBase` does not exist: `context.py` defines the three concrete
classes above directly on `KismetExpression`. `EX_LetBool` / `EX_LetDelegate`
and `EX_DynamicCast` / `EX_ClassContext` are not defined as named classes and
were removed from this diagram.

## Key Design

- **Two-phase translation** — bytecode → `KismetExpression` AST → C++-style text
  (`bytecode_extractor.py`, then `translator.py`).
- **`MathFunctionCleaner`** (`translator.py:27`) — rewrites generated-looking
  calls such as `Add_IntInt(a, b)` into operator form.
- **`KismetTranslator`** (`translator.py:466`) — AST → text.
- **Jump analysis first** (`jump_analyzer.py`) so structured blocks can be
  re-emitted by `body_builder.py`.

Removed claim: **“BPGC fallback — UE5 baked bytecode”**. There is no baked-
bytecode fallback in `src/`. The string `BPGC` occurs only in comments in
`serializers/object_resources.py`, where it abbreviates
*BlueprintGeneratedClass* — not a decompiler path.

## UFunction Reader (#77)

`ufunction_reader.py` decodes serialized UFunction scripts from native
`Function`/`UFunction` exports:

- **Serialization-control prefix** — gated on
  `summary.file_version_ue5 >= UE5_SERIALIZATION_CONTROL_VERSION`, where
  `UE5_SERIALIZATION_CONTROL_VERSION = 1011` (`ufunction_reader.py:41`).
- **Tagged-property navigation** with versioned FField layouts
  (`native_fields.py`, `property_pointer.py`).
- **Export-boundary cross-checking** against export metadata.
- **Cooked FField skip** for editor-saved assets.

Custom-version lookups use two GUIDs that are **defined in `versioning.py`, not
in this module** (they are imported into `ufunction_reader.py`):

```
versioning.py:28  FRAMEWORK_GUID = "3f74fccf8044b043df14919373201d17"
versioning.py:29  CORE_GUID      = "3cc15e37fb48e406f08400b57e712a26"
```

## Limits

Kismet output is bounded like the rest of the decode path; see [[04-Advanced-Features/Graph|Graph]] for the
graph/node/pin caps. Deprioritised: there is no per-function byte budget, and
`cpp_code` is emitted whole.

## Related

[[04-Advanced-Features/Blueprint|Blueprint]] · [[04-Advanced-Features/Graph|Graph]] · [CPP-Generator](CPP-Generator)
