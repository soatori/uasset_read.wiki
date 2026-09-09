# Data Models

**Status: current** (v2, `uasset_read 0.6.0-dev`).

`src/uasset_read/models/` (in the main repository) holds nine modules:
`asset_metadata.py`, `core.py`, `diagnostics.py`, `document.py`, `fallback.py`,
`ir_anim.py`, `object_model.py`, `payloads.py`, `properties.py` and a
docstring-only `__init__.py`. `__init__.py` re-exports
nothing — import the submodule you need.

Two boundaries matter when reading this page:

- `models/core.py` contains **UE serialization models** — direct dataclass
  mappings of the binary format, built by the `serializers/graph*.py` readers.
  It is not a presentation or IR layer.
- The v2 document model (`PackageDocument`, `ObjectRecord`, …) now also lives
  in `models/` (`document.py`, `object_model.py`); the former `v2/`
  subpackage referenced by older revisions of this page no longer exists. See
  [Document model](#document-model).

## Serialization Models — `models/core.py`

Current. Each class mirrors a UE type (per D-01: UE source naming is kept).

| Model | Description |
|-------|-------------|
| `FEdGraphPinType` | Blueprint pin type (category, subcategory, `container_type`, `is_map_key`/`is_map_value`, reference/const/weak flags, map terminal type fields) |
| `UEdGraphPin` | Complete `UEdGraphPin`: `pin_id`, `pin_name`, `direction`, `pin_type`, default values, raw and resolved link references, display flags, `owning_node_index`, `persistent_guid` |
| `UEdGraphNode` | `UEdGraphNode` base: `node_guid`, position, `node_comment`, `pins`, `class_name`, `node_data` |
| `UEdGraph` | Graph container: `graph_name`, `graph_class`, `schema`, `nodes`, `subgraphs` |
| `FMemberReference` | `member_parent`, `member_name`, `member_guid`, `b_self_context` |

Consumers: `serializers/graph.py`, `serializers/graph_node.py`,
`serializers/graph_pin.py` (construction) and
`parsers/property_types.py` (`FEdGraphPinType`).

## Property Models — `models/properties.py`

| Model | Description |
|-------|-------------|
| `PropertyTypeName` | Recursive `FPropertyTypeName` node with `child()` / `to_parts()` |
| `PropertyTag` | `FPropertyTag` (PROP-01): `name`, `type`, `size`, `array_index`, `flags`, `struct_guid`, `property_guid`, `bool_val`, `serialize_type`, `type_name`, `enum_type`, `struct_type`, `inner_type`, `key_type`, `value_type`, `tag_start_offset`, `value_start_offset`, `value_end_offset`, `size_exceeded` |
| `PropertyValue` | Base property value container: `name`, `type`, `value`, `array_index` |
| `StructValue` | StructProperty value (`struct_type`, `fields`, `raw_size`, `parse_status`) |
| `MapValue` | MapProperty value (`key_type`, `value_type`, `entries`) |
| `SetValue` | SetProperty value (`element_type`, `elements`) |
| `EnumValue` | EnumProperty value (`enum_type`, `value_name`) |
| `TextValue` | TextProperty value (`namespace`, `key`, `source_string`, `history_type`) |
| `DelegateValue` | DelegateProperty value (`object_ref`, `function_name`) |
| `SoftObjectPathValue` | Unified SoftObject / LazyObject / AssetObject result (`raw_kind`, `asset_path`, `sub_path`, `package_index`, `guid`, `index`, `error`) |

## Fallback Models — `models/fallback.py`

| Model | Description |
|-------|-------------|
| `FallbackReason` | `str` enum: `UNSUPPORTED_TYPE`, `UNSUPPORTED_STRUCT`, `PARSE_ERROR`, `PARTIAL_PARSE`, `MISSING_MAPPING`, `CUSTOM_PAYLOAD`, `SIZE_EXCEEDED` |
| `PropertyFallback` | Subclass of `PropertyValue` returned for unknown/corrupted properties instead of `None`; `kind == "unknown_property"`; the `from_tag(tag, reason, ...)` classmethod builds one from a `PropertyTag` (used by the `property_parser` fallback sites) |
| `StructFallback` | CUE4Parse-style `FStructFallback` equivalent with `to_dict()` (hex-limited raw data); `kind == "struct_fallback"` |

`parse_property_value()` returns `PropertyFallback` for any unregistered
property type name (via `PropertyFallback.from_tag`); `parsers/properties_v2.py`
normalizes both classes into the JSON value model.

## Diagnostics Models — `models/diagnostics.py`

| Model | Description |
|-------|-------------|
| `StructuredDiagnostic` | Stable-coded record: `code`, `severity`, `asset`, `stage`, `object_id`, `offset`, `raw_value`, `ue_version`, `fallback`, `message` |
| `Diagnostic` | `PackageDocument` channel record: `severity` (`info|warning|error|critical`), `code`, `message`, `stage`, `object_id`, `offset`, `size`, `effect`, `recoverable`; `to_dict()` drops `None` fields |
| `DIAGNOSTIC_CODE_*` constants | `DIAGNOSTIC_CODE_INVALID_SERIAL_SIZE`, `DIAGNOSTIC_CODE_INVALID_SERIAL_OFFSET`; other stable codes (e.g. `fstring_all_null`, `name_index_out_of_range`) are passed as literals to `_record_structured_diagnostic()` |

`DiagnosticSeverity` and `OffsetRangeDiagnostic` were deleted in the 2026-09
cleanup wave — severity is a plain string field now, and offset/range anomalies
are either raised (`ParseError`/`ExportBoundsExceeded`) or recorded as
stable-coded `StructuredDiagnostic`s.

These are the reader-layer diagnostics collected by `archive.py` (only
`_structured_diagnostics` is exposed, via `get_structured_diagnostics()`) and
`serializers/`. The v2 document carries its own, projection-facing record:
`models/diagnostics.Diagnostic` (same module, listed above), which is what the
JSON `diagnostics` arrays contain.

## Animation IR — `models/ir_anim.py` (current)

Animation IR is **live**: these dataclasses are imported by the current asset
type parsers `parsers/asset_types/anim_blueprint.py`, `anim_sequence.py`,
`anim_montage.py` and `anim_common.py`.

| Model | Maps |
|-------|------|
| `AnimBlueprintIR` | `UAnimBlueprintGeneratedClass` animation data (`target_skeleton`, `baked_state_machines`, `anim_notifies`, `sync_group_names`, graph asset/player-info/blend-option dicts, `anim_node_data`) |
| `AnimSequenceIR` | `UAnimSequence` metadata plus compressed-track sizes |
| `AnimMontageIR` | `UAnimMontage` blend/section/track/notify data |
| `AnimNotifyIR` | `FAnimNotifyEvent` (AnimTypes.h) |
| `BakedStateMachineIR` | `FBakedAnimationStateMachine` |
| `BakedStateIR` | `FBakedAnimationState` |
| `BakedTransitionIR` | `FAnimationTransitionBetweenStates` |
| `BakedExitTransitionIR` | `FBakedStateExitTransition` |

Do **not** read this as "IR is gone": only the graph/package IR layer was
removed. Animation IR is current.

## Asset Metadata Helpers — `models/asset_metadata.py`

Not dataclasses: `sanitize_asset_metadata()` recursively strips `bytes` values
and the conventional raw-payload keys `raw_bytes` / `raw_data`, and
`has_meaningful_metadata()` reports whether a projected value carries real
metadata. Used by `parsers/asset_types/property_metadata.py` so opaque byte
blobs never reach the document.

## Document Model

**Current** v2 model — the former `v2/` subpackage modules live in `models/`
(and `archive.py` / `package.py`) after the package-first flattening:

| Module | Classes |
|--------|---------|
| `models/document.py` | `PackageDocument` (`source`, `package`, `objects`, `relations`, `dependencies`, `diagnostics`, `summary`, `payloads`, `depth`, optional `package_trailer`/`data_resource_map`), `PackageInfo`, `Summary` |
| `models/object_model.py` | `ObjectRecord`, `ObjectStatus`, `CoverageEntry`, `ObjectRef`, `Region`, `Relation`, `Dependency`, `ROLES_ASSET` / `ROLES_GENERATED_CLASS` / `ROLES_CDO` |
| `models/diagnostics.py` | `Diagnostic`, `StructuredDiagnostic` |
| `models/payloads.py` | `PayloadDescriptor`, `extract_payload_bytes()` |
| `archive.py` | `Source` (Protocol), `SourceInfo`, `FileSource`, `MemorySource`, `SliceReader` |
| `parsers/properties_v2.py` | `normalize_property_bag()` — value-model projection |
| `package.py` | `PackageArchive`, `PackageBundle`, `FileSystemPackageProvider` — package + sidecar discovery (top-level module) |

`SourceInfo.kind` is typed `str` with the literal set `loose | pak | iostore |
memory`; only `loose` is produced today, so `pak`/`iostore`/`memory` are
**reserved, target-only** values. The `payloads` array in projected output is
always `[]` — payload extraction is deferred (`models/payloads.py`,
`agent_tools.extract_payload`, issue #627).

## Removed / Superseded Models

The following names appear in older revisions of this page and have **no class
or function definition anywhere in `src/`**. They are listed so readers can map
old notes to current code; none of them is available.

| Removed name | Current replacement |
|--------------|---------------------|
| `models/ir.py` — `PackageIR`, `ExportIR`, `GraphIR`, `NodeIR`, `PinIR`, the IR Builder and the renderer registry | Removed with the v1 pipeline. Graph data is projected by `serializers/blueprint_graph.py` + `parsers/asset_types/handlers_impl.py` |
| `K2NodeCallFunction`, `K2NodeEvent`, `K2NodeKnot`, `EdGraphNodeComment`, `K2NodeEnhancedInputAction`, `K2NodeFunctionEntry` | Not classes in the current code. Node readers are functions in `serializers/graph_node.py`: `read_k2node_call_function`, `read_k2node_event`, `read_k2node_knot`, `read_edgraph_node_comment`, `read_k2node_enhanced_input`, `read_k2node_functionentry` |
| `ParseResult`, `StatusInfo`, `ExportParseStatus` | `models/object_model.ObjectStatus` (`parse`: `complete|partial|opaque|failed`, `semantic`: `complete|partial|unavailable|not_requested`) plus `models/diagnostics.Diagnostic` |
| `OffsetRangeDiagnostic`, `DiagnosticSeverity` (deleted 2026-09 cleanup) | Stable-coded `StructuredDiagnostic` / document-channel `Diagnostic`; severity is a plain string |
| `BlueprintMetadata`, `BlueprintVariable`, `BlueprintFunction`, `BlueprintEvent`, `FunctionParameter`, `MulticastDelegate` | Blueprint semantics are produced by `handlers_impl.BlueprintFamilyHandler`; pin/variable types decode into `models/core.FEdGraphPinType` |
| `VectorValue`, `RotatorValue`, `ScaleValue` | Binary struct decoders in `parsers/binary_or_native_handlers.py` (`_decode_vector`, `_decode_rotator`, `_decode_quat`, …) return plain dicts such as `{"kind": "struct_binary_decoded", "struct_type": …, "fields": …}` — there is no transform model class |

**Related**: [[03-Core-Modules/Parsers|Parsers]] · [[03-Core-Modules/Serializers|Serializers]] · [[02-Architecture/IR|IR]]
