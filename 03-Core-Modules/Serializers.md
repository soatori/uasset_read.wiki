# Serializers

**Status: current** (`uasset_read 0.6.0-dev`, package-first).

`src/uasset_read/serializers/` (in the main repository) holds the binary
readers that turn package header, name/import/export tables, property tags and
editor graph structures into dataclasses. `serializers/__init__.py` is a
one-line docstring — it re-exports nothing, so import the submodule you need,
for example `from uasset_read.serializers.package_summary import
read_package_summary`.

```
serializers/
├── __init__.py            # Docstring only; no re-exports
├── package_summary.py     # FPackageFileSummary header, name table, DependsMap, preload deps
├── object_resources.py    # FPackageIndex, import/export maps, class-name helpers
├── property_tags.py       # FPropertyTag reader (UE5 >= 1012 and legacy) + bounded value reader
├── graph.py               # UEdGraph container reader
├── graph_node.py          # UEdGraphNode + K2Node variant readers
├── graph_pin.py           # UEdGraphPin + FEdGraphPinType readers
└── graph_helpers.py       # Shared FText/FString readers and reference validation
```

The only v2 consumer of the header/table readers is
`parsers/legacy_reader.py` (legacy `FPackageFileSummary` layout). The graph readers
are consumed by `serializers/blueprint_graph.py` (decode pass) and, for pin types and
`FText`, by `parsers/asset_types/niagara_node.py`; `kismet/ufunction_reader.py`
reuses `read_property_tag()`.

## Package Structure Models

| Symbol | Module | Description |
|--------|--------|-------------|
| `PackageFileSummary` | `package_summary.py:129` | File header: `tag`, `legacy_file_version`, `file_version_ue4/ue5/licensee`, `saved_hash`, `total_header_size`, `custom_versions`, `package_name`, `package_flags`, name/export/import counts + offsets, `soft_object_paths_*`, `generations`, `saved_by_engine_version`, `compatible_with_engine_version`, `persistent_guid`, `depends_map`, `preload_dependencies`, `payload_toc_offset`, `data_resource_offset` |
| `EngineVersion` | `package_summary.py:110` | `FEngineVersion`: `major`, `minor`, `patch`, `changelist`, `branch` |
| `CustomVersion` | `package_summary.py:121` | Custom version container: `guid`, `version` |
| `GenerationInfo` | `package_summary.py:102` | `FGenerationInfo`: `export_count`, `name_count` |
| `PackageIndex` | `object_resources.py:42` | `FPackageIndex` encoding with `is_import` / `is_export` / `is_null` and `to_import_index()` / `to_export_index()` |
| `ObjectImport` | `object_resources.py:67` | Import entry: `class_package`, `class_name`, `outer_index`, `object_name`, `package_name`, `b_import_optional` |
| `ObjectExport` | `object_resources.py:79` | Export entry: `class_index`, `super_index`, `outer_index`, `template_index`, `object_name`, `serial_size`, `serial_offset`, `b_is_asset`, script-serialization offsets (`script_serialization_size` / `has_script_serialization` properties), preload dependency span, `properties` |

## Header And Table Readers

| Function | Location | Description |
|----------|----------|-------------|
| `read_package_summary(archive, budget=None)` | `package_summary.py:692` | Read the whole `FPackageFileSummary` header; `budget` is an optional `memory_safety.ResourceBudget` |
| `read_name_table(archive, summary)` | `package_summary.py:831` | Read the `FName` table |
| `read_import_map(archive, summary, name_map)` | `object_resources.py:123` | Read the import table |
| `read_export_map(archive, summary, name_map)` | `object_resources.py:168` | Read the export table |
| `read_depends_map(archive, summary, budget=None, warnings=None)` | `package_summary.py:897` | Read `DependsMap` (`TArray<TArray<FPackageIndex>>`) |
| `read_preload_dependencies(archive, summary)` | `package_summary.py:1004` | Read the cooked preload dependency values |
| `read_validated_count_strict(...)` | `package_summary.py:69` | Count validation gate used by the header reader |
| `summary_gate_modes(file_version_ue4)` | `package_summary.py:229` | Version-gated optional-field read modes |

Trust-boundary behaviour is shared with the archive layer: oversized counts are
rejected, and reads or seeks past the current export bound raise
`exceptions.ExportBoundsExceeded` (enforced by `package.PackageArchive`).

## Object Reference Helpers

| Function | Location | Description |
|----------|----------|-------------|
| `get_asset_class(export, import_map, export_map)` | `object_resources.py:368` | Asset type name from an export's `class_index` |
| `resolve_class_name(class_index, import_map, export_map)` | `object_resources.py:383` | Resolve a `PackageIndex` to a class name |
| `detect_blueprint_generated_class(export, import_map, export_map)` | `object_resources.py:398` | True when the import `object_name` contains `BlueprintGeneratedClass` |
| `find_main_blueprint_generated_class(...)` | `object_resources.py:413` | Select the main BPGC export of a package |
| `resolve_package_index_to_reference(...)` | `object_resources.py:434` | Resolve an index to a reference record |

## Graph Serialization

Current, and reached only from the v2 decode pass: `parsers/legacy_reader.py`
calls `_attach_blueprint_graph_extras()` only when `depth == "decode"` and the
package is **not** cooked (`PKG_Cooked` clear); it then runs
`serializers/blueprint_graph.read_blueprint_graphs()`, which drives `serializers/graph.py`
and converts the result into JSON-safe dicts, capped by
`MAX_GRAPHS_PER_PACKAGE`, `MAX_NODES_PER_GRAPH_OUTPUT` and
`MAX_PINS_PER_NODE_OUTPUT`.

| Function | Location | Description |
|----------|----------|-------------|
| `read_ue_graph(...)` | `graph.py:80` | Read a `UEdGraph`; Schema/Nodes/GraphGuid come from the pre-parsed property stream |
| `read_ue_graph_node(...)` | `graph_node.py:971` | Read a `UEdGraphNode` with pins and script-serialization block |
| `read_ue_graph_pin(...)` | `graph_pin.py:559` | Read a `UEdGraphPin` |
| `read_pin_reference(...)` / `read_pin_array(...)` | `graph_pin.py:122`, `:159` | Pin reference reads and reference-array reads with count recovery |
| `read_ed_graph_pin_type(...)` | `graph_pin.py:44` | Read `FEdGraphPinType`; also reused by `parsers/asset_types/niagara_node.py` |
| `read_fmember_reference(...)` | `graph_node.py:43` | Read `FMemberReference` |
| `create_node_from_archive(...)` | `graph_node.py:470` | Factory dispatch on the node export `class_name` (exact match, then `AnimGraphNode_` / `AnimState` prefix, then raw-property fallback) returning a populated `UEdGraphNode` |
| `read_k2node_call_function` / `read_k2node_event` / `read_k2node_knot` / `read_edgraph_node_comment` / `read_k2node_enhanced_input` / `read_k2node_functionentry` | `graph_node.py:74`, `:103`, `:150`, `:155`, `:199`, `:237` | Per-node-class payload readers returning dicts (`_read_anim_graph_node` covers AnimGraph nodes) |

## Graph Helper Functions

| Function | Location | Description |
|----------|----------|-------------|
| `read_ftext_fstring(archive)` | `graph_helpers.py:162` | Shared `FText` internal `FString` decode; raises `ParseError` on an abnormal length instead of silently misaligning |
| `read_ftext(archive, tolerant=True)` | `graph_helpers.py:285` | Plain `FText` string read; the external `FText` consumer is `parsers/asset_types/niagara_node.py` |
| `read_ftext_with_history(archive, history_type, tolerant=True, dev_notes=False)` | `graph_helpers.py:208` | `FText` history decode; returns `(value, consumed_bytes)`. Called from `read_ftext()` and `_read_ftext_value()` inside this module — `TextProperty` builds `TextValue` separately in `parsers/property_types._read_ftext_base()` |
| `ftext_dev_notes_enabled(summary)` | `graph_helpers.py:187` | Editor-only `FText Base` DevNotes gate (`TextHistory.cpp:915-937`) |
| `validate_pin_reference_at(...)` | `graph_helpers.py:311` | Pin reference index validation |

## PropertyTag Reading

| Function | Location | Description |
|----------|----------|-------------|
| `read_property_tag(archive, name_map, tolerant=False, mappings=None, struct_name=None)` | `property_tags.py:159` | Read one `FPropertyTag`; UE5 ≥ 1012 uses the complete `FPropertyTypeName` form, older packages take `_read_property_tag_legacy()` (`:264`) |
| `read_tag_value_bounded(archive, tag, reader)` | `property_tags.py:392` | Run a value reader and always restore the archive to `value_start + Size`, mirroring `FPropertyTag` behaviour |

Version gates used by the tag reader: `UE4_ARRAY_PROPERTY_INNER_TAGS` (282),
`UE4_STRUCT_GUID_IN_PROPERTY_TAG` (441), `UE4_PROPERTY_GUID_IN_PROPERTY_TAG`
(503), `UE4_PROPERTY_TAG_SET_MAP_SUPPORT` (509) in `property_tags.py`, plus
`PROPERTY_TAG_COMPLETE_TYPE_NAME` (1012) and `UE5_PROPERTY_TAG_EXTENSION`
(1011) in `constants.py`.

Property tag flags and extensions are decoded **inline** inside
`read_property_tag()` from the `EPropertyTagFlags` bits in `constants.py`
(`PROP_TAG_HAS_ARRAY_INDEX` 0x01, `PROP_TAG_HAS_PROPERTY_GUID` 0x02,
`PROP_TAG_HAS_EXTENSIONS` 0x04, `PROP_TAG_HAS_BINARY_OR_NATIVE` 0x08,
`PROP_TAG_BOOL_TRUE` 0x10, `PROP_TAG_SKIPPED_SERIALIZE` 0x20): when
`PROP_TAG_HAS_EXTENSIONS` is set the extension byte is read, and
`PROP_EXT_SERIALIZE_CONTROL` (0x02) fills `tag.override_operation` /
`tag.experimental_overridable_logic` while `PROP_EXT_HAS_EXTERNAL_OBJECTS`
(0x04) fills `tag.external_objects_byte`. The separate **root-level** UE5 ≥ 1011
serialization-control header is handled by
`parsers/property_parser._handle_serialization_control()`, which records
unknown bits as the `unknown_serialization_control_bits` diagnostic.

## Not In `serializers/`

- **No Zen reader** (target, Phase 5): only the legacy `FPackageFileSummary`
  layout is read. `models/document.PackageInfo.layout` is typed
  `Literal["legacy", "zen"]`, but `"zen"` is unreachable today.
- **No PAK, IoStore or container payload extraction** — target only.
  `package.PackageBundle` can hold `.uexp` sidecar bytes, but no tracked sample
  ships sidecars (`sidecar_files` fixture gap).
- **Not present in `src/` at all** (older revisions of this page listed them;
  treat as page drift, not API): `detect_blueprint`, `build_imports_list`,
  `detect_circular_deps`, `validate_package_index`, `parse_ctrl_flags`,
  `parse_ue511_ctrl_flags`. Unversioned property reading also does not live
  here — see [[03-Core-Modules/Parsers|Parsers]].

**Related**: [[03-Core-Modules/Parsers|Parsers]] · [[03-Core-Modules/Models|Models]] · [[02-Architecture/FArchive|FArchive]]
