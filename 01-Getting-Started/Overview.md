# Project Overview

> **Status: current (`0.6.4`).** The package-first architecture is the
> implementation, not a proposal: it is the only parse path in the CLI, the
> Python API and the agent tools, and the public output contract is the v4
> package document (`format_version: "4.0"`, modes `normal`/`debug`). The v1
> pipeline and Semantic JSON 1.x have been deleted. The design that defined the
> move remains in
> `docs/designs/2026-08-26-package-first-uasset-parser-refactor.md` in the
> independent docs checkout.

> **uasset_read** is a pure-Python parser for Unreal Engine `.uasset` files that
> lets AI agents and developers read blueprints, asset data and graph structure
> without launching the UE editor. It focuses on **uncooked / editor-saved**
> assets.

## Basic Information

| Item | Details |
|------|---------|
| Version | `0.6.4` · Python 3.10+ · zero runtime dependencies |
| Optional extra | `[compression]` → `brotli`, `zstandard` (compressed `.usmap` only) |
| Build system | src layout; entry point `python -m uasset_read` (there is no `run.py`) |
| Source size | 70 Python files plus `py.typed`; source and wheel size gates are in `tests/size-baseline.json`; 5 top-level subpackages: `kismet`, `models`, `parsers`, `projections`, `serializers` |
| Output contract | `format: "uasset_read.package"`, `format_version: "4.0"`, exactly `normal`/`debug` modes (frozen: `tests/package_document_v4.schema.json` in the main repository) |
| Asset handlers | 21 registered handler instances in `parsers/asset_types/handlers_impl.py` |
| Containers | **loose files on the filesystem only** (`.pak` package path / Zen bodies target; `.utoc` TOC parse available via `iostore.read_toc`) |
| Package layouts | `legacy` only; `zen` is target (no `FZenPackageSummary` support in `src/`) |

## Core Capabilities (current)

- **Package-first document** — one `PackageDocument` per package; every export
  stays addressable in `objects[]`. `bIsAsset` adds an `asset` **role**; it never
  filters other objects out.
- **Binary parsing** — `FArchive` serialisation pipeline, byte-order handling,
  bounded reads and validated counts at binary trust boundaries.
- **Tagged properties** — parsed at `depth="object"` with bounded slices.
- **Semantic handlers** — per-domain decoding for DataTable, StringTable,
  Texture, Sound, Skeleton, Mesh, Material family, Niagara, physics, animation
  and the Blueprint family; each reports explicit coverage.
- **Blueprint deep decode** at `depth="decode"` — graphs, nodes and pins
  (carrying container / object-class / reference type facts); function
  declarations with decoded `UFunction::FunctionFlags`; SCS components with
  their attach tree; variables with decoded Pin type facts and
  derived `cpp_type` under `semantic.variable_definitions[]`; dispatcher resolution from delegate bindings; plus
  **Kismet bytecode decompilation** (`semantic.functions[]` with
  `function_name`, `instructions`, `cfg`, `bytecode_status`).
- **Kismet subsystem** — `src/uasset_read/kismet/`: UFunction script reading,
  bytecode extraction into expression trees, structured per-function results,
  and a decompile bridge into the package parse path. C++ pseudocode generation
  was retired 2026-09-10 (Gate K).
- **Structured diagnostics** — every parse returns diagnostics with `severity`,
  `code`, `message`, `stage` and `effect`; the library does not crash on
  recoverable problems and does not configure process-global logging.
- **Projection** — `project_document(document, *, mode=...)` produces the sole
  envelope: `normal` (default, decoded values + static semantics) or `debug`
  (plus the seven-array evidence block). One full document per package; no
  views, pagination or byte budgets.
- **Agent tools** — `inspect_package`, `extract_payload` (cooked sidecars; see
  below).
- **AnimBlueprint coverage** — `BlueprintFamilyHandler` extracts `state_machines`
  for the `anim_blueprint` kind; summary handlers cover BlendSpace / AnimComposite /
  AnimLayerInterface. There is no `models/ir_anim.py`.

## Removed (superseded — do not expect these)

The v1 pipeline was deleted, and with it: `core/`, `semantic/`, `renderers/`,
`pipeline/`, `link/`, `graph/`, `blueprint/`, `ir_builder.py`, `cpp_gen/` and
`run.py`; the Semantic 1.x JSON format; the renderer registry
(`RENDERER_REGISTRY`); graph IR (`PackageIR`, `ExportIR`, `GraphIR`, `NodeIR`,
`PinIR` — `models/ir.py` no longer exists); and the old entry points
`parse_single`, `parse_batch`, `diff_single`, `list_formats`,
`build_semantic_ir`. The two-phase object linker is gone as a separate layer;
relations are now part of the package document.

See [[07-Dev-Guide/Public-API|Public API]] for the package parser, projection and the other public exports.

## Deferred, not implemented (target)

| Capability | State |
|---|---|
| Zen package reader | target — no Zen samples in `tests/samples/` (fixture gap `zen_package`) |
| `.pak` container reading | **partial** — index + plain-entry reader (`parsers/pak_reader.py`, #651); document ingestion stays loose-files-only |
| IoStore | partial — `iostore.read_toc` parses `.utoc`; `.ucas` chunk extract and Zen package bodies are target |
| Payload extraction | partial — cooked sidecars extract real bytes; Zen/`.ucas` and missing export index return `PAYLOAD_EXTRACTION_DEFERRED` |
| Unversioned properties | partial — mapping-driven `.usmap` path in `parsers/property_parser.py` only; there is **no `SchemaProvider`** in `src/` at all, not even an interface |
| C++ skeleton generation | retired — `cpp_gen/` does not exist, and typed C++ projection was retired by the 2026-09-28 v4 amendment |
| Parent-asset resolution | retired (Gate G product decision, 2026-09-10) |

## Uses

- Inspect Blueprint graphs, variables, components and dependencies without opening the editor.
- Use decoded declarations, defaults and Kismet control flow as evidence for manual or Agent-assisted C++ translation. External implementations and unresolved targets may require more evidence.
- Read import/export relationships and soft object paths for dependency auditing. Consumers can loop over loose packages for automation.

The v0.6.1 UE source audit corrected 35 binary-format mismatches, including FString, FColor, FRotator, FName, unversioned property fragments, replication conditions and animation layout. See the [release notes](https://github.com/soatori/uasset_read/releases) for version-specific changes.

## Architecture Evolution

| Version | Architecture | Status |
|---------|-------------|--------|
| ≤ 0.3.8 | ParseResult → Exporter → Output | historical |
| 0.4.1 | ParseResult → IR Builder → PackageIR → Renderers → Output | historical |
| 0.5.0 | Core/Extras layered architecture | historical |
| 0.5.5 | Pipeline consolidation + UFunction reader | historical (pipeline itself since deleted) |
| **0.6.1 – 0.6.4** | **Package-first `PackageDocument` → projection → JSON** | **current** (v2/v3 envelopes superseded by the 2026-09-28 v4 contract) |

## Key Constraints

- **Blueprint graphs are strongest on editor-saved assets.** Cooked packages can omit editor graphs, even when other package data remains readable.
- **Read-only** — there is no `.uasset` writer; writer support needs a separate
  approved design.
- **Zero runtime dependencies** — standard library first; optional capabilities
  fail explicitly.
- **Format facts trace to UE source** — see [[07-Dev-Guide/UE-Reference|UE-Reference]].

Full list, including what is target rather than current: [[01-Getting-Started/Constraints|Constraints]].

## Related

[[01-Getting-Started/Quick-Start|Quick-Start]] · [[01-Getting-Started/Constraints|Constraints]] · [[02-Architecture/Pipeline|Pipeline]] · [[06-Output/CLI|CLI]] · [[06-Output/Output-Format|Output-Format]]
