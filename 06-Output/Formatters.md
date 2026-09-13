# Formatters (Projection Layer)

> **Status: current — `v0.6.0-dev`.** There is **no `formatters/` package and no
> `renderers/` package** in `src/`; both were removed with the v1 pipeline.
> Everything that shapes output today lives in one module,
> `src/uasset_read/projection.py`, plus the `json.dumps` call in
> `src/uasset_read/cli.py`. This page documents that layer.

## The Real Output Stack

```text
parse_package_document()            src/uasset_read/package.py
        -> PackageDocument          src/uasset_read/models/document.py (+ object_model, diagnostics)
            -> project_document()   src/uasset_read/projection.py      -> plain dict
                -> json.dumps()     src/uasset_read/cli.py             -> CLI text
                -> return as-is     src/uasset_read/agent_tools.py     -> tool JSON
```

There is no registry, no plugin interface, no `IRenderer`, no `RenderOptions`,
no `RENDERER_REGISTRY`, and no second format. One projection produces one
document; see [[06-Output/Output-Format|Output-Format]] for its shape and [[06-Output/Renderers|Renderers]] for the
historical record of what was deleted.

## `project_document()` — Full Signature

```python
project_document(
    doc, *,
    view="semantic",        # "semantic" | "raw" | "debug"
    depth="asset",          # "package" | "object" | "asset" | "decode"
    object_ids=None, roles=None, classes=None,
    fields=None,
    sections=None,
    offset=0, limit=None,
    max_bytes=None,
    response_extras=None,
) -> dict
```

All parameters after `doc` are keyword-only. **`view` and `sections` exist only
here** — the CLI has no `--view` and no `--sections` flag, and CLI output is
always `view: "semantic"` (see [[06-Output/CLI|CLI]]).

## Views

| `view` | Object keys | Package keys | Extra envelope keys |
|--------|-------------|--------------|---------------------|
| `semantic` (default) | `id`, `table_index`, `name`, `class`, `roles`, `status`, `properties_summary` when properties exist, plus `semantic` and `coverage` when set | `name`, `layout`, `engine_version`, `compatible_engine_version`, `package_flags`, `export_count`, `import_count`, `name_count` | — |
| `raw` | identity set + `flags`, `serial_region`, full `properties` (instead of `properties_summary`), plus `semantic` and `coverage` when set | semantic set + `total_header_size` | — |
| `debug` | same as `raw` | same as `raw` | `debug`: `total_objects`, `total_relations`, `total_diagnostics` |

`properties_summary` is a **bounded** view of the property bag: names and
scalars pass, containers keep kind and length only, at most 100 names
(`_SUMMARY_MAX_NAMES`), with `property_count` reporting the true total. The full
bag is only in `raw`/`debug`.

## Depth Is a Parse Fact, Not a Display Filter

`project_document` refuses to project deeper than the document was parsed:

```python
shallow = parse_package_document(path, depth="package")
project_document(shallow, depth="decode")
# ValueError: cannot project at depth 'decode': document was parsed at depth 'package'
```

Below `asset` the projection drops `semantic` and `coverage` from every object;
below `object` it also drops `properties` and `properties_summary`. Verified:
at `--depth package` the object row is exactly
`{id, table_index, name, class, roles, status}`.

## Selection, Fields, Sections

- `object_ids` / `roles` / `classes` filter `doc.objects`; all supplied filters
  are **AND-combined** (`select_objects`).
- `fields` trims each object row to the named keys, but `id` and `name` are
  always retained.
- `sections` is an allowlist of the scoped envelope sections to keep. Valid
  values are **only** `"relations"` and `"dependencies"`; anything else raises.
  Dropped sections are removed **before** `max_bytes` accounting, so their bytes
  become object-page room.

```python
project_document(doc, sections=["relations"], view="debug")
# -> "dependencies" absent, "debug" block present
```

## Pagination and Byte Budget

- `offset` / `limit` produce `next_offset` plus
  `truncation = {total, offset, returned, truncated}` (`truncated` is `1`/`0`).
- `max_bytes` drops trailing objects until the compact encoding fits, adding a
  `TRUNCATED` diagnostic and rewriting `truncation` to
  `{reason: "max_bytes", budget, actual, objects_dropped}`.
- If zero objects fit but the page was non-empty, the response keeps the full
  retry contract and appends a `BUDGET_EXHAUSTED` diagnostic
  (`"Budget N fits 0 of M page objects; retry offset O with a larger max_bytes"`),
  with `actual` stabilised so the byte count includes its own digits.
- If even the minimal envelope does not fit, the projection **raises** rather
  than emitting an over-budget document.
- `response_extras` is merged with `dict.update()` before measuring, so extra
  keys (the agent tools use it for `total` / `offset`) count against the budget
  like any envelope key. Same-named projection keys are overwritten by the
  extras.

Verified with the CLI on the same projection code:

```text
$ python -m uasset_read --max-bytes 1200 tests/samples/ALS_FootstepDataTable.uasset
  "truncation": {"reason": "max_bytes", "budget": 1200, "actual": 952, "objects_dropped": 3},
  "diagnostics": [..., {"code": "TRUNCATED", ...}, {"code": "BUDGET_EXHAUSTED", ...}]
```

Relations, page diagnostics and one-hop imports are re-scoped to whatever object
page survives trimming, so the envelope never references a dropped object.

## Validation Errors

Every one of these was reproduced against `v0.6.0-dev`:

| Call | `ValueError` message |
|------|----------------------|
| `view="bogus"` | `Invalid view: 'bogus'. Expected one of {'semantic', 'raw', 'debug'}` |
| deeper than parsed `depth` | `cannot project at depth 'decode': document was parsed at depth 'package'` |
| `sections=["objects"]` | `Invalid sections: ['objects']. Expected from {'relations', 'dependencies'}` |
| `offset=-1` | `offset must be non-negative` |
| `limit=-1` | `limit must be non-negative` |
| `max_bytes=-1` | `max_bytes must be non-negative` |

An unknown `depth` string is rejected against the same four-value set.

## Helper Functions (Same Module)

| Function | Contract |
|----------|----------|
| `select_objects(doc, *, object_ids, roles, classes)` | AND-combined filter → `list[ObjectRecord]` |
| `paginate(items, *, offset=0, limit=None)` | `(page, next_offset_or_None, {total, offset, returned, truncated})` |
| `fit_list_response(response, max_bytes, *, list_key, total_key="total")` | drops trailing items **in place** until the compact encoding fits; keeps `returned`/`next_offset` honest; raises when the empty envelope still does not fit |
| `obj_to_dict(obj, *, view="semantic")` | one `ObjectRecord` → wire dict for the given view |
| `dependency_to_dict(dep)` | one import → `{index, class, object_name, package_name}` |

## Serialization Step

`project_document` returns a `dict`; it does not produce text. The CLI then:

- `indent=2`, `ensure_ascii=False` when `--max-bytes` is absent;
- `separators=(",", ":")`, `ensure_ascii=False` when `--max-bytes` is set —
  deliberately identical to the projection's own byte measure, because indent
  inflation would otherwise break the cap.

Agent tools return the projection dict directly; the transport is expected to
encode it. There is no Markdown encoder and no HTML encoder anywhere in `src/`:
`mermaid` and `html` return zero matches, and the only remaining mention of
`markdown` is inside the retired-flag rejection set in
`src/uasset_read/cli.py`.

## Agent Tools: The Second Consumer

`src/uasset_read/agent_tools.py` exposes six transport-agnostic functions that
call the same API and projection — `inspect_package`, `list_objects`,
`get_object`, `list_dependencies`, `get_diagnostics`, `extract_payload`. Their
per-tool `max_bytes` defaults are 4096 / 16384 / 32768 / 8192 / 8192 / 65536.
`get_object` returns a single object dict (`view="raw"`) or the structured
`code="OBJECT_NOT_FOUND"` / `stage="agent.get_object"` shape with
`available_ids` from the document. `extract_payload` opens the package bundle,
discovers `.uexp`/`.ubulk` sidecars, and returns base64 bytes when an export
index resolves; otherwise it answers `code="PAYLOAD_EXTRACTION_DEFERRED"`,
`available_ids=[]`. Zen/`.ucas` remains deferred.

## Working Examples

All of the following were run against
`tests/samples/ALS_FootstepDataTable.uasset` in the main repository.

```python
from uasset_read import parse_package_document
from uasset_read.projection import project_document, select_objects

path = "tests/samples/ALS_FootstepDataTable.uasset"
doc = parse_package_document(path, depth="decode")

# Compact semantic page (what the CLI emits, minus its own limit/byte flags)
semantic = project_document(doc, depth="decode")
semantic["view"]            # 'semantic'
semantic["summary"]         # {'object_count': 3, 'asset_object_ids': ['export:1'],
                            #  'total_imports': 11, 'total_exports': 3}

# Raw view for one object, full property bag + flags + serial region
raw = project_document(doc, view="raw", depth="asset", object_ids=["export:1"])
sorted(raw["objects"][0].keys())
# ['class', 'coverage', 'flags', 'id', 'name', 'properties', 'roles',
#  'semantic', 'serial_region', 'status', 'table_index']

# Debug view that keeps only the relations section
dbg = project_document(doc, view="debug", depth="decode", sections=["relations"])
dbg["debug"]                # {'total_objects': 3, 'total_relations': 7,
                            #  'total_diagnostics': 1}
"dependencies" in dbg       # False

# Field trim: id and name always survive
project_document(doc, depth="asset", fields=["id", "name", "roles"])["objects"][0]
# {'id': 'export:0', 'name': 'AssetImportData', 'roles': []}

# Selection helper returns model records, not dicts
[o.id for o in select_objects(doc, roles=["asset"])]   # ['export:1']
```

## What Is Not a Formatter

- `src/uasset_read/serializers/` is documented in its own `__init__.py` as
  **"binary readers"**. It decodes header/graph structures; it does not render
  output. See [[03-Core-Modules/Serializers|Serializers]].
- `src/uasset_read/parsers/asset_types/handlers_impl.py` produces the
  `objects[].semantic` block and
  the `coverage` entries that accompany it; it does not serialise, paginate, or
  render anything.
- `src/uasset_read/models/diagnostics.py` gives `Diagnostic.to_dict()`, used by the
  projection.

## Superseded / Historical

| Name | Status |
|------|--------|
| `formatters/` package | **historical** — earlier revisions of this page recorded it as already emptied in v0.5.x; the directory does not exist in `src/` today |
| `renderers/`, `IRenderer`, `RenderOptions`, `MarkdownRenderer`, `RENDERER_REGISTRY`, `build_package_ir` | **deleted** with the v1 pipeline (zero matches in `src/`); see [[06-Output/Renderers|Renderers]] |
| `semantic/` package, `build_semantic_ir`, `render_semantic_json`, `SemanticIR`, `PackageIR`, `ir_builder.py` | **deleted**; Semantic JSON 1.x is historical output |
| `parse_single(path, format=...)` and every other `format=` call shape | **historical**; the current entry point is `parse_package_document(file_path, *, depth=...)` |
| Animation IR under `models/ir_anim.py` | **removed** — AnimBlueprint state machines are extracted inline by `handlers_impl.BlueprintFamilyHandler` |

## Related

- [[06-Output/Output-Format|Output-Format]] — the document these projections emit
- [[06-Output/CLI|CLI]] — the one consumer that exposes `depth`/`limit`/`max_bytes`
- [[06-Output/Renderers|Renderers]] — **historical** record of the removed renderer system
- [[07-Dev-Guide/Public-API|Public-API]] — public Python surface
