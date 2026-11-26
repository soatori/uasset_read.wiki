# Projection Layer

> **Status: current — `v0.6.4`.** There is **no `formatters/` package and
> no `renderers/` package** in `src/`; both were removed with the v1 pipeline
> (this page was named *Formatters* until the 2026-09-28 v4 wiki restructure).
> Everything that shapes output today lives in one module,
> `src/uasset_read/projection.py`, plus the writer in
> `src/uasset_read/projections/bundle.py`. This page documents that layer.

## The Real Output Stack

```text
parse_package_document()             src/uasset_read/package.py
        -> PackageDocument           src/uasset_read/models/document.py (+ object_model, diagnostics)
            -> project_document()    src/uasset_read/projection.py      -> plain dict (mode normal|debug)
                -> json.dumps()      src/uasset_read/cli.py             -> CLI stdout text
                -> write_projected_document()  src/uasset_read/projections/bundle.py -> file
                -> return as-is      src/uasset_read/agent_tools.py     -> tool JSON
```

There is no registry of output formats, no plugin interface, no `IRenderer`, no
`RenderOptions`, no `RENDERER_REGISTRY`, and no second format. One projection
produces one document; see [[06-Output/Output-Format|Output-Format]] for its
shape and [[06-Output/Renderers|Renderers]] for the historical record of what
was deleted.

## `project_document()` — Full Signature

```python
project_document(
    document: PackageDocument,
    *,
    mode: Literal["normal", "debug"] = "normal",
) -> dict
```

Keyword-only after `document`. This is the **sole** envelope producer: the CLI,
the Python API and the Agent tools all call it. There are no `view`, `depth`,
`object_ids`, `fields`, `sections`, `offset`, `limit` or `max_bytes` parameters
— those were v2/v3 surfaces retired by the 2026-09-28 v4 amendment.

### Preconditions and validation

| Call | Result |
|------|--------|
| `mode="bogus"` | `ValueError: Invalid mode: 'bogus'. Expected one of ('normal', 'debug')` |
| document parsed below `decode` | `ValueError: v4 output requires a full depth='decode' document; got depth='package'` |

Parse depth is an input of `parse_package_document(file_path, ..., depth=...)`,
never an output knob: projection either refuses (non-decode document) or emits
the full document.

## Modes

- `normal` — decoded values and static semantics only. No offsets, physical
  ranges, raw bytes, parse traces or byte accounting anywhere in the document.
- `debug` — `normal` plus the top-level `debug` block (seven evidence arrays:
  `object_regions`, `property_evidence`, `semantic_source_ranges`,
  `payload_sources`, `sidecar_sources`, `diagnostic_details`,
  `byte_accounting`). Nested `debug_evidence` inside `objects[].semantic` is
  contract-permitted in this mode; current handlers emit evidence through the
  top-level arrays.

**Parity (frozen):** strip `debug`, drop nested `debug_evidence`, normalize
`mode` to `normal` → the result must equal the `normal` document byte-for-byte.
The test suite asserts this on tracked samples.

## Helper Functions

| Function | Contract |
|----------|----------|
| `build_projection_records(document, *, registry=None)` | embedded type-aware projection records; the only producer of `projections[]` |
| `obj_to_dict(obj, evidence_out=None)` | one `ObjectRecord` → wire dict |
| `dependency_to_dict(dep)` | one import → `{index, class, object_name, package_name}` |

Validation/truth helpers (`_require_full_decode`, `_payload_descriptors`,
`_byte_accounting`, `_object_regions`, `_property_evidence`, …) are private.

## Serialization Step

`project_document` returns a `dict`; it does not produce text. Consumers:

- **CLI stdout** — `json.dumps(..., ensure_ascii=False, indent=2)`.
- **CLI `--output` / `write_projected_document()`** — compact canonical
  encoding: `ensure_ascii=False, separators=(",", ":"), sort_keys=True`.
  The file bytes equal the API dict; only the encoding differs.
- **Agent tools** — return the projection dict directly; the transport encodes
  it.

There is no Markdown encoder and no HTML encoder anywhere in `src/`: `mermaid`
and `html` return zero matches, and the only remaining mention of `markdown`
outside docs is inside argparse's unknown-flag error.

## Agent Tools: The Second Consumer

`src/uasset_read/agent_tools.py` exposes two public functions over the same
parse + projection path:

| Tool | Signature | Notes |
|------|-----------|-------|
| `inspect_package` | `inspect_package(file_path, *, mode="normal") -> dict` | parses at `decode`, returns exactly `project_document(document, mode=mode)` |
| `extract_payload` | `extract_payload(file_path, payload_id, *, max_bytes=65536, export_index=None) -> dict` | binary side-operation: opens the bundle, discovers `.uexp`/`.ubulk` sidecars and the export's physical serial slice (export serial-slice discovery — no BulkData header scan), returns base64 `data` or a structured error (`PAYLOAD_EXTRACTION_DEFERRED` when unresolvable) |

`inspect_package` accepts no mappings path. An unversioned package whose
schema is not embedded keeps `PROPERTY_VALUE_READ_FAILED` diagnostics and
`status.parse = "partial"` exports through this entry point — all 5 exports of
`tests/samples/BP_UnversionedTest.uasset`. For such inputs switch to the
mapped entry points in [[07-Dev-Guide/Public-API|Public-API]] ("Loading
`.usmap` mappings"): `project_document(parse_package_document(asset,
mappings_path=usmap))` or the CLI `--mappings` flag. With
`tests/samples/UnversionedTest.usmap` the same package drops to 3 failures and
`export:0`/`export:1` report `status.parse = "complete"`.

Transport helpers `json_byte_size` / `fit_list_response` (used to keep
`extract_payload` error responses inside their byte budget) live in the same
module.

The former `list_objects` / `get_object` / `list_dependencies` /
`get_diagnostics` tools **do not exist** in the v4 tree — the package document
itself carries every object, dependency and diagnostic.

## Working Example

All of the following were run against
`tests/samples/ALS_FootstepDataTable.uasset` in the main repository.

```python
from uasset_read import parse_package_document
from uasset_read.projection import project_document

path = "tests/samples/ALS_FootstepDataTable.uasset"
doc = parse_package_document(path)             # default depth="decode"

normal = project_document(doc)                 # mode="normal"
normal["format_version"]                       # '4.0'
normal["mode"]                                 # 'normal'
normal["summary"]                              # {'object_count': 3, 'asset_object_ids': ['export:1'],
                                               #  'total_imports': 11, 'total_exports': 3}

dbg = project_document(doc, mode="debug")
list(dbg["debug"])
# ['object_regions', 'property_evidence', 'semantic_source_ranges',
#  'payload_sources', 'sidecar_sources', 'diagnostic_details', 'byte_accounting']

project_document(doc, mode="bogus")
# ValueError: Invalid mode: 'bogus'. Expected one of ('normal', 'debug')

shallow = parse_package_document(path, depth="package")
project_document(shallow)
# ValueError: v4 output requires a full depth='decode' document; got depth='package'
```

## What Is Not a Projection

- `src/uasset_read/serializers/` is documented in its own `__init__.py` as
  **"binary readers"**. It decodes header/graph structures; it does not render
  output. See [[03-Core-Modules/Serializers|Serializers]].
- `src/uasset_read/parsers/asset_types/handlers_impl.py` produces the
  `objects[].semantic` block and the `coverage` entries that accompany it; it
  does not serialise or emit the envelope.
- `src/uasset_read/models/diagnostics.py` gives `Diagnostic.to_dict()`, used by
  the projection's `diagnostics[]`.

## Superseded / Historical

| Name | Status |
|------|--------|
| `view` (`semantic`/`raw`/`debug`), `depth`/`object_ids`/`fields`/`sections`/`offset`/`limit`/`max_bytes` parameters, `select_objects`, `paginate` | **retired** with the v2/v3 envelope (2026-09-28 v4 amendment); zero matches in `src/` |
| `formatters/` package | **historical** — never present in the v4 tree |
| `renderers/`, `IRenderer`, `RenderOptions`, `MarkdownRenderer`, `RENDERER_REGISTRY`, `build_package_ir` | **deleted** with the v1 pipeline (zero matches in `src/`); see [[06-Output/Renderers|Renderers]] |
| `semantic/` package, `build_semantic_ir`, `render_semantic_json`, `SemanticIR`, `PackageIR`, `ir_builder.py` | **deleted**; Semantic JSON 1.x is historical output |
| `parse_single(path, format=...)` and every other `format=` call shape | **historical**; the current entry point is `parse_package_document(file_path, ...)` |
| Animation IR under `models/ir_anim.py` | **removed** — AnimBlueprint state machines are extracted inline by `handlers_impl.BlueprintFamilyHandler` |

## Related

- [[06-Output/Output-Format|Output-Format]] — the document these projections emit
- [[06-Output/CLI|CLI]] — the shell consumer (`--debug` selects the mode)
- [[06-Output/Renderers|Renderers]] — **historical** record of the removed renderer system
- [[07-Dev-Guide/Public-API|Public-API]] — public Python surface
