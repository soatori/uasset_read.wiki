# PAK Container Reading

> **Status: target / unimplemented.** uasset_read cannot read `.pak` containers today.
> The rest of this page is a reality check, Unreal Engine format background, and the
> target design — not a feature list.

## Reality check (current)

| Claim | Status | Evidence |
|-------|--------|----------|
| Any `.pak` reader | **not implemented** | There is no `src/uasset_read/pak/` package, and no `PakFileReader`, `FPak`, `FPakInfo` or `parse_pak` symbol anywhere in `src/` |
| Container decompression | **not implemented** | `zstandard` / `brotli` are imported only by `src/uasset_read/mappings.py` for `.usmap` mapping data; there is no `lz4` import anywhere in `src/` |
| `.pak` test sample | **missing** | `tests/samples/manifest.json` fixture gap `pak_container` → `status: "missing"`; the tracked `MyProject-Windows.pak` is an IoStore-wrapper negative case (`kind == "iostore_wrapper"`), not a traditional FPakFile |
| `source.kind = "pak"` | **reserved literal** | The output schema allows `loose \| pak \| iostore \| memory`, but `_build_source_info()` in `src/uasset_read/parsers/legacy_reader.py` always emits `"loose"` |
| Container in the document | **filesystem only** | `python -m uasset_read <file> --list-package-files` reports `"container": "filesystem"`; `open_package_bundle()` in `src/uasset_read/package.py` only resolves a loose `.uasset`/`.umap` path plus same-named sidecar files, via `FileSystemPackageProvider` (the only provider, and its `container` attribute is the literal `"filesystem"`) |

The only "container" concept implemented today is the loose package bundle: a
`.uasset`/`.umap` on the filesystem plus optional `.uexp`/`.ubulk`/`.uptnl` sidecars
(`PACKAGE_PAYLOAD_EXTENSIONS` in `src/uasset_read/package.py`). See
[Raw-Files](Raw-Files).

## What you can actually do today (current)

Extract the package you care about with an external tool, then parse the extracted
loose file. The CLI's positional argument is documented as a path to a
`.uasset`/`.umap` file:

```bash
python -m uasset_read path/to/extracted/file.uasset
python -m uasset_read path/to/extracted/file.uasset --depth package
```

There is no supported way to hand a `.pak` path to this tool.

## Removed from this page

The previous revision asserted "complete parsing for UE `.pak` containers (v1–v12)",
cited a source directory that does not exist, and showed a `PakFileReader("game.pak",
aes_key=None)` context-manager example with `.info`, `.list_files()` and `.extract()`.
That was **historical documentation of an API that does not exist in this repository's
`src/`**. It cannot run, so the example is deleted and no replacement is offered. The
old numeric compression-method table (index → codec, with a "stdlib"/"optional"
dependency column) was also removed: it described neither Unreal's FName-based method
table nor this project's code.

## Unreal Engine `.pak` format background

**Reference material only — this is not a capability of uasset_read.** Every `FPak*`
and `PakFile_*` name below is an Unreal Engine C++ type or constant from
`Runtime/PakFile/Public/IPlatformFilePak.h`, not a Python class in this project. Full
field tables live in `docs/formats/uasset/cooked/pak.md` in the main repository.

### File layout (UE format background)

```
[data region: FPakEntry + file data]   — interleaved, possibly compressed/encrypted
...
[index region]                         — DirectoryIndex (tree)
[FPathHashIndex]                       — v10+
[EncodedPakEntries]                    — v10+
[FPakInfo]                             — trailer: magic, version, index offset
```

The trailer is read from the end of the file; `FPakInfo.Magic` is `0x5A6F12E1`, and
`IndexOffset` locates the index region.

### Index versions (UE format background)

| Value | UE constant | Key feature |
|-------|-------------|-------------|
| 1 | `PakFile_Version_Initial` | Initial version |
| 2 | `PakFile_Version_NoTimestamps` | Timestamp field removed |
| 3 | `PakFile_Version_CompressionEncryption` | Compression/encryption support |
| 4 | `PakFile_Version_IndexEncryption` | Encrypted index support |
| 5 | `PakFile_Version_RelativeChunkOffsets` | Compression-block offsets relative to data start |
| 6 | `PakFile_Version_DeleteRecords` | Delete records |
| 7 | `PakFile_Version_EncryptionKeyGuid` | Encryption key GUID |
| 8 | `PakFile_Version_FNameBasedCompressionMethod` | FName-based compression method table |
| 9 | `PakFile_Version_FrozenIndex` | **Deprecated** — UE fatals with "Regenerate Paks" |
| 10 | `PakFile_Version_PathHashIndex` | Path hash index, encoded entry locations |
| 11 | `PakFile_Version_Fnv64BugFix` | Fnv64 hash fix |
| 12 | `PakFile_Version_Utf8PakDirectory` | UTF-8 directory names |

### Trailer and entry fields (UE format background)

`FPakInfo`: `Magic` (uint32), `Version` (int32), `IndexOffset` (int64), `IndexSize`
(int64), `IndexHash` (20-byte SHA-1), `bEncryptedIndex` (uint8, v4+),
`EncryptionKeyGuid` (FGuid, v7+), `CompressionMethods` (`TArray<FName>`, v8+). Related
constants: `CompressionMethodNameLen = 32`, `MaxNumCompressionMethods = 5`,
`MaxChunkDataSize = 64KB`.

`FPakEntry`: `Offset` (int64), `Size` (int64, serialized/compressed size),
`UncompressedSize` (int64), `CompressionMethodIndex` (uint32 — int32 enum converted
before v8, FName table index from v8), `CompressionBlocks` (v3+, serialized only when
the method index is non-zero), `Flags` (uint8, v3+: `Flag_None` / `Flag_Encrypted` /
`Flag_Deleted`), `CompressionBlockSize` (uint32, v3+), `Hash[20]` (SHA-1). v1 also
carried a `Timestamp`, removed at v2.

`FPakCompressedBlock`: `CompressedStart` / `CompressedEnd` — relative to the start of
the compressed data from v5, absolute file offsets before v5. Block position is
`FPakEntry.Offset + CompressedStart`.

### Compression (UE format background)

From index version 8 the format stores an FName compression-method table in the
trailer (at most 5 entries) rather than a numeric codec enum, so a reader must resolve
method names against that table. UE's method set includes a proprietary codec (Oodle)
that has no open implementation. **uasset_read performs no container decompression
today**, so the codec question is currently moot.

## Target design (target — Phase 5)

Per the canonical refactor design, `docs/designs/2026-08-26-package-first-uasset-parser-refactor.md`
in the main repository:

- Containers enter the architecture as `Source` implementations, never as new document
  types. The design lists a planned `PakEntrySource`; **it is not present in `src/`
  today** — only `FileSource`, `MemorySource` and the bounded `SliceReader` exist, in
  `src/uasset_read/package.py`.
- Pak decryption and decompression belong to the Source layer and must not leak into
  the package reader, which only ever calls `read_at(offset, size)`.
- Phase 5 (Zen & Container Streaming) is the delivery phase for container streaming.
  Its gating condition is a real fixture: the `pak_container` gap in
  `tests/samples/manifest.json` records `status: "missing"`, `minimum_samples: 1`,
  recommended "1 .pak with 10+ packages inside", and verification steps requiring that
  the index parse, that individual `.uasset` files extract, and that the extracted
  files then parse into a `PackageDocument`.
- Payload routing to container-backed regions remains deferred: cooked sidecar
  extraction works; container-backed (`.pak`) regions still return
  `code="PAYLOAD_EXTRACTION_DEFERRED"` when they cannot be resolved.

Until that work lands, treat every `.pak` statement on this page as format reference
material or a target, not as something you can call.

**Related**: [IoStore](IoStore) · [Raw-Files](Raw-Files)
