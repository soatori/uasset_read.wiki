# Renderer System (Historical)

> **Status: historical / superseded — this system no longer exists in the code.**
> Nothing on this page is runnable against `v0.6.0-dev`, and nothing here is
> usage guidance. The renderer layer was deleted together with the v1 pipeline.
>
> Verified absence in `src/`: `src/uasset_read/renderers/` is not a directory,
> and the names `RENDERER_REGISTRY`, `IRenderer`, `RenderOptions`,
> `MarkdownRenderer`, `JSONRenderer`, `register_renderer`, `get_renderer`,
> `list_formats` and `build_package_ir` return **zero matches**.
>
> For what output actually is now, read [[06-Output/Output-Format|Output-Format]] and [[06-Output/Formatters|Formatters]];
> for how to invoke it, read [[06-Output/CLI|CLI]].

## Removal Record

The deletion is executed fact, not a target:

- `docs/designs/2026-08-31-v1-retirement-plan.md` in the main repository carries a
  dated execution record: the frozen retirement contract was executed in
  **Phase 6 (issue #621)**, and `semantic/`, `renderers/`, `pipeline/`,
  `ir_builder.py`, `core/`, `link/` disappeared from `src/`. That document marks
  its own "two pipelines coexist" sections as historical snapshots.
- **Markdown rendering was closed as `wontfix`** (§5 decision record, dated
  2026-09-05, of the same document). All three old output capabilities were
  closed that way: Semantic 1.x JSON (`semantic/`, `--legacy-json`) because the
  v2 `uasset_read.package` schema fully replaces it; Markdown rendering
  (`renderers/markdown_renderer.py`, `--markdown`) because it belonged to the
  deprecated legacy output format; the format registry
  (`core.list_formats`, `--list-formats`) because one format leaves nothing to
  list. The only v2 output is `PackageDocument` JSON.
- `--markdown`, `--legacy-json`, `--list-formats` and `--diff` are
  **retired flags** that now abort with
  `... was removed together with the v1 pipeline ...`. See [[06-Output/CLI|CLI]].
- `--diff` is handled differently from the three rows above: this **flag** is
  retired and errors out, while §5 records the underlying diff *workflow
  capability* as deferred pending a separate product decision. (`--batch` was
  likewise retired with v1 but has since come back as a live v2 batch mode; the
  old v1 batch report format is still gone.)
- `docs/designs/README.md` in the main repository records the remaining
  **Gate C doc-sync** item precisely because wiki pages presented this deleted
  layer as current. This page's historical framing is that correction; do not
  re-add usage instructions to it.

## What The Layer Was (v0.5.x and earlier)

Historical description, reproduced from earlier revisions of this page which
documented the then-current v0.5.5 output path. Every symbol named in this
section is **deleted**; none can be imported today.

Renderers were a plugin layer that consumed `PackageIR` (the v1 intermediate
representation) rather than `ParseResult`, so parsing and output were decoupled:

```text
ParseResult
    ├── build_package_ir() → PackageIR → MarkdownRenderer → Markdown String
    └── build_semantic_ir() → SemanticIR → render_semantic_json() → JSON String
```

Documented shapes, as they were:

| Element | Historical role |
|---------|----------------|
| `IRenderer` (ABC) | `render(ir, options) -> str` plus a `format_name` property |
| `RenderOptions` (dataclass) | `verbose`, `indent`, `include_schema`, `output_level` (`"standard"` / `"debug"`), `hex_view` |
| `MarkdownRenderer` | the only registered renderer, format name `markdown`, in `renderers/markdown_renderer.py`; Markdown + Mermaid |
| `RENDERER_REGISTRY` | format-name → renderer-class mapping, listed through `core.list_formats` / `--list-formats` (both gone) |
| `formatters/` | the previous revision of this page recorded it as already emptied in v0.5.x, with its functionality moved into `renderers/`; no such directory exists in `src/` |
| JSON path | **not** a renderer — produced by the `semantic/` pipeline via `render_semantic_json()` (also deleted) |

There is deliberately **no runnable example in this section.** The old examples
on this page fail at import time; each of these was re-checked against
`v0.6.0-dev`:

| Historical call | Result today |
|-----------------|--------------|
| `import uasset_read.renderers` / `.formatters` / `.semantic` / `.core` / `.pipeline` / `.ir_builder` | `ModuleNotFoundError` |
| `from uasset_read import parse_single` | `ImportError` (not in `__all__`, not defined) |
| `parse_single("MyBlueprint.uasset", format="markdown")` | unreachable — `parse_single` does not exist |

## Then → Now

| Deleted (historical) | Nearest current mechanism |
|----------------------|---------------------------|
| Format registry + `get_renderer("markdown")` | none — there is exactly one output format, no registry and no pluggable interface |
| `MarkdownRenderer` → Markdown + Mermaid | nothing; Markdown output is `wontfix` and does not exist |
| `render_semantic_json()` / Semantic JSON 1.x (`format: "uasset_read.asset_semantic"`) | `project_document()` + `json.dumps()` → `uasset_read.package` `format_version "2.0"` |
| `PackageIR`, `SemanticIR`, `build_package_ir()`, `build_semantic_ir()`, `ir_builder.py` | `PackageDocument` of `ObjectRecord`s (`models/document.py`, `models/object_model.py`) |
| `RenderOptions.output_level` `"standard"` / `"debug"` | the projection `view` axis `semantic` / `raw` / `debug` (different mechanism, similar intent) |
| `RenderOptions.hex_view` | none — the library-level hex-view recording in `archive.py` (`enable_hex_view()` / `get_hex_view_entries()`) was also fully deleted in the 2026-09 cleanup |
| `RenderOptions.include_schema` | no counterpart; property descriptions live in `objects[].properties` / `properties_summary` |
| `parse_single(path, format=...)` | `parse_package_document(file_path, *, tolerant, mappings_path, game, depth, object_ids)` |
| `--markdown`, `--list-formats` | retired flags that error out |

`src/uasset_read/models/ir_anim.py` is **current** and defines animation IR
(`AnimBlueprintIR`, `AnimSequenceIR`, `AnimMontageIR`, `AnimNotifyIR`,
`BakedStateMachineIR`, `BakedStateIR`, `BakedTransitionIR`,
`BakedExitTransitionIR`) used by the `parsers/asset_types/anim_*.py` modules.
That is an internal parse model for the v2 handlers, **not** the deleted
graph/`PackageIR` presentation layer — "IR is gone" is not a correct claim, and
neither is "the renderer system is gone but IR renders it".

## Why It Was Removed

The renderer layer existed to serve a v1 model that selected one primary export
and rendered it into a chosen text format. The retirement decision (§5 of
`docs/designs/2026-08-31-v1-retirement-plan.md` in the main repository) records
the reason in its own words: those output formats are deprecated as a whole, the
v2 `uasset_read.package` schema replaces them completely, and with exactly one
format left a registry has nothing to list. The package-first model keeps every
export in `objects[]`, lets `bIsAsset` add a role instead of choosing a winner,
and reduces "presentation" to a projection over one model — see [[06-Output/Formatters|Formatters]].

The removal was executed as one atomic change with no half-deleted state left
behind (§3 Gate B item 3 of the same document), and `--legacy-json` exits with an
explicit unsupported error rather than silently falling back (Gate B item 2).
Gate C additionally requires that README and wiki downgrade every Semantic 1.x
output description to historical — the rule this page exists to satisfy.

## Related

- [[06-Output/Output-Format|Output-Format]] — **current**: the `uasset_read.package` 2.0 envelope
- [[06-Output/Formatters|Formatters]] — **current**: the projection layer that replaced rendering
- [[06-Output/CLI|CLI]] — **current**: flag surface, including the retired v1 flags
- [[02-Architecture/IR|IR]] — architecture page for the intermediate representations
