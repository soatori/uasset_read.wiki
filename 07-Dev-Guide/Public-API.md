# Public API Reference

Complete public API reference for `uasset_read` (~400 symbols).

## Core API

**Module**: `uasset_read`

| Symbol | Type | Description |
|--------|------|-------------|
| `parse_single` | function | Parse a single `.uasset` file |
| `parse_batch` | function | Batch parse directory of `.uasset` files |
| `diff_single` | function | Compare two `.uasset` files |
| `list_formats` | function | List available output formats |
| `BatchResult` | class | Batch parse result container |
| `ParseConfig` | class | Parse configuration |
| `LogConfig` | class | Logging configuration |
| `parse_package` | function | Parse package with provider |
| `parse_uasset` | function | Low-level uasset parser (re-export shim #458) |
| `parse_uasset_with_linker` | function | Parse with linker support |
| `ProjectLogSession` | class | Project logging session |
| `configure_project_logging` | function | Configure project logging |
| `project_logging_session` | function | Context manager for logging |
| `shutdown_project_logging` | function | Shutdown project logging |
| `ParseResult` | class | Core parse result |
| `ParseError` | exception | Parse error |
| `FArchive` | class | Binary reader |

## Models

**Module**: `uasset_read.models`

### Core Models

| Symbol | Description |
|--------|-------------|
| `FEdGraphPinType` | Pin type structure |
| `UEdGraphPin` | Graph pin |
| `UEdGraphNode` | Graph node |
| `UEdGraph` | Blueprint graph |
| `FMemberReference` | Member reference |

### Node Types

| Symbol | Description |
|--------|-------------|
| `K2NodeCallFunction` | Function call node |
| `K2NodeEvent` | Event node |
| `K2NodeKnot` | Knot (reroute) node |
| `EdGraphNodeComment` | Comment node |
| `K2NodeEnhancedInputAction` | Enhanced input action node |
| `K2NodeFunctionEntry` | Function entry node |

### Result Models

| Symbol | Description |
|--------|-------------|
| `ParseResult` | Core parse result container |
| `StatusInfo` | Status information |

### Blueprint Models

| Symbol | Description |
|--------|-------------|
| `BlueprintMetadata` | Blueprint metadata |
| `BlueprintVariable` | Blueprint variable |
| `BlueprintFunction` | Blueprint function |
| `BlueprintEvent` | Blueprint event |
| `BlueprintInterface` | Blueprint interface |
| `FunctionParameter` | Function parameter |
| `MulticastDelegate` | Multicast delegate |

### Property Models

| Symbol | Description |
|--------|-------------|
| `PropertyTag` | Property tag |
| `PropertyTypeName` | Property type name |
| `PropertyValue` | Property value base class |
| `SoftObjectPathValue` | Soft object path value |
| `AdvancedPropertyValue` | Advanced property value |
| `StructValue` | Struct value |
| `MapValue` | Map value |
| `SetValue` | Set value |
| `EnumValue` | Enum value |
| `TextValue` | Text value |
| `DelegateValue` | Delegate value |

### Transform Models

| Symbol | Description |
|--------|-------------|
| `VectorValue` | 3D vector (X, Y, Z) |
| `RotatorValue` | Rotation (Pitch, Yaw, Roll) |
| `ScaleValue` | Scale (X, Y, Z) |
| `format_transform_value` | Format transform value |

### IR Models

| Symbol | Description |
|--------|-------------|
| `PackageHeaderIR` | Package header |
| `PinIR` | Pin IR |
| `NodeIR` | Node IR |
| `GraphIR` | Graph IR |
| `PropertyIR` | Property IR |
| `ExportIR` | Export IR |
| `ExportRawIR` | Raw export data |
| `ExportDependencyIR` | Export dependency |
| `ImportIR` | Import IR |
| `LinkerSummaryIR` | Linker summary |
| `PackageIR` | Package IR |
| `BlueprintFunctionIR` | Blueprint function IR |
| `BlueprintEventIR` | Blueprint event IR |
| `BlueprintIR` | Blueprint IR |
| `DecompiledFunctionIR` | Decompiled function IR |
| `ExecutionChainIR` | Execution chain IR |
| `VariableIR` | Variable IR |
| `SourceSiteContextIR` | Source site context |
| `GatherableTextDataIR` | Gatherable text data |
| `HexViewEntryIR` | Hex view entry |
| `DebugIR` | Debug info |
| `AnimNotifyIR` | Animation notify |
| `AnimBlueprintIR` | Animation blueprint |
| `AnimSequenceIR` | Animation sequence |
| `AnimMontageIR` | Animation montage |
| `BakedExitTransitionIR` | Baked exit transition |
| `BakedStateIR` | Baked state |
| `BakedTransitionIR` | Baked transition |
| `BakedStateMachineIR` | Baked state machine |

### Fallback Models

| Symbol | Description |
|--------|-------------|
| `PropertyFallback` | Property fallback |
| `StructFallback` | Struct fallback |
| `GenericUObject` | Generic UObject |
| `ExportParseStatus` | Export parse status |
| `FallbackReason` | Fallback reason |

### Diagnostics

| Symbol | Description |
|--------|-------------|
| `OffsetRangeDiagnostic` | Offset range diagnostic |

## Renderers

**Module**: `uasset_read.renderers`

| Symbol | Description |
|--------|-------------|
| `RENDERER_REGISTRY` | Renderer registry dict |
| `register_renderer` | Register a renderer |
| `get_renderer` | Get renderer instance |
| `list_formats` | List available formats |

## Blueprint

**Module**: `uasset_read.blueprint`

| Symbol | Description |
|--------|-------------|
| `extract_blueprint_variables` | Extract blueprint variables |
| `extract_blueprint_metadata` | Extract blueprint metadata |
| `parse_component_transform` | Parse component transform |
| `extract_components` | Extract components |
| `extract_component_transforms` | Extract component transforms |

## Graph

**Module**: `uasset_read.graph`

| Symbol | Description |
|--------|-------------|
| `extract_blueprint_graphs` | Extract blueprint graphs |
| `build_execution_flow_entries` | Build execution flow |
| `build_data_flows` | Build data flows |
| `build_connections_map` | Build connections map |
| `build_execution_chains` | Build execution chains |

## Kismet

**Module**: `uasset_read.kismet`

| Symbol | Description |
|--------|-------------|
| `decompile_uasset` | Decompile uasset bytecode |
| `decompile_single_function` | Decompile single function |
| `KismetDecompiledResult` | Decompiled result |
| `StructuredControlFlow` | Structured control flow |
| `StructuredBlock` | Structured block |

### UFunction Reader (#77)

**Module**: `uasset_read.kismet.ufunction_reader`

| Symbol | Description |
|--------|-------------|
| `UFunctionScriptResult` | Result of UFunction script reading |
| `UE5_SERIALIZATION_CONTROL_VERSION` | Version threshold constant |
| `FRAMEWORK_GUID` | Framework custom-version GUID |
| `CORE_GUID` | Core custom-version GUID |

## Linker

**Module**: `uasset_read.link`

| Symbol | Description |
|--------|-------------|
| `UObjectInstance` | UObject instance |
| `PackageLinker` | Package linker |
| `LinkerParseResult` | Linker parse result |

## PAK

**Module**: `uasset_read.pak`

| Symbol | Description |
|--------|-------------|
| `PakFileReader` | PAK file reader |
| `FPakInfo` | PAK info |
| `FPakEntry` | PAK entry |
| `FPakDirectoryEntry` | PAK directory entry |
| `FPakCompressedBlock` | PAK compressed block |
| `PAK_FILE_MAGIC` | PAK magic constant |
| `PakFileVersion` | PAK version enum |
| `ECompressionFlags` | Compression flags |
| `Flag_Encrypted` | Encrypted flag |
| `Flag_Deleted` | Deleted flag |
| `MaxNumCompressionMethods` | Max compression methods |
| `PAK_INFO_SIZES` | PAK info sizes |
| `read_fstring` | Read FString |
| `decompress_block` | Decompress block |
| `decompress_block_chunked` | Decompress chunked block |
| `decompress_entry` | Decompress entry |
| `decrypt_aes_ecb` | AES-ECB decryption |
| `validate_index_hash` | Validate index hash |
| `decrypt_index_blob` | Decrypt index blob |
| `parse_primary_index` | Parse primary index |

## IoStore

**Module**: `uasset_read.iostore`

| Symbol | Description |
|--------|-------------|
| `IoStoreReader` | IoStore reader |
| `IoStoreInfo` | IoStore info |
| `FIoChunkId` | Chunk identifier |
| `FIoOffsetAndSize` | Offset and size |
| `FIoOffsetAndLength` | Offset and length |
| `FIoDirectoryIndexEntry` | Directory index entry |
| `FIoStoreTocHeader` | TOC header |
| `FIoStoreTocCompressedBlockEntry` | Compressed block entry |
| `FIoStoreTocEntryMeta` | TOC entry meta |
| `FIoContainerHeader` | Container header |
| `EIoStoreTocVersion` | TOC version enum |
| `EIoContainerFlags` | Container flags |
| `EIoChunkType` | Chunk type enum |
| `EIoStoreTocEntryMetaFlags` | Entry meta flags |
| `EIoStoreTocReadOptions` | TOC read options |
| `TOC_MAGIC` | TOC magic constant |
| `TOC_HEADER_SIZE` | TOC header size |

## Parsers

**Module**: `uasset_read.parsers`

| Symbol | Description |
|--------|-------------|
| `register_custom_property` | Register custom property |
| `handle_custom_property` | Handle custom property |

## Serializers

**Module**: `uasset_read.serializers`

| Symbol | Description |
|--------|-------------|
| `read_package_summary` | Read package summary |
| `read_name_table` | Read name table |
| `read_import_map` | Read import map |
| `read_export_map` | Read export map |
| `detect_blueprint` | Detect blueprint |
| `build_imports_list` | Build imports list |
| `get_asset_class` | Get asset class |
| `resolve_class_name` | Resolve class name |
| `detect_blueprint_generated_class` | Detect BPGC |
| `detect_circular_deps` | Detect circular deps |
| `validate_package_index` | Validate package index |
| `read_ue_graph` | Read UE graph |
| `read_ue_graph_node` | Read graph node |
| `read_ue_graph_pin` | Read graph pin |
| `read_ed_graph_pin_type` | Read pin type |
| `read_fmember_reference` | Read member reference |
| `create_node_from_archive` | Create node from archive |
| `read_property_tag` | Read PropertyTag |
| `parse_ctrl_flags` | Parse control flags |
| `parse_ue511_ctrl_flags` | Parse UE5.11 control flags |

## Debug

**Module**: `uasset_read.debug`

| Symbol | Description |
|--------|-------------|
| `HexViewEntry` | Hex view entry |
| `format_hex_view` | Format hex view |
| `format_hex_dump` | Format hex dump |

## Bulk Data

**Module**: `uasset_read.bulk`

| Symbol | Description |
|--------|-------------|
| `FBulkDataHeader` | Bulk data header |
| `BulkDataFlags` | Bulk data flags |

## Objects

**Module**: `uasset_read.objects`

| Symbol | Description |
|--------|-------------|
| `UObject` | UObject base |
| `ObjectTypeRegistry` | Object type registry |

**Related**: [CLI](../06-Output/CLI) · [Pipeline](../02-Architecture/Pipeline)
