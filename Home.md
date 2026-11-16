# uasset_read Wiki

> Pure-Python parser for Unreal Engine `.uasset` / `.umap` packages — **v0.6.2**.

> **Status: this Wiki describes the current v4 output contract on the
> package-first architecture.** The package-first refactor is *implemented*,
> not a proposal: one `PackageDocument` per package, **every export stays
> addressable** in `objects[]`, and there is a single output contract —
> `format: "uasset_read.package"`, `format_version: "4.0"`, exactly two modes
> (`normal` default, `debug` = evidence only), one full document per input
> package (2026-09-28 v4 amendment; frozen contract
> `tests/package_document_v4.schema.json` in the main repository). The v1 pipeline,
> the renderer system, Semantic JSON 1.x and the typed C++ projection are
> **deleted**/**retired**. The design that defined the architecture is
> `docs/designs/2026-08-26-package-first-uasset-parser-refactor.md` in the main
> repository — it is authoritative for *target* shape only, never proof that
> something is implemented.

Every page in this Wiki labels its claims as **current**, **target**,
**historical** or **superseded**. Where a page and `src/` disagree, `src/` and
`tests/` win.

## Quick facts

| Item | Details |
|---|---|
| Version | `0.6.2` · Python 3.10+ · zero runtime dependencies |
| Optional extra | `[compression]` → `brotli`, `zstandard` (compressed `.usmap` only) |
| CLI entry point | `python -m uasset_read` — **there is no `run.py`** |
| Library entry point | `parse_package_document()` → `PackageDocument` |
| Public surface | Current exports are defined by `src/uasset_read/__init__.py::__all__`; see [[07-Dev-Guide/Public-API|Public API]] |
| Output | one JSON envelope: `format: "uasset_read.package"`, `format_version: "4.0"`, modes `normal`/`debug` |
| Package layouts | `legacy` only (`zen` is outside the product target) |
| Sources | 71 source files (70 `.py`) / 27,644 lines under `src/uasset_read/`; top-level subpackages `kismet`, `models`, `parsers`, `projections`, `serializers` |
| Tests | `python -m pytest -q` over `tests/` — see [[07-Dev-Guide/Testing|Testing]] for current counts |

## Try it

```bash
python -m uasset_read --version
python -m uasset_read tests/samples/BP_CombatCharacter.uasset          # normal mode to stdout
python -m uasset_read tests/samples/BP_CombatCharacter.uasset -o out.json --debug
```

```python
from uasset_read import parse_package_document

doc = parse_package_document("tests/samples/BP_CombatCharacter.uasset")
print(doc.package.layout)   # legacy
print(len(doc.objects))     # every export is preserved, not only bIsAsset ones
```

`PackageDocument` is a data model with **no `to_dict()` method** — JSON comes
from `projection.project_document()` (`src/uasset_read/projection.py`, sole
envelope producer, `mode="normal"` | `"debug"`). The CLI has 7 argparse options
and **no** view/depth/limit switch; [[06-Output/CLI|CLI]] lists them verbatim and
[[01-Getting-Started/Quick-Start|Quick-Start]] walks through both interfaces.

## Current capabilities

- **Package-first document** — `bIsAsset` adds an `asset` *role*; it never
  filters other objects out of `objects[]`.
- **Binary reader layer** — `FArchive` with byte-order handling, bounded reads
  and validated counts at trust boundaries.
- **Tagged property parsing** — depth-gated (`package` / `object` / `asset` /
  `decode`).
- **Semantic handlers** — 21 registered handler instances in
  `parsers/asset_types/handlers_impl.py` covering the
  Blueprint family, DataTable/StringTable, Texture, Sound, Material family,
  Skeleton/Mesh/Physics, Niagara and animation types; each reports explicit
  `coverage` status.
- **Blueprint deep decode** at `depth="decode"` — graphs, nodes and pins,
  variables whose `VarType` is decoded as `FEdGraphPinType`, and **Kismet
  bytecode decompilation**. Both are implemented; they are not pending work.
- **Structured diagnostics** — `severity` / `code` / `message` / `stage` /
  `effect` in the document rather than process-global logging or crashes.
- **Agent tools** — `inspect_package`, `extract_payload` (cooked sidecars;
  see below).

## Superseded — deleted with the v1 pipeline

`core/`, `semantic/`, `renderers/`, `pipeline/`, `link/`, `graph/`,
`blueprint/`, `cpp_gen/`, `ir_builder.py`, `run.py`; the renderer registry;
graph IR (`PackageIR`, `ExportIR`, `GraphIR`, `NodeIR`, `PinIR` — there is no
`models/ir.py`); Semantic JSON 1.x and Markdown output; the entry points
`parse_single`, `parse_batch`, `diff_single`, `list_formats`,
`build_semantic_ir`; and the retired CLI flags `--legacy-json`, `--markdown`,
`--list-formats`, `--diff` (they are rejected, not silently
ignored). `--batch`/`--batch-format` were **retired again** by the 2026-09-28
v4 output amendment (the v4 CLI rejects them). [[06-Output/Renderers|Renderers]] and [[04-Advanced-Features/Linker|Linker]] are kept as **historical** records of
what was removed. Typed Blueprint C++ projection (`cpp_declaration` /
`cpp_migration`) is **retired** by the same v4 amendment.

There is **no animation IR module** any more; AnimBlueprint state machines are extracted inline by `parsers/asset_types/handlers_impl.py`.

## Not implemented (target)

| Capability | State |
|---|---|
| Zen package reader | target — no `FZenPackageSummary` support in `src/` |
| `.pak` container reading | **partial** — index + plain-entry reader (`parsers/pak_reader.py`, #651); document ingestion stays loose-files-only |
| IoStore | partial — `iostore.read_toc` parses `.utoc`; `.ucas` chunk extract and Zen package bodies are target |
| Raw JSON / INI / LocRes / audio file parsers | target — not part of the package path |
| Unversioned properties | partial — mapping-driven only; there is **no `SchemaProvider`** anywhere in `src/` |
| External container payload extraction | **partial** — cooked `.uexp`/`.ubulk` sidecars work via export serial-slice discovery (no BulkData header scan); Zen/`.ucas` and missing export index still return `PAYLOAD_EXTRACTION_DEFERRED` |
| C++ skeleton generation | retired — no `cpp_gen/`, and typed C++ projection was retired by the 2026-09-28 v4 amendment |
| Parent-asset resolution | retired (Gate G product decision, 2026-09-10) — `super_ref` is reported, never resolved into another document |
| Macro / execution-graph expansion | target — nodes are recognised, not expanded |
| `.uasset` writer | out of scope for the read-only milestone — needs a separate approved design |

Full list, plus the fixture gaps that cap what is proven: [[01-Getting-Started/Constraints|Constraints]].

## Wiki map

**Getting Started**
- [[01-Getting-Started/Overview|Overview]] — positioning, current capabilities, version history
- [[01-Getting-Started/Quick-Start|Quick-Start]] — install, CLI, Python API
- [[01-Getting-Started/Constraints|Constraints]] — current limitations vs target constraints

**Architecture**
- [[02-Architecture/Pipeline|Pipeline]] — the v2 package-first pipeline (current)
- [[02-Architecture/FArchive|FArchive]] — binary reader layer (current)
- [[02-Architecture/IR|IR]] — graph/animation IR layers superseded; no IR modules remain

**Core Modules**
- [[03-Core-Modules/Parsers|Parsers]] — property stream parsing and asset-type readers
- [[03-Core-Modules/Serializers|Serializers]] — header, tables, property tags, graph binaries
- [[03-Core-Modules/Models|Models]] — data models under `models/`
- [[03-Core-Modules/Exceptions|Exceptions]] — exception and diagnostics types

**Advanced Features**
- [[04-Advanced-Features/Blueprint|Blueprint]] — Blueprint decoding in the v2 layer (current)
- [[04-Advanced-Features/Graph|Graph]] — graph reading at `depth="decode"` (current)
- [[04-Advanced-Features/Kismet|Kismet]] — bytecode decompilation and UFunction script reader (current)
- [[04-Advanced-Features/Linker|Linker]] — v1 two-phase linker (**historical**, module deleted)
- [[04-Advanced-Features/CPP-Generator|CPP-Generator]] — C++ skeleton generation (**retired/superseded**, not a target)

**Container Systems** — all **target / unimplemented**, format background only
- [[05-Container-Systems/PAK|PAK]] · [[05-Container-Systems/IoStore|IoStore]] · [[05-Container-Systems/Raw-Files|Raw-Files]]

**Output**
- [[06-Output/CLI|CLI]] — the live `--help` surface, 7 argparse options (current)
- [[06-Output/Output-Format|Output-Format]] — `uasset_read.package` `format_version: "4.0"` envelope, `normal`/`debug` (current)
- [[06-Output/Projection|Projection]] — the projection layer in `projection.py` (current)
- [[06-Output/Renderers|Renderers]] — v1 renderer system (**historical**, deleted)

**Developer Guide**
- [[07-Dev-Guide/Public-API|Public-API]] — the four public names and their signatures
- [[07-Dev-Guide/Testing|Testing]] — test suite and markers
- [[07-Dev-Guide/Contributing|Contributing]] — repository rules and workflow
- [[07-Dev-Guide/UE-Reference|UE-Reference]] — tracing format facts to Unreal Engine source

Start with [[01-Getting-Started/Overview|Overview]] if you are evaluating the library, [[01-Getting-Started/Quick-Start|Quick-Start]] if
you want to run it, and [[07-Dev-Guide/Public-API|Public-API]] if you are integrating it.
