# Parsing Pipeline

> **Status: current — package-first pipeline (`uasset_read` 0.6.0-dev, v4 output contract).** This page documents implemented code. The target architecture and migration gates live in `docs/designs/2026-08-26-package-first-uasset-parser-refactor.md` in the main repository. Everything this page described before Phase 6 was deleted; that material is preserved below as **historical** only.

## Current overview

`parse_package_document()` reads a legacy `.uasset`/`.umap` straight from binary and returns a `PackageDocument`. There is one parse path and one output document — no v1 side-by-side pipeline, no `PackageIR` stage, no renderer selection.

```
.uasset / .umap
   ↓  open_package_bundle(path) → PackageBundle            package.py:238
      bundle.open_archive() → PackageArchive over a SliceReader — no second file open
   ↓  header
      read_package_summary → PackageFileSummary           serializers/package_summary.py:682
      build_version_context_from_summary → VersionContext  versioning.py:98
      read_name_table → name map
   ↓  object tables
      read_import_map, read_export_map, resolve_class_name
      read_depends_map, read_preload_dependencies
   ↓  properties (bounded, per export)
      parse_properties_from_export                    parsers/property_parser.py:1088
      normalize_property_bag                          parsers/properties_v2.py:8
   ↓  records
      ObjectRecord / ObjectRef / ObjectStatus /
      CoverageEntry / Region / Relation / Dependency   models/object_model.py
   ↓  semantic decoration
      run_handlers(...) → (semantic, coverage, diagnostics)   parsers/asset_types/handlers_impl.py:75
                                              (called from parsers/legacy_reader.py:702)
   ↓  projection
      project_document(...) → dict                     projection.py:121
```

Every name above was read from `src/` — the call sites are in `package.py` and `parsers/legacy_reader.py`. (A former `v2/` subpackage was flattened into `package.py`, `projection.py`, `agent_tools.py`, `parsers/`, `models/` and `archive.py`.)

### Entry point

```python
from uasset_read import parse_package_document   # public: uasset_read.__all__

doc = parse_package_document("file.uasset")            # depth defaults to "asset"
doc = parse_package_document(
    "file.uasset",
    tolerant=True,
    mappings_path="path/to.usmap",
    game="SomeGame",
    depth="decode",          # package | object | asset | decode
    object_ids=["export:3"],
)
```

`package.py` discovers a `PackageBundle`, opens its `PackageArchive`, hands it to `LegacyPackageReader.read(depth=…, object_ids=…)` and closes the archive in a `finally` block. Parent-asset resolution (`resolve_parents`/`parent_root`/`parent_resolver.py`) was retired 2026-09-10.

### Object selection is `export:N` only

When `object_ids` is supplied, `legacy_reader.py` builds the target set from ids that start with `export:` and parses only those exports; `object_ids=None` parses all objects. Selection by id exists **only** as this Python parameter — there is no `--object`/`--objects` CLI flag.

### Bounded, fault-tolerant reads

- Each export's serial region is bounded through `set_read_range()`, enforced by `_check_read_range()` inside the base `FArchive.read()` (`archive.py:99`).
- A property-parse failure on one export does not stop the others; unexpected exception types propagate.
- Memory is gated by `ResourceBudget` (`memory_safety.py`).
- No v1 class-handler dispatch happens in the property stage; v2 handlers consume the normalized property bag plus bounded extras (`legacy_reader.py`).

### v4 output requires a full-decode document

`project_document(document, *, mode="normal"|"debug")` refuses anything but a
full decode document: projecting a document parsed at a shallower depth raises
`ValueError: v4 output requires a full depth='decode' document; got depth=…`
(`projection.py`). Parsed depth is carried on the document
(`PackageDocument.depth`) and remains a **parse input** of
`parse_package_document(..., depth=...)` — it is not an output surface. There
are no `view` / `sections` / `limit` / `max_bytes` parameters, and the CLI has
to offer no `--depth` / `--limit` / `--max-bytes` flags: one package in, one
full document out (`normal` or `debug`).

### Handler stage

`run_handlers()` is defined in `parsers/asset_types/handlers_impl.py:75` and called from `parsers/legacy_reader.py:702`, returning the tuple `(semantic, coverage, diagnostics)` that fills `ObjectRecord.semantic`, `.coverage` and per-object diagnostics.

The registry `_HANDLERS` is a **list of 21 entries covering 20 distinct classes** — `BlueprintFamilyHandler` is registered twice (Blueprint and AnimBlueprint). Handler classes defined in `handlers_impl.py` (21) — note that `AssetHandler` is a `Protocol` describing the handler contract, **not** a registered handler. ~12 of the classes inherit the `_SupportsClasses` mixin (declare a `classes` tuple, get a shared `supports()`); handlers whose matching is not plain class-name membership keep a custom `supports()`:

`AnimBlendSpaceHandler`, `AnimCompositeHandler`, `AnimLayerInterfaceHandler`, `AssetHandler` *(Protocol)*, `BlueprintFamilyHandler`, `DataTableHandler`, `MaterialFunctionHandler`, `MaterialHandler`, `MaterialInstanceHandler`, `MaterialParameterCollectionHandler`, `MeshHandler`, `NiagaraHandler`, `PhysicalMaterialHandler`, `PhysicsAssetHandler`, `SkeletonHandler`, `SoundHandler`, `StringTableHandler`, `TextureHandler`, `TexturePayloadHandler`, `UserDefinedEnumHandler`, `UserDefinedStructHandler`

Handlers can declare a capability tier (`summary` / `decoded`, per the `AssetHandler` docstring); undeclared handlers are summary-tier.

Blueprint decode depth is real and current: graph/node/pin decode, declaration, SCS components, and `NewVariables` with `VarType` decoded as `FEdGraphPinType` (`handlers_impl.py` `_extract_variables`; the code comment at `:1145` records that the struct is decoded by `binary_or_native_handlers`), plus Kismet decompilation reached through `kismet/decompile_bridge.py` (`legacy_reader.py:1101`). Proven by the sample contracts in `tests/test_samples.py`.

### Property stage scale

`parsers/property_parser.py` defines **26** `parse_*_property` readers covering all 43 property type names (type strings map directly onto base readers — no separate alias callables), dispatched from `parse_property_value()` (`parsers/property_parser.py:284`). Unversioned properties are **not** implemented: there is no `SchemaProvider` anywhere in `src/`; only a partial mapping-driven `.usmap` path exists in `parsers/property_parser.py`, reachable via `mappings_path`/`--mappings`.

## Module responsibilities (current)

| Layer | Path | Responsibility |
|-------|------|----------------|
| Public API | `package.py` | `parse_package_document()`, `open_package_bundle()` |
| Package reader | `parsers/legacy_reader.py` | Legacy binary reader, document assembly |
| Object model | `models/object_model.py` | `ObjectRecord`, `ObjectStatus`, `CoverageEntry`, `Region`, `Relation`, `Dependency`, `ObjectRef` |
| Document model | `models/document.py` | `PackageDocument`, `PackageInfo`, `Summary` |
| Binary reading | `archive.py` + `sources.py` | `FArchive`, `ByteArchive`, `ArchiveLike`, `SourceInfo`; `ByteSource` (Protocol), `FileSource`, `CompositeSource` |
| Package bundling | `package.py` | `PackageBundle`, `PackageArchive`, `FileSystemPackageProvider` |
| Version management | `versioning.py` | `VersionContext`, `EngineVersion`, `MappingInfo` |
| Serializers | `serializers/` | summary, name/import/export maps, `read_property_tag` |
| Property parsing | `parsers/property_parser.py` | tagged property values |
| Semantic handlers | `parsers/asset_types/handlers_impl.py` | per-class semantic decoration + coverage |
| Blueprint graph | `serializers/blueprint_graph.py` + `graph*.py` | graph/node/pin decode support |
| Kismet | `kismet/` | bytecode extraction, decompilation, `decompile_bridge.py` |
| Projection | `projection.py` | view/depth/sections, byte budget, `uasset_read.package` envelope |
| Payload refs | `models/payloads.py` | cooked sidecar discovery + BulkData mapping (Zen/`.ucas` deferred) |
| Agent tools | `agent_tools.py` | 2 transport-agnostic tool functions (`inspect_package`, `extract_payload`) |
| CLI | `cli.py` | argument surface, retired-flag rejection |

Containers: `open_package_bundle(path)` (module-level, `package.py`) is used by `parse_package_document` (`package.py`) and by `extract_payload` (`agent_tools.py`); the `FileSystemPackageProvider` method keeps a `budget=` parameter with a `ResourceBudget.reserve` guard. The old `provider=`/`budget=` kwargs and `PackageBundle.provider` field were removed in the 2026-09 cleanup; `PackageBundle.container("filesystem")` remains. **Current** provider is filesystem-only. PAK and IoStore providers are **target** — no reader exists (`FPak`/`FPakInfo`/`PakFileReader` have zero matches in `src/`).

## Historical: the v1 pipeline (superseded, deleted)

The following appeared on this page as current and **no longer exists anywhere in `src/`** — kept here only so old notes and third-party write-ups can be recognised:

- `pipeline/` and `pipeline/core.py` with `parse_package()`, `parse_uasset_with_linker()`, `parse_package_lazy()`, `_cleanup_archive_diagnostics()` (consolidation task #458)
- `ir_builder.py` and `build_package_ir()` producing `PackageIR → ExportIR → GraphIR → NodeIR → PinIR`; `models/ir.py`
- `semantic/` — `build_semantic_ir()` → `project_semantic()` → `validate_semantic_document()` → `render_semantic_json()`
- `renderers/` and `MarkdownRenderer` (Markdown output is **wontfix**, issue #643)
- `core/`, `link/` (`PackageLinker`), `graph/`, `blueprint/`, `cpp_gen/`
- `ParseResult`, `EUEVersion` — no such symbols in `src/`

Output routing was likewise two-track (`JSON` via the semantic pipeline, `Markdown` via a renderer). **Current** output is a single `uasset_read.package` document (`format_version: "4.0"`, modes `normal`/`debug`); `--legacy-json`, `--markdown`, `--list-formats`, `--diff` and `--batch` are all rejected as unknown arguments (the batch mode that briefly existed in the v2/v3 era was retired with the 2026-09-28 v4 output amendment).

Animation is **not** an IR module any more: AnimBlueprint state machines are extracted inline by `handlers_impl.BlueprintFamilyHandler`; graph IR is **gone**. See [[02-Architecture/IR|IR]].

**Related**: [[02-Architecture/FArchive|FArchive]] · [[02-Architecture/IR|IR]] · [[03-Core-Modules/Parsers|Parsers]] · [[06-Output/CLI|CLI]] · [[06-Output/Output-Format|Output-Format]]
