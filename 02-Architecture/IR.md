# IR (Intermediate Representation)

> **Status: superseded as a layer, with one live exception.** The graph IR layer this page documented — `PackageIR`, `ExportIR`, `GraphIR`, `NodeIR`, `PinIR`, plus `models/ir.py` and `ir_builder.py` — **has no class definitions and no module in `src/` any more**; it was deleted with the v1 pipeline. There is no IR Builder converting "serialization models to presentation models", and no renderer consuming an IR. What survives is (a) the serialization models, (b) the animation IR in `models/ir_anim.py`, and (c) the v2 object model that replaced graph IR. Do not treat the hierarchy below as current.

## What replaced graph IR (current)

v2 projects binary → object records → output document, with no presentation-IR hop:

```
PackageDocument                      models/document.py
├── PackageInfo, Summary             models/document.py (SourceInfo lives in archive.py:751)
└── ObjectRecord[]                    models/object_model.py
    ├── ObjectStatus                  parse / semantic state
    ├── CoverageEntry[]                feature-level present|partial|missing|unsupported
    ├── Region                         serial_region offset+size
    ├── semantic: dict                 filled by run_handlers()   parsers/asset_types/handlers_impl.py
    └── properties / properties_summary
```

`ObjectRecord` is the model class; its wire shape is the schema def `ObjectEntry` in `docs/designs/contract/package_document_v2.schema.json` in the main repository. Verified field lists:

- `ObjectRecord`: `id, table_index, name, class_name, class_ref, outer_ref, super_ref, template_ref, flags, roles, serial_region, status, properties, semantic, coverage`
- `PackageDocument`: `source, package, objects, relations, dependencies, diagnostics, summary, payloads, depth` (plus optional `package_trailer` / `data_resource_map`)

Where the old hierarchy used to carry structure, v2 carries typed references: relations are `Relation` with a 10-value `kind` enum (`outer_of, class_of, generated_class_of, default_object_of, template_of, super_of, depends_on, preload_of, references, parent_class`), and cross-references are resolved into `ObjectRef`/`class_ref`/`outer_ref`/`super_ref`/`template_ref` on the record rather than during an IR build pass.

## Live IR-style layer: animation IR (current)

`src/uasset_read/models/ir_anim.py` is present and imported by four current asset-type parsers. It defines:

| Class | Consumed by |
|-------|-------------|
| `AnimBlueprintIR` | `parsers/asset_types/anim_blueprint.py` |
| `AnimSequenceIR` | `parsers/asset_types/anim_sequence.py` |
| `AnimMontageIR` | `parsers/asset_types/anim_montage.py` |
| `AnimNotifyIR` | `parsers/asset_types/anim_common.py` (+ the three above) |
| `BakedStateMachineIR`, `BakedStateIR`, `BakedTransitionIR`, `BakedExitTransitionIR` | `parsers/asset_types/anim_blueprint.py` |

So "all IR has been removed" is **false**: animation IR is current, graph IR is not.

## Serialization models (current)

`models/core.py` holds direct mappings of the UE binary format — Blueprint pins, nodes, graph containers, member references — preserving UE native types (`int` direction, nested `FEdGraphPinType` objects). The serializers layer constructs them when reading from the archive. Its former companion `models/ir.py` (str-typed presentation models) no longer exists; `models/core.py`'s own module docstring records that removal.

`_guid_hex()` in `parsers/asset_types/handlers_impl.py:1125` keeps the old GUID normalization rule alive inside v2: a decoded Guid struct (`A`/`B`/`C`/`D` int32 fields) serialises to 32 lowercase hex characters. (`constants.format_guid_bytes` is the separate raw-bytes formatter, uppercase.)

## UFunction script failure contract (current form)

The failure diagnostics described below under *#77* used field names that **do not exist** in `src/` (`parse_status` on an IR node, `failure_reason`, `ExportParseStatus`). The real, current contract lives in `kismet/ufunction_reader.py`:

```python
class FunctionScriptReadResult:            # ufunction_reader.py:90
    status: Literal["extracted", "no_script", "failed"]
    serialized_script: bytes
    bytecode_buffer_size: int
    serialized_script_size: int
    native_fields: list[NativeFieldDeclaration]
    failure: FunctionScriptFailure | None

class FunctionScriptFailure:               # ufunction_reader.py:53
    error_code, error_message, function_name, export_index,
    class_name, package_offset, export_offset, bytecode_buffer_size
```

Per-function decompilation output is `KismetDecompiledResult` (`kismet/result.py:51`) — `function_name, signature, local_variables, expressions, expressions, bytecode_source, bytecode_status, bytecode_status only, parameters, return_type` — with provenance classified by `infer_bytecode_confidence(bytecode_status, logic_source)` (`kismet/result.py:32`) and validated by `_validate_bytecode_status()`. Partial results are still preserved when a script cannot be decoded; the vocabulary above is what to cite, not `parse_status`/`failure_reason`.

`local_variables` is documented in the dataclass as *currently unpopulated* — do not present it as filled.

## Historical: the deleted graph IR hierarchy (superseded)

The structure below is the v1 hierarchy, retained only for recognition. **None of these class names have definitions in `src/`**, and there is no `models/ir.py` or `ir_builder.py`:

```
PackageIR                        (deleted)
├── PackageHeaderIR              (deleted)
├── ExportIR[]                   (deleted)
│   ├── ExportRawIR              (deleted)
│   ├── GraphIR[]                (deleted)
│   │   ├── NodeIR[]             (deleted)
│   │   │   └── PinIR[]          (deleted)
│   ├── BlueprintIR              (deleted — the live AnimBlueprintIR is unrelated)
│   │   ├── VariableIR[]         (deleted)
│   │   ├── BlueprintFunctionIR[] (deleted)
│   │   └── BlueprintEventIR[]   (deleted)
│   └── DecompiledFunctionIR[]   (deleted)
│       └── ExecutionChainIR[]   (deleted)
├── ImportIR[]                   (deleted)
├── LinkerSummaryIR              (deleted)
├── HexViewEntryIR[]             (deleted — the `HexViewEntry` class was removed too, with the whole hex-view recording chain, 2026-09)
└── DebugIR                      (deleted)
```

`build_package_ir()` / `ir_builder.py` (which resolved `FPackageIndex` cross-references and normalised GUIDs) is gone with it; cross-reference resolution now happens while building `ObjectRecord`s, and GUID formatting in `_guid_hex()`. The "renderer isolation — renderers never access `ParseResult`" principle is doubly obsolete: `renderers/` is deleted and `ParseResult` does not exist in `src/`.

**Related**: [[02-Architecture/Pipeline|Pipeline]] · [[06-Output/Renderers|Renderers]] · [[03-Core-Modules/Models|Models]]
