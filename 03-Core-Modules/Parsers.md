# Property Parsers

**Status: current** (`uasset_read 0.6.4`, package-first).

`src/uasset_read/parsers/` (in the main repository) implements the tagged
property stream reader: one dispatcher, 26 property type reader functions
covering the 43 property type names registered in `_get_parse_functions()`,
a custom property registry, a per-class handler registry, `BinaryOrNative`
struct handlers and tolerant skip logic.

`parsers/__init__.py` is a docstring only — it re-exports nothing. Import the
submodule you need, e.g. `from uasset_read.parsers.property_parser import
parse_property_value`.

## Module Layout

```
parsers/
├── __init__.py                    # Docstring only; no re-exports
├── property_parser.py             # parse_property_value(), 26 parse_*_property readers,
│                                  #   read_validated_count_tolerant, make_enum_value, extract_inner_from_tag
├── binary_or_native_handlers.py   # BINARY_OR_NATIVE_HANDLERS + struct binary decoders
├── legacy_reader.py               # LegacyPackageReader — the v2 binary parse loop
├── pak_reader.py                  # Traditional .pak index reader; serves plain (uncompressed/unencrypted) entries
├── properties/                    # Tagged and unversioned property readers
│   ├── tagged.py                  # parse_properties_from_export() — the tagged property stream loop
│   └── unversioned.py             # UnversionedHeader/UnversionedFragment (mapping-driven path)
├── blueprint/                     # Blueprint domain decoders: bytecode.py, control_flow.py, correlation.py, graph.py
├── material/                      # Material expression graph decoding: graph.py
└── asset_types/                   # Semantic handlers
    ├── __init__.py                # Docstring only; coverage: tests/capability_matrix.json + tests/test_samples.py
    ├── handlers_impl.py           # Handler classes (20 classes; 21 registered instances)
    └── registry.py                # Single owner for registration and domain dispatch: _SupportsClasses, register_handler, run_handlers(), DomainResult
```

The file list mirrors `git ls-files src/uasset_read/parsers`; this wiki has no
CI, so re-check it after renames (the annotations are hand-written).

**Superseded**: `class_serialization_strategy.py`, `asset_registry_parser.py`
and `asset_types/material.py` (the "Material IR expression builder") are not
present in `src/` and were never part of the v2 layout. Material and
AssetRegistry handling lives elsewhere: `Material` is projected through the
`MaterialHandler` family in `asset_types/handlers_impl.py`, and the AssetRegistry
*offset* is only read as a header field in `serializers/package_summary.py`.

## Property Type Dispatch

`parse_property_value()` (`property_parser.py:284`) looks the tag type up in the
cached `_get_parse_functions()` (43 property type names -> 26 reader functions) and
invokes the reader with the positional args declared in `_ARGS_OVERRIDES`
(defaults in `_ARGS_DEFAULT`).

| Reader (`property_parser.py`) | Property type names |
|------------------------------|---------------------|
| `parse_bool_property` | `BoolProperty` |
| `parse_int_property` | `IntProperty`, `Int8Property`, `Int16Property`, `Int64Property`, `ByteProperty` |
| `parse_uint16_property` | `UInt16Property` |
| `parse_uint32_property` | `UInt32Property` |
| `parse_uint64_property` | `UInt64Property` |
| `parse_float_property` | `FloatProperty` |
| `parse_double_property` | `DoubleProperty` |
| `parse_str_property` | `StrProperty`, `Utf8StrProperty`, `AnsiStrProperty`, `VerseStringProperty` |
| `parse_name_property` | `NameProperty` |
| `parse_object_property` | `ObjectProperty`, `WeakObjectProperty`, `ClassProperty`, `InterfaceProperty`, `VerseClassProperty`, `VerseFunctionProperty`, `VerseDynamicProperty` |
| `parse_soft_object_property` | `SoftObjectProperty`, `SoftClassProperty` |
| `parse_lazy_object_property` | `LazyObjectProperty` |
| `parse_asset_object_property` | `AssetObjectProperty`, `AssetClassProperty` |
| `parse_array_property` | `ArrayProperty` |
| `parse_struct_property` | `StructProperty` |
| `parse_map_property` | `MapProperty` |
| `parse_set_property` | `SetProperty` |
| `parse_enum_property` | `EnumProperty` |
| `parse_text_property` | `TextProperty` |
| `parse_delegate_property` | `DelegateProperty` |
| `parse_multicast_delegate_property` | `MulticastDelegateProperty`, `MulticastInlineDelegateProperty`, `MulticastSparseDelegateProperty` |
| `parse_field_path_property` | `FieldPathProperty` |
| `parse_optional_property` | `OptionalProperty` |
| `parse_guid_property` | `GuidProperty` |
| `parse_verse_cell_property` | `VerseCellProperty` |
| `parse_verse_value_property` | `VerseValueProperty` |

Non-dispatched helpers in the same module: `get_struct_size()` and the
`_dispatch_key_parse` / `_dispatch_value_parse` pair used by `parse_map_property`.

## Public Entry Points

```python
from uasset_read.parsers.property_parser import parse_property_value      # property_parser.py:284 — single tag dispatch
from uasset_read.parsers.properties.tagged import parse_properties_from_export  # properties/tagged.py:864 — whole property stream

values = parse_properties_from_export(
    export, archive, summary, name_map, export_map,
    import_map=import_map, mappings=None, game=None,
    tolerant=True,
)  # -> list[PropertyValue]; unknown types become PropertyFallback
```

`parse_property_value()` returns `PropertyFallback` (see
`models/fallback.py`, built via the `from_tag(tag, reason, ...)` classmethod)
with `reason=FallbackReason.UNSUPPORTED_TYPE` for any type
name that has no handler, instead of raising or returning `None`.

### Consumers

The legacy package reader drives the tagged stream through
`properties/tagged.TaggedPropertyReader` (lazy-imported in
`parsers/legacy_reader.py`, gated on `depth` in `object`/`asset`/`decode`;
`TaggedPropertyReader.read_export` is the production caller of
`parse_properties_from_export`), then `parsers/legacy_reader.normalize_property_bag()`
turns the returned `PropertyValue` list into `ObjectRecord.properties`, which
`projection.py` emits as the full ordered JSON `properties` list in both
modes. The semantic handlers (`parsers/asset_types/handlers_impl.py`) never touch
the archive — they consume the already-parsed property bag.

## Collection Stall Tails

A zero-stride stall in an array/map/set payload — an element parse that
consumes no bytes — no longer discards the unread data. (A declared count
that merely exceeds the payload takes a different path: the count is clamped
to the payload and no sibling is captured.) Before the tagged loop's bounded
seek skips past the tag, the reader best-effort captures the remaining payload
(bounded by the PropertyTag end and the active read range; a read failure skips
the capture) and appends an opaque sibling entry named `<name>__skipped`
(`type: "Opaque"`). The in-memory value is `{"kind": "opaque", "type": <original type>, "size": n, "reason": "recovered_corruption", "raw_data": <bytes>}`;
projection strips `raw_data`, and the document-layer entry shape (value wrapper,
`occurrence`/`array_index`, capped evidence in `debug.property_evidence`) is
specified in [[06-Output/Output-Format|Output-Format]]. The `INVALID_COLLECTION_COUNT`
diagnostic names the stalled property. Nested stalls — several zero-stride
fields inside one top-level property — each get their own sibling entry,
keeping capture-time names; duplicate names are disambiguated by `occurrence`.

## Unversioned Properties — Partial

**Current**: unversioned property parsing exists only on the mapping-driven
path. `_handle_unversioned_properties()` (`property_parser.py:448`) checks the
`PKG_UnversionedProperties` package flag; when a `.usmap`/`.jmap` schema was
supplied (CLI `--mappings`, or the `mappings_path` parameter of
`parse_package_document`) it delegates to
`_parse_unversioned_properties_from_mapping()` (`property_parser.py:516`).

Without mappings the parser does **not** guess field layout: it emits an opaque
`UnversionedOpaque` block and marks the export
`parse_status = "opaque_unversioned"`.

**Target, not implemented**: there is no `SchemaProvider` (the name has zero
matches in `src/`) and no general unversioned reader. See the
`unversioned_properties` fixture gap in `tests/samples/manifest.json`.

## Class Handler Registry

Registration and dispatch live in `asset_types/registry.py` —
`register_handler()`, `run_handlers()`, `DomainResult` and the
`_SupportsClasses` mixin. The handler classes live in
`asset_types/handlers_impl.py`, which registers on import;
`registry.run_handlers` is the only dispatch path (imported by
`parsers/legacy_reader.py`). Coverage is gated by
`tests/capability_matrix.json` and `tests/test_samples.py`.

### Class Handler Registry (v1 — deleted)

The v1 `class_registry.py`, `ClassHandler`, `ClassHandlerRegistry`,
`HandlerResult`, `get_class_registry()`, `register_asset_type_handlers()` and
all `AssetTypeHandler`/`PropertyMetadataHandler` subclasses were deleted in the
2026-09-08 code-size wave 1 (Tasks 3-5 of the waves plan). They were
production-unreachable: the sole call site passed `run_class_handlers=False`.
The v1 coverage ledger (`tests/test_handler_capability_ledger.py`, 85 class-name
rows) was deleted with the old suite (`bb192a20`).

## Custom Property Registry

`property_parser.py` is the hook for game-specific property types.
`CUSTOM_PROPERTY_HANDLERS` is a plain dict keyed by `(game_key, type id or
property type name)` tuples — edit it directly; there is no registration
decorator and no context object. Handlers receive `(tag, archive, name_map)`:

```python
from uasset_read.parsers.property_parser import (
    CUSTOM_PROPERTY_HANDLERS,
    handle_custom_property,
)

# Real custom pairs only — there are no (None, ...) keys: unscoped slots raw-skip.
CUSTOM_PROPERTY_HANDLERS[("mygame", 0xFD)] = my_fd_handler          # by custom type id
CUSTOM_PROPERTY_HANDLERS[("mygame", "MyHandleProperty")] = my_named_handler

result = handle_custom_property(0xFD, tag, archive, name_map, game="mygame")
```

Built-in registrations are all `game="borderlands4"`: four keys
(`0xFD`/`"GbxDefPtrProperty"`, `0xFE`/`"GameDataHandleProperty"`) mapping to
two handler functions. `parse_property_value()` only consults the registry for
tags its own table does not handle, and maps the UE5 type-name nodes
`CustomProperty_FD` / `CustomProperty_FE` to ids `0xFD` / `0xFE`; an id of
`0xFF` is used for name-keyed game overrides. With no matching handler the
dispatcher raw-skips `tag.size` bytes and returns
`{"kind": "custom_property_unhandled", "type_id", "property_type", "size", "raw_data"}`.

## BinaryOrNative Handlers

`binary_or_native_handlers.py` exports `BINARY_OR_NATIVE_HANDLERS` for structs
that serialize natively instead of through property tags: `FMaterialInput`,
`FColorMaterialInput`, `FScalarMaterialInput`, `FVectorMaterialInput`,
`FVector2MaterialInput`, `FExpressionOutput`, `ExpressionInput`,
`FExpressionInput`, `FInstancedStruct`, `NiagaraVariable` and `StructProperty`
(dispatched by `struct_type` + size through an internal `_STRUCT_DECODERS` table
covering `Vector`, `Rotator`, `Vector2D`, `Vector4`, `Quat`, `LinearColor`,
`Color`, `Guid`, `IntPoint`, `IntVector`, `TwoVectors`, `Plane`, `Sphere` and
their float/double variants). Unrecognised payloads fall back to raw bytes with
`{"kind": "binary_or_native_property", ...}`.

**Related**: [[03-Core-Modules/Serializers|Serializers]] · [[03-Core-Modules/Models|Models]] · [[06-Output/Output-Format|Output-Format]] · [[04-Advanced-Features/Kismet|Kismet]]
