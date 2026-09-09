# Property Parsers

**Status: current** (v2, `uasset_read 0.6.0-dev`).

`src/uasset_read/parsers/` (in the main repository) implements the tagged
property stream reader: one dispatcher, 27 property type reader functions plus
11 alias bindings (38 callables) covering the 43 property type names registered
in `_TYPE_HANDLER_MAP`, a custom property registry, a per-class handler
registry, `BinaryOrNative` struct handlers and tolerant skip logic.

`parsers/__init__.py` is a docstring only — it re-exports nothing. Import the
submodule you need, e.g. `from uasset_read.parsers.property_parser import
parse_property_value`.

## Module Layout

```
parsers/
├── __init__.py                    # Docstring only; no re-exports
├── property_parser.py             # parse_property_value(), parse_properties_from_export()
├── property_types.py              # 27 parse_*_property readers + 11 aliases
├── custom_properties.py           # CUSTOM_PROPERTY_HANDLERS registry (0xFD / 0xFE, game overrides)
├── class_specific_skip.py         # Tolerant skip of known incompatible class payloads
├── binary_or_native_handlers.py   # BINARY_OR_NATIVE_HANDLERS + struct binary decoders
├── bulk_data.py                   # BulkData payload helpers
├── legacy_reader.py               # LegacyPackageReader — the v2 binary parse loop
├── properties_v2.py               # normalize_property_bag()
├── utils.py                       # resolve_name_from_index, read_validated_count_tolerant,
│                                  #   make_enum_value, extract_inner_from_tag
└── asset_types/                   # Semantic handler modules
    ├── __init__.py                # Docstring only; see tests/test_handler_capability_ledger.py for coverage
    ├── anim_blueprint.py          # UAnimBlueprintGeneratedClass -> models/ir_anim.py
    ├── anim_sequence.py           # UAnimSequence -> models/ir_anim.py
    ├── anim_montage.py            # UAnimMontage -> models/ir_anim.py
    ├── anim_common.py             # Shared notify / float-curve extraction
    ├── curve_table.py             # parse_curve_table()
    ├── data_table.py              # parse_data_table()
    ├── handlers_impl.py           # v2 semantic handlers: AssetHandler Protocol, _SupportsClasses, run_handlers()
    ├── level_sequence.py          # parse_level_sequence()
    ├── movie_scene.py             # MovieSceneHandler
    ├── movie_scene_control_rig.py # ControlRig parameter track/section handlers
    ├── niagara_node.py            # NiagaraNodeHandler — Niagara node pin decoding (#521)
    ├── niagara_projection.py      # Shared tagged-property projection for Niagara aux exports (#521)
    ├── opaque_stub.py             # parse_opaque_stub() — one shared plain function, no factory
    ├── property_extractor.py      # build_properties_dict() and friends
    ├── property_metadata.py       # build_property_metadata() — tagged-property projection
    ├── skeleton.py                # parse_skeleton()
    ├── sound_wave.py              # parse_sound_wave()
    └── user_defined.py            # parse_user_defined() — UserDefinedEnum / UserDefinedStruct
```

**Superseded**: `class_serialization_strategy.py`, `asset_registry_parser.py`
and `asset_types/material.py` (the "Material IR expression builder") are not
present in `src/` and were never part of the v2 layout. Material and
AssetRegistry handling lives elsewhere: `Material` is projected through
`PropertyMetadataHandler`, and the AssetRegistry *offset* is only read as a
header field in `serializers/package_summary.py`.

## Property Type Dispatch

`parse_property_value()` (`property_parser.py:546`) looks the tag type up in the
lazily built `_TYPE_HANDLER_MAP` (43 property type names -> 38 callables) and
invokes the reader with the positional args declared in `_PROPERTY_ARGS`.

| Reader (`property_types.py`) | Property type names |
|------------------------------|---------------------|
| `parse_bool_property` | `BoolProperty` |
| `parse_int_property` | `IntProperty`, `Int8Property`, `Int16Property`, `Int64Property`, `ByteProperty` |
| `parse_uint16_property` | `UInt16Property` |
| `parse_uint32_property` | `UInt32Property` |
| `parse_uint64_property` | `UInt64Property` |
| `parse_float_property` | `FloatProperty` |
| `parse_double_property` | `DoubleProperty` |
| `parse_str_property` | `StrProperty` |
| `parse_utf8_str_property` | `Utf8StrProperty` (alias of `parse_str_property`) |
| `parse_ansi_str_property` | `AnsiStrProperty` (alias of `parse_str_property`) |
| `parse_name_property` | `NameProperty` |
| `parse_object_property` | `ObjectProperty` |
| `parse_weak_object_property` | `WeakObjectProperty` (alias of `parse_object_property`) |
| `parse_class_property` | `ClassProperty` (alias of `parse_object_property`) |
| `parse_interface_property` | `InterfaceProperty` (alias of `parse_object_property`) |
| `parse_soft_object_property` | `SoftObjectProperty` |
| `parse_lazy_object_property` | `LazyObjectProperty` |
| `parse_soft_class_property` | `SoftClassProperty` |
| `parse_asset_object_property` | `AssetObjectProperty`, `AssetClassProperty` |
| `parse_array_property` | `ArrayProperty` |
| `parse_struct_property` | `StructProperty` |
| `parse_map_property` | `MapProperty` |
| `parse_set_property` | `SetProperty` |
| `parse_enum_property` | `EnumProperty` |
| `parse_text_property` | `TextProperty` |
| `parse_delegate_property` | `DelegateProperty` |
| `parse_multicast_delegate_property` | `MulticastDelegateProperty` |
| `parse_multicast_inline_delegate_property` | `MulticastInlineDelegateProperty` (alias) |
| `parse_multicast_sparse_delegate_property` | `MulticastSparseDelegateProperty` (alias) |
| `parse_field_path_property` | `FieldPathProperty` |
| `parse_optional_property` | `OptionalProperty` |
| `parse_guid_property` | `GuidProperty` |
| `parse_verse_string_property` | `VerseStringProperty` (alias of `parse_str_property`) |
| `parse_verse_class_property` | `VerseClassProperty` (alias of `parse_object_property`) |
| `parse_verse_function_property` | `VerseFunctionProperty` (alias of `parse_object_property`) |
| `parse_verse_dynamic_property` | `VerseDynamicProperty` (alias of `parse_object_property`) |
| `parse_verse_cell_property` | `VerseCellProperty` |
| `parse_verse_value_property` | `VerseValueProperty` |

Non-dispatched helpers in the same module: `get_struct_size()`,
`parse_default_value()`, `format_variable_type()`, and the `_dispatch_key_parse`
/ `_dispatch_value_parse` pair used by `parse_map_property`.

## Public Entry Points

```python
from uasset_read.parsers.property_parser import (
    parse_property_value,      # property_parser.py:546 — single tag dispatch
    parse_properties_from_export,  # property_parser.py:1088 — whole property stream
)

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
at `:660`), then `parsers/properties_v2.normalize_property_bag()` turns the returned
`PropertyValue` list into `ObjectRecord.properties` at `:841`, which
`projection.py` emits as the JSON `properties` bag plus
`properties_summary`. The v2 semantic handlers (`parsers/asset_types/handlers_impl.py`) never touch
the archive — they consume the already-parsed property bag.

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
were deleted in the 2026-09 cleanup wave: `class_specific_skip` decides purely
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

`custom_properties.py` is the hook for game-specific property types. Handlers
receive a `CustomPropertyContext` (`type_id`, `tag`, `archive`, `name_map`,
`mappings`, `game`, `summary`) and are keyed by a `(game, type id or property
type name)` tuple.

```python
from uasset_read.parsers.custom_properties import (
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
