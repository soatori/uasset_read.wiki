# Data Models

**Status: current** (v2, `uasset_read 0.6.0-dev`).

`src/uasset_read/models/` (in the main repository) holds seven modules:
`asset_metadata.py`, `core.py`, `diagnostics.py`, `fallback.py`, `ir_anim.py`,
`properties.py` and a docstring-only `__init__.py`. `__init__.py` re-exports
nothing — import the submodule you need.

Two boundaries matter when reading this page:

- `models/core.py` contains **UE serialization models** — direct dataclass
  mappings of the binary format, built by the `serializers/graph*.py` readers.
  It is not a presentation or IR layer.
- The v2 document model (`PackageDocument`, `ObjectRecord`, …) does **not** live
  here; it lives in `src/uasset_read/v2/`. See
  [Document model (outside `models/`)](#document-model-outside-models).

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
| `PropertyFallback` | Subclass of `PropertyValue` returned for unknown/corrupted properties instead of `None`; `kind == "unknown_property"` |
| `StructFallback` | CUE4Parse-style `FStructFallback` equivalent with `to_dict()` (hex-limited raw data); `kind == "struct_fallback"` |

`parse_property_value()` returns `PropertyFallback` for any unregistered
property type name; `v2/properties.py` normalizes both classes into the JSON
value model.

## Diagnostics Models — `models/diagnostics.py`

| Model | Description |
|-------|-------------|
| `DiagnosticSeverity` | Enum: `INFO`, `WARNING`, `ERROR`, `CRITICAL` |
| `OffsetRangeDiagnostic` | Offset/range anomaly record with `to_dict()` and `is_structural()` |
| `StructuredDiagnostic` | Stable-coded record: `code`, `severity`, `asset`, `stage`, `object_id`, `offset`, `raw_value`, `ue_version`, `fallback`, `message` |
| `DIAGNOSTIC_CODE_*` constants | `name_index_out_of_range`, `fstring_all_null`, `fstring_length_exceeds_limit`, `invalid_serial_size`, `invalid_serial_offset`, `unknown_serialization_control_bits` |

These are the reader-layer diagnostics collected by `archive.py` and
`serializers/`. The v2 document carries its own, projection-facing record:
`v2/diagnostics.Diagnostic` (`severity`, `code`, `message`, `stage`,
`object_id`, `offset`, `size`, `effect`, `recoverable`), which is what the JSON
`diagnostics` arrays contain.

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

## Document Model (outside `models/`)

**Current** v2 model — `src/uasset_read/v2/`:

| Module | Classes |
|--------|---------|
| `v2/document.py` | `PackageDocument` (`source`, `package`, `objects`, `relations`, `dependencies`, `diagnostics`, `summary`, `depth`), `PackageInfo`, `Summary` |
| `v2/object_model.py` | `ObjectRecord`, `ObjectStatus`, `CoverageEntry`, `ObjectRef`, `Region`, `Relation`, `Dependency`, `ROLES_ASSET` / `ROLES_GENERATED_CLASS` / `ROLES_CDO` |
| `v2/diagnostics.py` | `Diagnostic` |
| `v2/source.py` | `Source` (Protocol), `SourceInfo`, `FileSource`, `MemorySource`, `SliceReader` |
| `v2/properties.py` | `normalize_property_bag()` — value-model projection |
| `package.py` | `PackageArchive`, `PackageBundle`, `FileSystemPackageProvider` — package + sidecar discovery (top-level module, not part of `models/`) |

`SourceInfo.kind` is typed `str` with the literal set `loose | pak | iostore |
memory`; only `loose` is produced today, so `pak`/`iostore`/`memory` are
**reserved, target-only** values. The `payloads` array in projected output is
always `[]` — payload extraction is deferred (`v2/payloads.py`, issue #621).

## Removed / Superseded Models

The following names appear in older revisions of this page and have **no class
or function definition anywhere in `src/`**. They are listed so readers can map
old notes to current code; none of them is available.

| Removed name | Current replacement |
|--------------|---------------------|
| `models/ir.py` — `PackageIR`, `ExportIR`, `GraphIR`, `NodeIR`, `PinIR`, the IR Builder and the renderer registry | Removed with the v1 pipeline. Graph data is projected by `v2/blueprint_graph.py` + `v2/handlers.py` |
| `K2NodeCallFunction`, `K2NodeEvent`, `K2NodeKnot`, `EdGraphNodeComment`, `K2NodeEnhancedInputAction`, `K2NodeFunctionEntry` | Not classes in the current code. Node readers are functions in `serializers/graph_node.py`: `read_k2node_call_function`, `read_k2node_event`, `read_k2node_knot`, `read_edgraph_node_comment`, `read_k2node_enhanced_input`, `read_k2node_functionentry` |
| `ParseResult`, `StatusInfo`, `ExportParseStatus` | `v2/object_model.ObjectStatus` (`parse`: `complete|partial|opaque|failed`, `semantic`: `complete|partial|unavailable|not_requested`) plus `v2/diagnostics.Diagnostic` |
| `BlueprintMetadata`, `BlueprintVariable`, `BlueprintFunction`, `BlueprintEvent`, `FunctionParameter`, `MulticastDelegate` | Blueprint semantics are produced by `v2/handlers.BlueprintFamilyHandler`; pin/variable types decode into `models/core.FEdGraphPinType` |
| `VectorValue`, `RotatorValue`, `ScaleValue` | Binary struct decoders in `parsers/binary_or_native_handlers.py` (`_decode_vector`, `_decode_rotator`, `_decode_quat`, …) return plain dicts such as `{"kind": "struct_binary_decoded", "struct_type": …, "fields": …}` — there is no transform model class |

**Related**: [[03-Core-Modules/Parsers|Parsers]] · [[03-Core-Modules/Serializers|Serializers]] · [[02-Architecture/IR|IR]]
