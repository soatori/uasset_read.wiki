# Parsing Pipeline

## Overview

The complete parsing pipeline transforms a `.uasset` binary file into structured output:

```
.uasset / .umap    .pak    .iostore
        ↓ File Source
PackageBundle    PackageArchive    FArchive
        ↓ Binary Reading
PackageFileSummary    NameTable    ImportMap    ExportMap
        ↓ Serialization
PropertyTag    PropertyParser    TypeMappings
        ↓ Property Parsing
BlueprintParser    GraphParser    PackageLinker    KismetDecompiler
        ↓ IR Construction
PackageIR → ExportIR → GraphIR → NodeIR → PinIR
        ↓ Rendering
JSON    Markdown
```

## Pipeline Stages

### 1. Package Bundle

```
open_package_bundle → read_package_summary → build_version_container → read_name_table
```

- Opens the file via `PackageProvider` (filesystem, PAK, or IoStore)
- Reads `PackageFileSummary` (magic, version, offsets)
- Builds `VersionContainer` for version-aware parsing
- Loads the name table for FName resolution

### 2. Import/Export Maps

```
read_import_map → read_export_map
```

- Parses import entries (external references)
- Parses export entries (internal objects)
- Resolves cross-references between imports and exports

### 3. Property Parsing

```
parse_properties → post_process
```

- 40+ property type parsers via dispatcher
- Custom property registry for UE5-specific types
- Post-processing: validation, status assignment

### 4. IR Construction

```
build_package_ir → PackageIR
```

- Transforms `ParseResult` into presentation-layer IR
- Resolves `FPackageIndex` cross-references
- Normalizes GUIDs to 32-char lowercase hex

### 5. Rendering

```
IR → Renderer → Output
```

- Renderers receive `PackageIR` only (never access `ParseResult`)
- Format dispatch via `RENDERER_REGISTRY`
- JSON and Markdown renderers available

## Module Responsibilities

| Layer | Path | Responsibility |
|-------|------|----------------|
| Binary Reading | `archive.py` | FArchive binary reader |
| Package Management | `package.py`, `parse_uasset.py` | Package bundling, Provider abstraction |
| Version Management | `versioning.py` | VersionContainer, EUEVersion |
| Type Mapping | `mappings.py` | UE type mapping (.usmap/.jmap) |
| Pipeline | `pipeline/` | Parsing pipeline orchestration: stages, memory, error handling |
| Core API | `core/` | parse_single / parse_batch / diff_single |
| Serializers | `serializers/` | Summary/Import/Export/PropertyTag |
| Parsers | `parsers/` | 40+ property type parsers |
| Data Models | `models/` | UEdGraph/Node/Pin, ParseResult |
| IR | `ir_builder.py`, `models/ir.py` | PackageIR construction |
| Renderers | `renderers/` | JSON/Markdown output |
| Blueprint | `blueprint/` | Variable/transform/component extraction |
| Graph | `graph/` | Execution/data flow tracing |
| Kismet | `kismet/` | Bytecode decompilation |
| Linker | `link/` | Two-phase object graph reconstruction |

**Related**: [FArchive](FArchive) · [IR](IR) · [Parsers](../03-Core-Modules/Parsers)
