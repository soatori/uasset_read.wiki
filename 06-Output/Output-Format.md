# Package Document (v4 Output Format)

> **Status: current — `format: "uasset_read.package"`, `format_version: "4.0"`
> (`v0.6.3`, 2026-09-28 v4 amendment).** Semantic JSON 1.x is **deleted**,
> Markdown output is **deleted**, and the v2/v3 envelopes (`"2.0"` / `"3.0"`,
> `view`/`depth`/pagination/`max_bytes` output surfaces) are **superseded** —
> their contract files were deleted at the v4 freeze.

## One Document Per Package

The public output boundary is a **package**, not a selected primary asset. Every
export stays addressable in `objects[]`; `bIsAsset` adds the `asset` role to an
object and never filters other objects out of the document.

The product is a single-package, single-output parser: both modes emit the full
document parsed at `depth="decode"`. There is **no object selection, no
pagination, and no byte budget** on the public output surface.

The contract lives beside the source in the main repository:

- `tests/package_document_v4.schema.json` (main repository) — the frozen JSON
  Schema (Draft 2020-12, title `PackageDocument v4`, `additionalProperties: false`)
- `docs/designs/2026-08-26-package-first-uasset-parser-refactor.md` — the
  authoritative target architecture; its 2026-09-28 v4 output amendment defines
  this contract

The producing code is `project_document()` in `src/uasset_read/projection.py`
(the **sole** envelope producer); the model it projects is `PackageDocument` in
`src/uasset_read/models/document.py`. The file writer is
`write_projected_document()` in `src/uasset_read/projections/bundle.py`.

## Modes, Not Views

Exactly two public output modes; no `agent`/`raw`/`semantic`/`view`/`depth`
modes exist:

| `mode` | Meaning |
|--------|---------|
| `normal` (default) | Full document: ordered properties, safe decoded values, static Blueprint semantics. No offsets, physical ranges, raw bytes, parse traces, or byte accounting. |
| `debug` | `normal` plus an evidence block: the top-level `debug` object (seven arrays) and any nested `debug_evidence` the contract permits. |

**Parity rule (frozen):** stripping the top-level `debug` block and every
nested `debug_evidence` key from a `debug` document, then normalizing `mode` to
`normal`, must reproduce the `normal` document byte-for-byte. Physical evidence
(`offset`, ranges, raw bytes) never rides common output.

Parse depth is an *input* (`parse_package_document(file_path, ..., depth=...)`),
not an output surface; v4 output requires a full `depth="decode"` document and
`project_document()` raises otherwise
(`ValueError: v4 output requires a full depth='decode' document`).

## Top-Level Keys

**Required (13), always present in both modes** (verified against
`tests/samples/ALS_FootstepDataTable.uasset`):

| Key | Type | Notes |
|-----|------|-------|
| `format` | string | const `"uasset_read.package"` |
| `format_version` | string | const `"4.0"` (`projection.FORMAT_VERSION`) |
| `mode` | string | `"normal"` \| `"debug"` |
| `source` | object | `SourceInfo`: where the bytes came from |
| `package` | object | `PackageInfo`: package-level header facts |
| `summary` | object | counts and asset id list |
| `objects` | array | one row per export, every export preserved |
| `relations` | array | typed object-to-object edges |
| `dependencies` | array | the import table |
| `projections` | array | embedded type-aware projection records |
| `payloads` | array | payload descriptors discovered on the document |
| `sidecars` | array | always `[]` today (contract reserved) |
| `diagnostics` | array | structured failure reporting |

**One optional key:**

| Key | Type | When |
|-----|------|------|
| `debug` | object | `mode: "debug"` only — seven evidence arrays |

`additionalProperties: false` at the root: unknown top-level keys are contract
violations, not extensions.

## Section Schemas

### `source` — `SourceInfo`

Required: `kind`, `name`, `size`. `kind` enum: `loose` | `pak` | `iostore` |
`memory`. **Only `loose` can be produced today**; the PAK/IoStore readers that
would produce the others do not exist. Verified example:

```json
{"kind": "loose", "name": "Lyra_PM_Concrete.uasset", "size": 1302}
```

### `package` — `PackageInfo`

Emitted keys: `name`, `layout`, `package_flags`, `engine_version`,
`compatible_engine_version`, `total_header_size`, `export_count`,
`import_count`, `name_count`.

- `layout` enum: `legacy` | `zen`. **Only `legacy` is produced today** — Zen
  package body decoding is outside the product target.
- `package_flags` is a bitfield integer; version strings look like
  `"5.0.0.18688576"`.
- `package.name` can legitimately be `""` on real fixtures; the shared
  CLI/Python/Agent test asserts presence of the key, not a non-empty value.

### `objects[]`

Required: `id`, `name`. Emitted: `id`, `table_index`, `name`, `class`, `roles`,
`status`, `properties`, plus `semantic` / `coverage` when a handler enriched the
object.

- `id` is `"export:<index>"`; imports appear as `dependencies[]` rows and as
  `"import:<index>"` relation targets.
- `roles` enum: `asset`, `generated_class`, `class_default_object`, `metadata`,
  `subobject`, `graph`, `payload_owner`. Roles are stacked labels, not a filter.
  The legacy reader assigns `asset` (from `bIsAsset`), `class_default_object`
  (name starts with `Default__`) and `generated_class` (name ends with `_C` and
  is not a CDO); the other literals are contract-reserved.
- `status.parse` enum: `complete` | `partial` | `opaque` | `failed`.
  `status.semantic` enum: `complete` | `partial` | `unavailable` |
  `not_requested` (objects with no matching handler report `not_requested`).
- `properties` is a **list** of property entries
  `{name, type, occurrence, array_index, value}` — the full ordered bag in both
  modes (no `properties_summary` in v4).
- A stalled collection (an array/map/set element parse that consumes no bytes)
  is preserved as an extra opaque sibling entry `<name>__skipped`
  (`type: "Opaque"`) whose `value` is `{"kind": "value", "type": "Opaque", "value": {"kind": "opaque", "type": <original type>, "size": n, "reason": "recovered_corruption"}}`,
  alongside the usual `occurrence`/`array_index`. `normal` carries the
  descriptor only; best-effort hex evidence appears in
  `debug.property_evidence`, capped at 256 bytes with `truncated`/`total_size` —
  larger tails are not recoverable from the document (see
  [[03-Core-Modules/Parsers|Parsers]]).
- `coverage[]` items: `feature`, `status`, optional `detail`; `status` enum:
  `present` | `partial` | `missing` | `unsupported`.
- `semantic` is handler-owned and varies per asset type; it must never contain
  evidence-only keys (`source_range`, `raw_region`, `value_range`, `raw_data`,
  …) — those live under `debug`.

Verified row at `depth="decode"` (truncated for length only):

```json
{
  "id": "export:1",
  "table_index": 1,
  "name": "FootstepDataTable",
  "class": "DataTable",
  "roles": ["asset"],
  "status": {"parse": "complete", "semantic": "complete"},
  "properties": [
    {"name": "RowStruct", "type": "ObjectProperty", "occurrence": 0, "array_index": 0,
     "value": {"kind": "value", "type": "ObjectProperty",
               "value": {"kind": "struct", "struct_type": "", "fields": {
                 "source": "import_map", "import_index": 9, "object_name": "ALSHitFX",
                 "class_name": "ScriptStruct", "outer_name": "None"}}}}
  ],
  "semantic": {"kind": "data_table", "table_type": "DataTable", "row_struct": "ALSHitFX", "row_count": 1},
  "coverage": [{"feature": "handler.DataTableHandler", "status": "present"}]
}
```

### `relations[]`

Required: `kind`, `from`, `to`. Optional `target_path` is a display convenience:
the peer object's name for an export, or `"<package>.<object>"` for an import.
`kind` enum: `outer_of`, `class_of`, `generated_class_of`, `default_object_of`,
`template_of`, `super_of`, `depends_on`, `preload_of`, `references`. Relations
always cover the full document (no page scoping in v4).

### `dependencies[]`

Required: `index`, `class`, `object_name`; `package_name` is also emitted. This
is the complete import table (one hop, no page scoping).

### `projections[]`

Embedded type-aware projection records (the same content the Python, CLI and
Agent entry points all emit). Each record carries `kind`,
`source_object_id`, `media_type`, `embedded`, `status`, `completeness`,
`dependencies`, `diagnostics`, `provenance` (`derived_from` + `generator`) and
`content`. Registered projectors (`projections/registry.py::default`):
MaterialInstance, DataTable, CurveTable, UserDefinedStruct, UserDefinedEnum,
PhysicalAsset, GraphAsset. Typed Blueprint C++ projection (`cpp_declaration` /
`cpp_migration`) was **retired** by the v4 amendment.

### `payloads[]` / `sidecars[]`

`PayloadDescriptor` items with `id`, `owner`, `kind`, `stored_size`, `status`
(enum `available` | `external` | `missing` | `unsupported`; region/kind fields
per contract). Verified on a loose editor sample: one descriptor per export
with `status: "available"`. Cooked sidecar bytes are extracted on demand via
`agent_tools.extract_payload` (export serial-slice discovery — no BulkData
header scan); Zen/`.ucas` regions
return `PAYLOAD_EXTRACTION_DEFERRED`.
`sidecars` is always `[]` in current output — the contract keeps
`SidecarRecord` for a future physical-file path that is not implemented.

### `diagnostics[]`

Required: `severity`, `code`, `message`, `stage`. The current serializer emits
`object_id`, `effect`, `count`, `offset`, `size` only when set, and
`recoverable` only when `false`. `severity` enum: `info` | `warning` | `error`
| `critical`; `effect` enum: `semantic_loss` | `data_loss` | `parse_failure`
| `recovery`.

```json
{
  "severity": "warning",
  "code": "EXPORT_TRAILING_BYTES_UNCONSUMED",
  "message": "Export 2 (PackageMetaData) leaves 53 undecoded bytes after the tagged properties (class MetaData)",
  "stage": "objects.export",
  "count": 1,
  "object_id": "export:2",
  "effect": "semantic_loss"
}
```

### `summary` — `Summary`

Required: `object_count`, `asset_object_ids`. Also emitted: `total_imports`,
`total_exports`. A non-empty `objects[]` with an empty `asset_object_ids` is
normal for packages of plain sub-objects.

## Debug Evidence (`mode: "debug"`)

The `debug` block contains exactly seven arrays (verified):

| Key | Content |
|-----|---------|
| `object_regions` | per-object byte regions with `source_slices`, status/reason |
| `property_evidence` | raw byte evidence per property value |
| `semantic_source_ranges` | JSON-pointer → source-range map for semantic fields |
| `payload_sources` | where each `payloads[]` descriptor was read from |
| `sidecar_sources` | sidecar provenance (empty today, like `sidecars[]`) |
| `diagnostic_details` | per-diagnostic `{index, size, reason, recoverable}` |
| `byte_accounting` | per-object `window` + `leaves` byte accounting (`decoded` / `opaque` + reason) |

The contract also permits nested `debug_evidence` inside `objects[].semantic`
in debug mode (and bans it from `normal`); current handlers emit their evidence
through the top-level `debug` arrays, so tracked samples show no nested key.

## Removed Output Paths

| Thing | Status |
|-------|--------|
| `view` / `depth` / `sections` / `offset` / `limit` / `max_bytes` on `project_document` | **retired** with the v2/v3 envelope (2026-09-28 v4 amendment); `project_document(document, *, mode=...)` is the only signature |
| Semantic JSON 1.x envelope (`format: "uasset_read.asset_semantic"`) | **deleted** with the v1 pipeline; `docs/formats/uasset/semantic-json.md` is marked historical |
| `MarkdownRenderer`, `renderers/`, `RENDERER_REGISTRY`, `--markdown` | **deleted**; see [[06-Output/Renderers|Renderers]] |
| `PackageIR`/`SemanticIR`/`ir_builder.py`, `build_semantic_ir` | **deleted**; zero matches in `src/` |
| `--legacy-json`, `--list-formats`, `--diff`, `--batch`, `--batch-format`, `--depth`, `--limit`, `--max-bytes` | **no longer accepted** (plain argparse error, exit 3); see [[06-Output/CLI|CLI]] |
| Typed C++ projection (`cpp_declaration` / `cpp_migration`) | **retired** by the v4 amendment |

Do not add a second competing output specification to this page. Domain semantic
blocks under `objects[].semantic` are handler-owned and vary per asset type;
their presence does not prove coverage — read `status`, `coverage` and
`diagnostics`.

## Related

- [[06-Output/CLI|CLI]] — how to produce this document from a shell
- [[06-Output/Projection|Projection]] — the projection layer that emits it
- [[03-Core-Modules/Parsers|Parsers]] — the tagged property stream that fills `properties[]`
- [[06-Output/Renderers|Renderers]] — **historical** record of the removed renderer system
- [[03-Core-Modules/Models|Models]] — the Python model classes behind these keys
