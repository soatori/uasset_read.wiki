# IoStore Container

> **Status: mostly target.** uasset_read can parse IoStore `.utoc` directory
> indexes via `iostore.read_toc`. It cannot extract `.ucas` chunks or parse Zen
> package bodies today. There is no `IoStoreReader` / `ZenPackageReader` class.
> This page is a reality check, Unreal Engine format background, and the target design.

## Reality check (current)

| Claim | Status | Evidence |
|-------|--------|----------|
| IoStore package body extract | **target** | `src/uasset_read/iostore.py` can parse `.utoc` directory indexes (`read_toc`); `.ucas` chunk extract and Zen package bodies are not implemented |
| IoStore sample | **partial** | `tests/samples/manifest.json` fixture gap `iostore_container` → `status: "partial"`: the tracked `.utoc` files cover TOC parsing and directory-index listing, but the 259 MB `MyProject-Windows.ucas` is gitignored and no `.ucas` chunk body is decoded |
| Zen package sample | **not required** | Gap `zen_package` → `status: "not_required"` (2026-09-27 product decision): full IoStore package-body decoding is outside the product target; only the truthful format-boundary regression is retained |
| `ZenPackageReader` | **out of product scope** | No such class in `src/` (the boundary module was removed 2026-10-15); the only package reader is `LegacyPackageReader` (`parsers/legacy_reader.py`). `iostore.read_toc` exists for TOC-only inspection |
| `source.kind = "iostore"` | **reserved literal** | Schema allows `loose \| pak \| iostore \| memory`; `_build_source_info()` in `src/uasset_read/parsers/legacy_reader.py` hard-codes `"loose"` |
| `package.layout = "zen"` | **reserved literal** | Schema allows `legacy \| zen`; the only reader passes `package_layout="legacy"`, so `zen` is never produced |
| `payloads[].source_region = "ucas"` | **unreachable** | Schema allows `main \| uexp \| ubulk \| uptnl \| ucas`; Zen/`.ucas` extraction is deferred so that region never appears |
| Payload extraction | **partial** | Cooked sidecars extract via `models/payloads.py` + `agent_tools.extract_payload`; Zen/`.ucas` remains deferred and returns `PAYLOAD_EXTRACTION_DEFERRED` |

A `.utoc` or `.ucas` path is **not** a valid input to the tool. The CLI positional
argument is documented as a path to a `.uasset`/`.umap` file, and the document's
`source.kind` is always `"loose"` — plain filesystem discovery, no container.

## Removed from this page

The previous revision showed a `with IoStoreReader("game.utoc", "game.ucas")` example
calling `.extract_path()` and `.list_files()`. That class does not exist in this
repository's `src/`; the example cannot run, so it is deleted and no replacement is
offered. The version claims "introduced in UE5.3+" and "UE Version: UE5.0+" were also
removed — they were untraceable and contradicted each other. UE5.3 appears on this page
only as the version requested in the `iostore_container` sample-acquisition note.

## Unreal Engine IoStore format background

**Reference material only — this is not a capability of uasset_read.** Every `FIo*`
and `EIo*` name below is an Unreal Engine C++ type, not a Python class here. Full field
tables live in `docs/formats/uasset/cooked/iostore.md` in the main repository.

### Dual-file layout (UE format background)

- `.utoc` — table of contents: chunk id array, offset/length array, compression blocks,
  tag chunk information, GUID, and partition metadata.
- `.ucas` — bulk data store; may be split into partitions (`_s1.ucas`, `_s2.ucas`, …).
- A cooked `.uasset` is not one file inside the container: it is split into several
  chunks by type (`ExportBundleData`, `BulkData`, `OptionalBulkData`, …).

### `EIoStoreTocVersion` (UE format background)

| Value | Name | Key feature |
|-------|------|-------------|
| 0 | `Invalid` | Invalid version |
| 1 | `Initial` | Initial version |
| 2 | `DirectoryIndex` | `DirectoryIndexBuffer` added |
| 3 | `PartitionSize` | `PartitionCount` / `PartitionSize` added |
| 4 | `PerfectHash` | Perfect hash seeds added |
| 5 | `PerfectHashWithOverflow` | Chunks outside the perfect hash added |
| 6 | `OnDemandMetaData` | Deprecated |
| 7 | `RemovedOnDemandMetaData` | On-demand metadata removed |
| 8 | `ReplaceIoChunkHashWithIoHash` | BLAKE3-160 `FIoHash` replaces `FIoChunkHash` |

The TOC header starts with the 16-byte `TocMagic` `"-==--==--==--==-"`. Source:
`Runtime/Core/Internal/IO/IoStore.h`.

### Chunk identity and addressing (UE format background)

- `FIoChunkId` — 12 bytes (`Runtime/Core/Public/IO/IoChunkId.h`). `Id[0..7]` = uint64
  chunk id (usually `FPackageId`), `Id[8..9]` = uint16 chunk index, `Id[11]` =
  `EIoChunkType`.
- `FIoOffsetAndLength` — 10 bytes packed as two big-endian 5-byte (40-bit) integers:
  offset in `.ucas`, then length (`Runtime/Core/Internal/IO/IoOffsetLength.h`).
- `FIoStoreTocCompressedBlockEntry` — 12 bytes: 40-bit offset, 24-bit compressed size,
  24-bit uncompressed size, 8-bit compression-method index.

### `EIoChunkType` (UE format background)

| Value | Name | Description |
|-------|------|-------------|
| 0 | `Invalid` | Invalid type |
| 1 | `ExportBundleData` | Export bundle data (the package body) |
| 2 | `BulkData` | Bulk data |
| 3 | `OptionalBulkData` | Optional bulk data (e.g. high-resolution textures) |
| 4 | `MemoryMappedBulkData` | Memory-mapped bulk data |
| 5 | `ScriptObjects` | Script object data |
| 6 | `ContainerHeader` | Container header |
| 7 | `ExternalFile` | External file |
| 8 | `ShaderCodeLibrary` | Shader code library |
| 9 | `ShaderCode` | Shader code |
| 10 | `PackageStoreEntry` | Package store entry |
| 11 | `DerivedData` | Derived data |
| 12 | `EditorDerivedData` | Editor derived data |
| 13 | `PackageResource` | Package resource |

### IoStore vs PAK (UE format background)

| Feature | PAK | IoStore |
|---------|-----|---------|
| File structure | Single `.pak` | Paired `.utoc` + `.ucas`, possibly partitioned |
| Unit of storage | Whole file per entry | Chunks split by type |
| Lookup | Directory / path-hash index | Perfect hash (TOC version 4+) |
| Read path | Range read of an entry | Range read of a chunk |
| uasset_read support today | **not implemented** | **not implemented** |

## Target design (target — Phase 5)

Per the canonical refactor design,
`docs/designs/2026-08-26-package-first-uasset-parser-refactor.md` in the main
repository:

- IoStore is meant to appear as a `Source` implementation (the design names a planned
  `IoStoreChunkSource`) so that the package layer keeps converging on one object model
  regardless of where the bytes came from. **Not present in `src/` today.**
- Zen package-body decoding is **outside the product target** (2026-09-27 product
  decision). The design had planned a `ZenPackageReader` for the
  `FZenPackageSummary`/`FZenPackageHeader` layout carried by the `ExportBundleData`
  chunk, building the same shared tables model as `LegacyPackageReader`; no such class
  exists in `src/` and none is planned.
- Phase 5 deliverables also include compression/encryption **capability reporting** and
  package-trailer / external-payload routing.
- Phase 5 exit condition: a real `.utoc`/`.ucas` fixture can list package objects, and
  reading one object does not copy the whole container into memory.
- Fixture requirement recorded in `tests/samples/manifest.json` (`iostore_container`):
  minimum 1, recommended "1 .utoc + 1 .ucas pair with 5+ packages inside", acquisition
  text asks for a UE5.3+ pair plus a few contained `.uasset` files for
  cross-validation.

IoStore and Zen layout are therefore **target** work, gated on legitimate samples — not
features you can enable from the CLI or the Python API.

**Related**: [PAK](PAK) · [Raw-Files](Raw-Files)
