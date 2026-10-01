# Public API Reference

> **Status: current — `uasset_read` 0.6.0-dev, v4 output contract.** The public surface is
> exactly the four names in `uasset_read.__all__`. Everything else in the
> package is internal and carries no stability promise. The v1 functions this
> page used to document (`parse_single`, `parse_batch`, `diff_single`,
> `list_formats`) and the `semantic/`, `renderers/`, `blueprint/`, `graph/`,
> `link/`, `pak/`, `iostore/`, `bulk/`, `objects/` modules **were removed with
> the v1 pipeline and do not exist in `src/`** — see
> [Removed with v1](#removed-with-the-v1-pipeline-historical).
>
> Target architecture: `docs/designs/2026-08-26-package-first-uasset-parser-refactor.md`
> in the main repository. That document is a design, not an implemented API list.

## Public surface

`uasset_read.__all__`:

| Name | Kind | Verified location |
|------|------|-------------------|
| `__version__` | str (`'0.6.0-dev'`) | `src/uasset_read/__init__.py` |
| `parse_package_document` | function | `src/uasset_read/package.py` |
| `ParseError` | exception | `src/uasset_read/exceptions.py` |
| `FArchive` | class | `src/uasset_read/archive.py` |

There are no other public names. The claim of "~400 symbols" that this page
previously made described the removed v1 surface.

## `parse_package_document`

Exact signature (introspected from `src/`):

```python
parse_package_document(
    file_path: str | Path,
    *,
    tolerant: bool = True,
    mappings_path: str | None = None,
    game: str | None = None,
    depth: Literal["package", "object", "asset", "decode"] = "decode",
    object_ids: list[str] | None = None,
) -> PackageDocument
```

Everything after `file_path` is **keyword-only**.

| Parameter | Meaning |
|-----------|---------|
| `file_path` | Path to a `.uasset` / `.umap` file |
| `tolerant` | Tolerant mode is the default; `False` is strict |
| `mappings_path` | `.usmap` type-mapping file |
| `game` | Enable game-specific property readers |
| `depth` | `package` (headers only) · `object` (properties) · `asset` (semantic) · `decode` (full) |
| `object_ids` | Restrict output to the listed object ids |

> `resolve_parents` / `parent_root` were removed 2026-09-10 when parent-asset resolution was retired (Gate G; D1 §7).

Docstring first line: *"Parse a .uasset/.umap and return a PackageDocument."*

```python
from uasset_read import parse_package_document

doc = parse_package_document("tests/samples/BP_CombatCharacter.uasset", depth="asset")
for obj in doc.objects:
    print(obj.id, obj.name, obj.class_name, obj.status.parse)
```

The returned `PackageDocument` is the same object the CLI and the agent tools
project from, so no second parse is needed. `depth` / `object_ids` select parse
work; `mode` (`normal` / `debug`) selects the output surface.

## What you get back

`PackageDocument` fields (`src/uasset_read/models/document.py`):

`package`, `objects`, `relations`, `dependencies`, `diagnostics`, `summary`, `depth`

`ObjectRecord` fields (`src/uasset_read/models/object_model.py`):

`table_index`, `name`, `class_name`, `class_ref`, `outer_ref`, `super_ref`,
`template_ref`, `flags`, `roles`, `serial_region`, `status`, `properties`,
`semantic`, `coverage`

Status and coverage are explicit, not implied by missing keys:

| Field | Allowed values |
|-------|----------------|
| `ObjectStatus.parse` | `complete` \| `partial` \| `opaque` \| `failed` |
| `ObjectStatus.semantic` | `complete` \| `partial` \| `unavailable` \| `not_requested` |
| `CoverageEntry.status` | `present` \| `partial` \| `missing` \| `unsupported` |
| `Relation.kind` | `outer_of`, `class_of`, `generated_class_of`, `default_object_of`, `template_of`, `super_of`, `depends_on`, `preload_of`, `references` |
| `PackageInfo.layout` | `legacy` \| `zen` — **only `legacy` is produced today**; no Zen reader exists |
| `SourceInfo.kind` | `loose` \| `pak` \| `iostore` \| `memory` — **reserved literals**; only `loose` can appear today |

Every export stays addressable: `roles` adds a role (for example asset vs.
sub-object) and never filters other objects out of `objects`.

## Serialized form

When a document is projected to JSON (`src/uasset_read/projection.py`):

- `format` == `"uasset_read.package"`
- `format_version` == `"4.0"`
- `mode` ∈ `normal` \| `debug`
- Required top-level keys (13): `format`, `format_version`, `mode`, `source`,
  `package`, `summary`, `objects`, `relations`, `dependencies`, `projections`,
  `payloads`, `sidecars`, `diagnostics`
- Optional top-level key: `debug` (debug mode only)

Machine-readable contract: `tests/package_document_v4.schema.json` (main repository)
in the main repository (frozen 2026-09-28; the v2/v3 contract files were
deleted at the v4 freeze).

Note the wire/model naming difference: schema definition `ObjectEntry` is the
serialized shape of the `ObjectRecord` model class.

## No views, no output selection

There is no `view`, `depth`, `sections`, `offset`, `limit` or `max_bytes`
parameter anywhere in the public surface: `project_document(document, *,
mode="normal"|"debug")` is the sole envelope producer and always emits the full
document. `depth` and `object_ids` on `parse_package_document` are **parse
inputs**, not output surfaces; the CLI exposes neither. See [[06-Output/CLI|CLI]]
for the exact CLI surface.

## Agent tools (internal)

`src/uasset_read/agent_tools.py` defines two public tool functions:
`inspect_package(file_path, *, mode="normal")` (returns exactly the projected
document) and `extract_payload(file_path, payload_id, *, max_bytes=65536,
export_index=None)`.

`extract_payload` extracts cooked sidecar bytes (`.uexp`/`.ubulk`) when an
export index can be resolved from `payload_id` or the keyword argument. When
the index is unknown — or discovery fails — it returns
`code="PAYLOAD_EXTRACTION_DEFERRED"` with `available_ids=[]`. Zen/`.ucas`
remains deferred.

## Handlers (internal)

`src/uasset_read/parsers/asset_types/handlers_impl.py` defines 21 `*Handler` classes — 20 concrete
handlers plus the `AssetHandler` structural `Protocol` (`handlers_impl.py:20`).
The internal `_HANDLERS` list holds 21 instances of those 20 concrete classes
(`BlueprintFamilyHandler` is registered twice — once for the
`Blueprint`/`BlueprintGeneratedClass` pair under domain `blueprint`, once for the
`AnimBlueprint`/`AnimBlueprintGeneratedClass` pair under domain `anim_blueprint`;
`handlers_impl.py:1236-1238`); `AssetHandler` is a `Protocol` and is
**not** itself registered:

`AnimBlendSpaceHandler`, `AnimCompositeHandler`, `AnimLayerInterfaceHandler`,
`AssetHandler` *(Protocol, not registered)*, `BlueprintFamilyHandler`, `DataTableHandler`,
`MaterialFunctionHandler`, `MaterialHandler`, `MaterialInstanceHandler`,
`MaterialParameterCollectionHandler`, `MeshHandler`, `NiagaraHandler`,
`PhysicalMaterialHandler`, `PhysicsAssetHandler`, `SkeletonHandler`,
`SoundHandler`, `StringTableHandler`, `TextureHandler`,
`TexturePayloadHandler`, `UserDefinedEnumHandler`, `UserDefinedStructHandler`

Verified real at `depth="decode"`: **VarType decoding** (`FEdGraphPinType`,
`handlers_impl.py`) and **Kismet decompilation** (`parsers/legacy_reader.py` calling
`extract_kismet_decompiled` in `src/uasset_read/kismet/decompile_bridge.py`),
covered by the sample contracts in `tests/test_samples.py`.

Not implemented: **C++ skeleton generation** (no `cpp_gen/` in `src/`) — and
retired as a target by the 2026-09-28 v4 amendment. Parent-asset resolution was retired 2026-09-10 (Gate G product decision); these
are out of scope, not API gaps to work around.

Graph IR and the former animation IR modules are gone. AnimBlueprint state
machines are extracted inline by `BlueprintFamilyHandler`
(`parsers/asset_types/handlers_impl.py`). There is **no** `models/ir.py` and
**no** `models/ir_anim.py`.

## Internal modules you may see referenced

These exist but are not part of the promised surface; treat their contents as
subject to change:

| Module | Verified entry points |
|--------|----------------------|
| `src/uasset_read/constants.py` | bounded-count limits (`MAX_NAME_COUNT`, `MAX_IMPORT_COUNT`, `MAX_EXPORT_COUNT`, `MAX_PROPERTY_COUNT`, `MAX_FSTRING_LENGTH`) |
| `src/uasset_read/models/core.py` | serialization models that map the UE binary format directly: `FEdGraphPinType`, `UEdGraph`, `UEdGraphNode`, `UEdGraphPin`, `FMemberReference` |
| `src/uasset_read/models/properties.py` | property value models: `PropertyTag`, `StructValue`, `MapValue`, `SoftObjectPathValue` |
| `src/uasset_read/versioning.py` | `FRAMEWORK_GUID`, `CORE_GUID`, `FORTNITE_GUID`, `RELEASE_GUID` |
| `src/uasset_read/serializers/` | `read_package_summary` (`package_summary.py`), `read_property_tag` (`property_tags.py`) |
| `src/uasset_read/parsers/custom_properties.py` | `register_custom_property`, `handle_custom_property` |
| `src/uasset_read/parsers/property_parser.py` | tagged-property path; mapping-driven unversioned path is **partial** |
| `src/uasset_read/kismet/` | `FKismetArchive`, `decompile_bridge expression results (generators retired 2026-09-10)`, `parse_bytecode_stream`, `extract_kismet_decompiled`, `FunctionScriptReadResult`, `UE5_SERIALIZATION_CONTROL_VERSION` (= 1011) |
| `src/uasset_read/package.py` | package bundle discovery |

Library code returns structured diagnostics and does not configure
process-global logging.

## Removed with the v1 pipeline (historical)

The following have **zero occurrences in `src/`** and must not be used. Each
module directory below is absent, so every symbol once documented under it is
unavailable:

- `src/uasset_read/semantic/` — Semantic JSON 1.x builder/renderer stack
  (`build_semantic_ir`, `project_semantic`, `validate_semantic_document`,
  `render_semantic_json`, `SemanticIR`, …)
- `src/uasset_read/renderers/` — the renderer system, including Markdown
  output (`MarkdownRenderer`, `RENDERER_REGISTRY`)
- `src/uasset_read/pipeline/`, `src/uasset_read/core/`,
  `src/uasset_read/ir_builder.py` — v1 orchestration
- `src/uasset_read/link/` — linker/UObject layer (`PackageLinker`,
  `UObjectInstance`)
- `src/uasset_read/graph/`, `src/uasset_read/blueprint/` — graph-execution and
  blueprint-extraction layers; now handled by `serializers/blueprint_graph.py`
  and `parsers/asset_types/handlers_impl.py`
- `src/uasset_read/pak/`, `src/uasset_read/iostore/`, `src/uasset_read/bulk/`,
  `src/uasset_read/objects/`, `src/uasset_read/cpp_gen/` — **do not exist**;
  there is no PAK reader, no IoStore reader, no bulk-data API and no C++
  generator in this build
- Functions `parse_single`, `parse_batch`, `diff_single`, `list_formats`,
  `parse_package`, `parse_uasset`, `parse_uasset_with_linker`
- Graph-IR classes `PackageIR`, `ExportIR`, `GraphIR`, `NodeIR`, `PinIR` and
  the file `models/ir.py`
- Model classes this page once listed that have **no definition anywhere in
  `src/`**: `BlueprintMetadata`, `BlueprintVariable`, `BlueprintFunction`,
  `BlueprintEvent`, `BlueprintInterface`, `FunctionParameter`,
  `MulticastDelegate`, `VectorValue`, `RotatorValue`, `ScaleValue`,
  `format_transform_value`. Blueprint data is reached through
  `ObjectRecord.semantic` on a `BlueprintFamilyHandler` result, not through
  those classes.

The retired CLI flags `--legacy-json`, `--markdown`, `--list-formats`,
and `--diff` now exit with an error stating they were removed
together with the v1 pipeline. The 2026-09 cleanup additionally deleted
`debug.py` (hex-view chain: `HexViewEntry`, `_record_hex_view`,
`get_mmap_info`), `bounded_events.py` (`BoundedEventBuffer`), `config.py`
(the `--tolerant` CLI flag became `--strict`; LogConfig and log cleanup retired 2026-09-10), and
`parsers/asset_types/handlers.py` (superseded by `handlers_impl.py`);
`OffsetRangeDiagnostic`/`DiagnosticSeverity` and `ErrorContext`
(`ParseError.context`) are gone too.

**Related**: [[06-Output/CLI|CLI]] · [[02-Architecture/Pipeline|Pipeline]] ·
[[07-Dev-Guide/Testing|Testing]]
