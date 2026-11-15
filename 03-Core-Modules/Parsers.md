# Property Parsers

**Status: current** (`uasset_read 0.6.2`, package-first).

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
├── pak_reader.py                  # PAK container index and entry extraction
├── properties/                    # Tagged and unversioned property readers
│   ├── tagged.py                  # parse_properties_from_export() — the tagged property stream loop
│   └── unversioned.py             # UnversionedHeader/UnversionedFragment (mapping-driven path)
├── blueprint/                     # Blueprint domain decoders: bytecode.py, control_flow.py, correlation.py, graph.py
├── material/                      # Material expression graph decoding: graph.py
└── asset_types/                   # Semantic handlers
    ├── __init__.py                # Docstring only; see tests/test_handler_capability_ledger.py for coverage
    ├── handlers_impl.py           # Handler classes: _SupportsClasses, the 21 built-in handlers
    └── registry.py                # Single owner for registration and domain dispatch: register_handler, run_handlers(), DomainResult
```

**Superseded**: `class_serialization_strategy.py`, `asset_registry_parser.py`
and `asset_types/material.py` (the "Material IR expression builder") are not
present in `src/` and were never part of the v2 layout. Material and
AssetRegistry handling lives elsewhere: `Material` is projected through
`PropertyMetadataHandler`, and the AssetRegistry *offset* is only read as a
header field in `serializers/package_summary.py`.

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

Non-dispatched helpers in the same module: `get_struct_size()`,
`parse_default_value()`, `format_variable_type()`, and the `_dispatch_key_parse`
/ `_dispatch_value_parse` pair used by `parse_map_property`.

## Public Entry Points

```python
from uasset_read.parsers.property_parser import parse_property_value      # property_parser.py:284 — single tag dispatch
from uasset_read.parsers.properties.tagged import parse_properties_from_export  # properties/tagged.py:696 — whole property stream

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

The only v2 reader that drives these functions is the legacy package reader:
`parsers/legacy_reader.py:795` imports `parse_properties_from_export` and calls it
per export at `:827` (only when `depth` is `object`, `asset` or `decode`, gated
at `:660`), then `parsers/legacy_reader.normalize_property_bag()` turns the returned
`PropertyValue` list into `ObjectRecord.properties` at `:841`, which
`projection.py` emits as the full ordered JSON `properties` list in both
modes. The semantic handlers (`parsers/asset_types/handlers_impl.py`) never touch
the archive — they consume the already-parsed property bag.

## Collection Stall Tails

A zero-stride stall in an array/map/set payload (a declared count implying
elements the bytes cannot contain) no longer discards the unread data. Before
the tagged loop's bounded seek skips past the tag, the reader captures the
remaining payload (bounded by the PropertyTag end and the active read range)
and appends an opaque sibling entry named `<name>__skipped` (`type: "Opaque"`,
value `{"kind": "opaque", "type": <original type>, "size": n, "reason":
"recovered_corruption"}`). The `INVALID_COLLECTION_COUNT` diagnostic names the
stalled property. Nested stalls — several zero-stride fields inside one
top-level property — each get their own sibling entry, keeping capture-time
names; sibling display names are not unique per contract.

## Unversioned Properties — Partial

**Current**: unversioned property parsing exists only on the mapping-driven
path. `_handle_unversioned_properties()` (`property_parser.py:739`) checks the
`PKG_UnversionedProperties` package flag; when a `.usmap`/`.jmap` schema was
supplied (CLI `--mappings`, or the `mappings_path` parameter of
`parse_package_document`) it delegates to
`_parse_unversioned_properties_from_mapping()` (`property_parser.py:1228`).

Without mappings the parser does **not** guess field layout: it emits an opaque
`UnversionedOpaque` block and marks the export
`parse_status = "opaque_unversioned"`.

**Target, not implemented**: there is no `SchemaProvider` (the name has zero
matches in `src/`) and no general unversioned reader. See the
`unversioned_properties` fixture gap in `tests/samples/manifest.json`.

## Class Handler Registry

`class_registry.py` models a per-export serialization strategy:

| Symbol | Kind | Verified members |
|--------|------|------------------|
| `ClassHandler` | ABC | `can_handle(class_name)`, `handler_name` (property), `parse(export, archive, context)` |
| `HandlerResult` | dataclass | `success`, `data`, `error_message` |
| `ClassHandlerRegistry` | class | `register()`, `find_handler()` (`register()` clears the lookup cache; the old `reset_cache()` is gone) |
| `get_class_registry()` | function | Lazily bootstraps the built-in handlers exactly once |

The first `get_class_registry()` call imports
`asset_types.register_asset_type_handlers()`, so callers never register the
built-ins themselves. The `FallbackPolicy` enum and `ClassHandler.fallback_policy`
were deleted in the 2026-09 cleanup wave: the class-skip logic decides purely
from its own `SKIP_CLASS_PREFIXES`, and the per-handler registry-SKIP check it
replaced was unreachable.

### Class Handler Registry (v1 — deleted)

The v1 `class_registry.py`, `ClassHandler`, `ClassHandlerRegistry`, and all
`AssetTypeHandler`/`PropertyMetadataHandler` subclasses were deleted in the
2026-09-08 code-size wave 1 (Tasks 3-5 of the waves plan). They were
production-unreachable: the sole call site passed `run_class_handlers=False`.

The v2 dispatch lives in `asset_types/handlers_impl.py`. See
`tests/test_handler_capability_ledger.py` for the pinned coverage ledger of all
85 former v1-dispatched class names (35 claimed by v2 handlers, 50 fallback to
generic tagged-property parse).

## Custom Property Registry

`property_parser.py` is the hook for game-specific property types. Handlers
receive a `CustomPropertyContext` (`type_id`, `tag`, `archive`, `name_map`,
`mappings`, `game`, `summary`) and are keyed by a `(game, type id or property
type name)` tuple.

```python
from uasset_read.parsers.property_parser import (
    CUSTOM_PROPERTY_HANDLERS,
    CustomPropertyContext,
    handle_custom_property,
    register_custom_property,
)

@register_custom_property(0xFD)                      # by custom type id
def my_fd_handler(context: CustomPropertyContext) -> dict:
    return {"size": context.tag.size}

@register_custom_property("GameDataHandleProperty", game="MyGame")  # by (game, type name)
def my_named_handler(context: CustomPropertyContext) -> dict:
    ...

result = handle_custom_property(0xFD, tag, archive, name_map, game="mygame")
```

Note: `register_custom_property` is a **decorator factory**, not a
`register(name, fn)` call, and neither name is re-exported from
`uasset_read.parsers`. Built-in registrations cover `0xFD` and `0xFE`
(default and `game="Borderlands4"` variants, four handler functions in total).
`parse_property_value()` only consults the registry for tags its own table does
not handle, and maps the UE5 type-name nodes `CustomProperty_FD` /
`CustomProperty_FE` to ids `0xFD` / `0xFE`; an id of `0xFF` is used for
name-keyed game overrides. With no matching handler the dispatcher returns
`{"kind": "custom_property_unhandled", ...}` plus the raw bytes.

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

**Related**: [[03-Core-Modules/Serializers|Serializers]] · [[03-Core-Modules/Models|Models]] · [[04-Advanced-Features/Kismet|Kismet]]
