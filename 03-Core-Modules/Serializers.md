# Serializers

`serializers/` handles binary deserialization of package structures.

## Package Structure

| Symbol | Description |
|--------|-------------|
| `PackageFileSummary` | Package file summary (magic, version, offsets) |
| `PackageIndex` | Package index for cross-references |
| `ObjectImport` | Import entry (external reference) |
| `ObjectExport` | Export entry (internal object) |
| `EngineVersion` | Engine version info |
| `CustomVersion` | Custom version container |
| `GenerationInfo` | Package generation info |

## Read Functions

| Function | Description |
|----------|-------------|
| `read_package_summary` | Read package summary |
| `read_name_table` | Read FName table |
| `read_import_map` | Read import map |
| `read_export_map` | Read export map |
| `detect_blueprint` | Detect blueprint assets |

## Helper Functions

| Function | Description |
|----------|-------------|
| `build_imports_list` | Build imports list |
| `get_asset_class` | Get asset class name |
| `resolve_class_name` | Resolve class name |
| `detect_blueprint_generated_class` | Detect BPGC |
| `detect_circular_deps` | Detect circular dependencies |
| `validate_package_index` | Validate package index |

## Graph Serialization

| Function | Description |
|----------|-------------|
| `read_ue_graph` | Read UE graph |
| `read_ue_graph_node` | Read graph node |
| `read_ue_graph_pin` | Read graph pin |
| `read_ed_graph_pin_type` | Read pin type |
| `read_fmember_reference` | Read member reference |
| `create_node_from_archive` | Create node from archive |

## Graph Helpers

| Function | Description |
|----------|-------------|
| `read_ftext_fstring` | Read FText/FString with shared decode logic (#521) |

## PropertyTag Reading

| Function | Description |
|----------|-------------|
| `read_property_tag` | Read PropertyTag |
| `parse_ctrl_flags` | Parse control flags |
| `parse_ue511_ctrl_flags` | Parse UE5.11 control flags |

**Related**: [Parsers](Parsers) · [Models](Models)
