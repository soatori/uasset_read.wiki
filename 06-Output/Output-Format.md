# Output Format Specification

> **Status: current — `format: "uasset_read.package"`, `format_version: "2.0"`
> (`v0.6.0-dev`).** Semantic JSON 1.x is **deleted**, not an alternative current
> output. Markdown output is **deleted**. The v1 pipeline that produced both is
> gone from `src/`.

## One Document Per Package

The public output boundary is a **package**, not a selected primary asset. Every
export stays addressable in `objects[]`; `bIsAsset` adds the `asset` role to an
object and never filters other objects out of the document.

The contract lives beside the source in the main repository:

- `docs/designs/contract/package_document_v2.schema.json` — the JSON Schema
  (`$defs` root title `PackageDocument v2`)
- `docs/designs/contract/package_document_v2.example.json` — a filled example
- `docs/designs/2026-08-26-package-first-uasset-parser-refactor.md` — the
  authoritative target architecture that this contract implements

The producing code is `project_document()` in
`src/uasset_read/projection.py`; the model it projects is `PackageDocument`
in `src/uasset_read/models/document.py`.

## Top-Level Keys

**Required (10), always present:**

| Key | Type | Notes |
|-----|------|-------|
| `format` | string | const `"uasset_read.package"` |
| `format_version` | string | const `"2.0"` |
| `view` | string | `"semantic"` \| `"raw"` \| `"debug"` |
| `depth` | string | `"package"` \| `"object"` \| `"asset"` \| `"decode"` |
| `source` | object | `SourceInfo`: where the bytes came from |
| `package` | object | `PackageInfo`: package-level header facts |
| `objects` | array | `ObjectEntry[]`, one row per export |
| `payloads` | array | `PayloadDescriptor[]` — always `[]` today, see below |
| `diagnostics` | array | `Diagnostic[]`, structured failure reporting |
| `summary` | object | `Summary`: counts and asset id list |

**Optional (5), present only when the projection produced them:**

| Key | Type | When it appears |
|-----|------|-----------------|
| `relations` | array | `Relation[]`; dropped only if `sections` excludes it (Python-side) |
| `dependencies` | array | `Dependency[]` import rows; dropped only if `sections` excludes it |
| `next_offset` | integer | pagination cursor, or byte-budget cursor |
| `truncation` | object | pagination info block, or the `max_bytes` budget block |
| `debug` | object | `view: "debug"` only: `total_objects`, `total_relations`, `total_diagnostics` |

## `view` and `depth`

- `view` selects **how much of each object and header is serialised**:
  `semantic` (identity, roles, status, coverage, bounded `properties_summary`),
  `raw` (adds `flags`, `serial_region`, `package.total_header_size`, the full
  `properties` bag), `debug` (raw plus the `debug` block).
- `depth` selects **how far the parse itself went**: `package` (headers only),
  `object` (properties), `asset` (semantic), `decode` (full). A projection can
  never ask for a deeper `depth` than the document was parsed at; the projection
  raises instead of fabricating fields, and drops `semantic`/`coverage` below
  `asset` and `properties`/`properties_summary` below `object`.

**CLI:** `--depth` is a real flag; `view` is not. Every CLI run emits
`"view": "semantic"`. Both are Python-side parameters of
`project_document(doc, view=..., depth=...)` — see [[06-Output/Formatters|Formatters]].

## Section Schemas

### `source` — `SourceInfo`

Required: `kind`, `name`, `size`. `kind` enum: `loose` | `pak` | `iostore` |
`memory`. **Only `loose` can be produced today**; the other three are reserved
literals in the contract, and the PAK/IoStore readers that would produce them do
not exist. Verified example:

```json
{"kind": "loose", "name": "Lyra_PM_Concrete.uasset", "size": 1302}
```

### `package` — `PackageInfo`

Required: `name`, `layout`, `package_flags`.
Properties: `name`, `layout`, `engine_version`, `compatible_engine_version`,
`package_flags`, `total_header_size`, `export_count`, `import_count`,
`name_count`.

- `layout` enum: `legacy` | `zen`. **Only `legacy` is produced today** — the Zen
  package reader is target work and no Zen sample exists in the corpus.
- `total_header_size` appears only in the `raw` and `debug` views.
- `package_flags` is a bitfield integer.
- `engine_version` / `compatible_engine_version` are version strings such as
  `"5.0.0.18688576"`.
- `package.name` can legitimately be `""` on real fixtures; the shared
  CLI/Python/Agent test asserts presence of the key, not a non-empty value.

### `objects[]` — `ObjectEntry` (wire shape of model class `ObjectRecord`)

Required: `id`, `name`.
Properties: `id`, `table_index`, `name`, `class`, `roles`, `serial_region`,
`status`, `properties`, `properties_summary`, `semantic`, `coverage`,
`diagnostics`, `flags`.

- `id` is `"export:<index>"`. `objects[]` is built from the export map; imports
  appear as `dependencies[]` rows and as `"import:<index>"` relation targets.
- `roles` enum items: `asset`, `generated_class`, `class_default_object`,
  `metadata`, `subobject`, `graph`, `payload_owner`. Roles are stacked labels,
  not a filter. **The legacy reader assigns only** `asset` (from `bIsAsset`),
  `class_default_object` (name starts with `Default__`) and `generated_class`
  (name ends with `_C` and is not a CDO); the other four literals are
  contract-reserved.
- `status.parse` enum: `complete` | `partial` | `opaque` | `failed`.
- `status.semantic` enum: `complete` | `partial` | `unavailable` | `not_requested`.
- `coverage[]` items: `feature`, `status`, optional `detail`; `status` enum:
  `present` | `partial` | `missing` | `unsupported`.
- `properties_summary` (semantic view) is `{properties, property_count}` —
  names and scalars, containers collapsed to kind + length, never elements or
  raw bytes; values that `normalize_property_bag` already length-bounded (bytes,
  opaque) pass through untouched. At most 100 names are listed and
  `property_count` reports the true total. The full bag is only in `raw`/`debug`.
- `properties`, `flags`, `serial_region` (`{offset, size}`) appear in the `raw`
  and `debug` views.
- `ObjectEntry` declares `diagnostics` as a possible property; the current
  projection attaches per-object diagnostics only through the top-level
  `diagnostics[]` array.

A verified semantic-view row at `--depth decode` (from
`tests/samples/ALS_FootstepDataTable.uasset` in the main repository, truncated
for length only):

```json
{
  "id": "export:1",
  "table_index": 1,
  "name": "FootstepDataTable",
  "class": "DataTable",
  "roles": ["asset"],
  "status": {"parse": "complete", "semantic": "complete"},
  "properties_summary": {
    "properties": {
      "RowStruct": {"kind": "value", "type": "ObjectProperty", "value": {"source": "import_map", "import_index": 9, "object_name": "ALSHitFX", "class_name": "ScriptStruct", "outer_name": "None"}},
      "RowStructName": {"kind": "value", "type": "NameProperty", "value": "ALSHitFX"}
    },
    "property_count": 3
  },
  "semantic": {"kind": "data_table", "table_type": "DataTable", "row_struct": "ALSHitFX", "row_count": 0},
  "coverage": [{"feature": "handler.DataTableHandler", "status": "present"}]
}
```

The `semantic` block is handler-owned, so its keys vary per asset type; the key
set above is what the `DataTable` handler emits.

### `relations[]` — `Relation`

Required: `kind`, `from`, `to`. Optional `target_path` is a display convenience:
the peer object's name for an export, or `"<package>.<object>"` for an import.
`kind` enum: `outer_of`, `class_of`, `generated_class_of`, `default_object_of`,
`template_of`, `super_of`, `depends_on`, `preload_of`, `references`. Relations
are scoped to the returned object page.

### `dependencies[]` — `Dependency`

Required: `index`, `class`, `object_name`; `package_name` is also emitted. This
is the import table, projected one hop from the page's relation targets
(`view: "semantic"` keeps only imports reachable as targets;
`list_dependencies` pages the full set).

### `payloads[]` — `PayloadDescriptor`

Schema keys: `id`, `owner`, `kind`, `source_region`, `offset`, `stored_size`,
`logical_size`, `compression`, `status`, `hash`. Enums: `kind` =
`texture_mip` | `audio` | `mesh_vertex` | `mesh_index` | `bulk_data` | `other`;
`source_region` = `main` | `uexp` | `ubulk` | `uptnl` | `ucas`; `status` =
`available` | `external` | `missing` | `unsupported`.

**Current state: `payloads` is often empty at default depths.** The key is
schema-required. Cooked `.uexp`/`.ubulk` sidecars can be extracted on demand via
`agent_tools.extract_payload` (BulkData header mapping). Zen/`.ucas` and other
container-backed regions remain deferred; do not assume every document carries
non-empty `payloads` entries.

### `diagnostics[]` — `Diagnostic`

Required: `severity`, `code`, `message`, `stage`.
`severity` enum: `info` | `warning` | `error` | `critical`.
`effect` enum: `semantic_loss` | `data_loss` | `parse_failure` | `recovery`.
The contract also declares `object_id`, `property_path`, `offset`, `size`,
`recoverable`, `count`.

**What the current serialiser emits (`Diagnostic.to_dict()`):** `severity`,
`code`, `message`, `stage` always; `object_id`, `offset`, `size`, `effect` only
when set; `recoverable` only when `false`. `property_path` and `count` are
**contract-declared but not emitted** by today's `Diagnostic` model — treat them
as **target** fields. Exception: the projection's synthetic `TRUNCATED` /
`BUDGET_EXHAUSTED` entries are built as plain dicts in `projection.py` and
carry `"recoverable": true` explicitly.

```json
{
  "severity": "warning",
  "code": "EXPORT_TRAILING_BYTES_UNCONSUMED",
  "message": "Export 0 (PackageMetaData) leaves 57 undecoded bytes after the tagged properties (class MetaData)",
  "stage": "objects.export",
  "object_id": "export:0",
  "effect": "semantic_loss"
}
```

### `summary` — `Summary`

Required: `object_count`, `asset_object_ids`. Also emitted: `total_imports`,
`total_exports`. `asset_object_ids` is the list of object ids carrying the
`asset` role — a non-empty `objects[]` with an empty `asset_object_ids` is
normal for packages of plain sub-objects.

### `next_offset` / `truncation`

Two distinct `truncation` shapes:

- pagination: `{total, offset, returned, truncated}` (`truncated` is `1`/`0`)
- byte budget: `{reason: "max_bytes", budget, actual, objects_dropped}`,
  accompanied by a `TRUNCATED` diagnostic and, when zero objects fit, a
  `BUDGET_EXHAUSTED` diagnostic whose message carries the retry hint.

## Removed Output Paths

| Thing | Status |
|-------|--------|
| Semantic JSON 1.x envelope (`format: "uasset_read.asset_semantic"`, single primary export) | **deleted** with the v1 pipeline; `docs/formats/uasset/semantic-json.md` in the main repository is marked historical |
| `MarkdownRenderer`, the `renderers/` package, `RENDERER_REGISTRY`, `--markdown` | **deleted**; see [[06-Output/Renderers|Renderers]] |
| `build_semantic_ir`, `project_semantic`, `validate_semantic_document`, `render_semantic_json`, `PackageIR`, `SemanticIR`, `ir_builder.py` | **deleted**; zero matches in `src/` |
| `--legacy-json`, `--list-formats`, `--diff`, `--include-parent-assets`, `--asset-root` | **retired flags** that error out（`--batch`/`--batch-format` 为在用批处理参数；parent-asset 于 2026-09-10 退役）; see [[06-Output/CLI|CLI]] |
| Domain formats promoted to top level (Blueprint, Material, DataTable, …) | **superseded** — domain semantics now nest under `objects[].semantic` |

Do not add a second competing output specification to this page. Domain semantic
blocks under `objects[].semantic` are handler-owned and vary per asset type;
their presence does not prove coverage — read `status`, `coverage` and
`diagnostics`.

## Related

- [[06-Output/CLI|CLI]] — how to produce this document from a shell
- [[06-Output/Formatters|Formatters]] — views, selection, pagination, byte budget
- [[06-Output/Renderers|Renderers]] — **historical** record of the removed renderer system
- [[03-Core-Modules/Models|Models]] — the Python model classes behind these keys
