# Raw File Parsing

> **Status: mostly target / unimplemented.** uasset_read is a `.uasset`/`.umap`
> package parser. The only other file types it opens today are type-mapping files
> (`.usmap`, `.jmap`, `.jmap.gz`) and the sidecars it can *list* (`.uexp`, `.ubulk`,
> `.uptnl`). There are no JSON-descriptor, INI, LocRes, LocMeta or audio file parsers.

## Core API

The public surface is one parse entry point (`uasset_read.__all__` exposes
`__version__`, `parse_package_document`, `ParseError`, `FArchive`):

```python
parse_package_document(
    file_path: str | Path,
    *,
    tolerant: bool = True,
    mappings_path: str | None = None,
    game: str | None = None,
    depth: Literal["package", "object", "asset", "decode"] = "asset",
    object_ids: list[str] | None = None,
) -> PackageDocument
```

`file_path` must be a `.uasset` or `.umap` file. Equivalent CLI (there is no `run.py`):

```bash
python -m uasset_read path/to/file.uasset
python -m uasset_read path/to/file.uasset --mappings path/to/mappings.usmap
```

## What each raw file type is today

| Extension | Status | Reality |
|---------|--------|---------|
| `.uasset`, `.umap` | **current** | The only document input; parsed by `LegacyPackageReader` in `src/uasset_read/parsers/legacy_reader.py` |
| `.usmap` | **current** (optional input) | Loaded for `--mappings` / `mappings_path=`. Reader in `src/uasset_read/mappings.py`; compression method 0 (none), 2 (Brotli, needs the optional `brotli` package) and 3 (ZStandard, needs the optional `zstandard` package) — anything else raises `ParseError` |
| `.jmap`, `.jmap.gz` | **removed** (2026-09-10) | CUE4Parse-compatible JSON mappings were dropped; `.usmap` is the only mapping format (`mappings.py` has zero `jmap` matches) |
| `.uexp` | **current (wired)** | `PACKAGE_PAYLOAD_EXTENSIONS` and `open_package_bundle()` in `src/uasset_read/package.py` discover it, and `PackageBundle.open_archive()` splices it into the `PackageArchive` the reader consumes. An address-space guard in `parsers/legacy_reader.py` rejects the `.uexp` region (`reject_uexp_region()`) when `main_size != TotalHeaderSize`, so SerialOffsets cannot misresolve. |
| `.ubulk`, `.uptnl` | **payload path** | Same sidecar discovery as `.uexp`; `payloads[]` descriptors are emitted in the v4 document, and bytes are read on demand by `agent_tools.extract_payload` (export serial-slice discovery — no BulkData header scan) when an export index resolves |
| `.json` | **output only** | PackageDocument JSON (`format: "uasset_read.package"`, `format_version: "4.0"`) to stdout or `--output`. No JSON *input* for assets, apart from `.usmap` mappings |
| `.pak`, `.utoc`, `.ucas` | **partial** | `.pak` index + plain entries via `parsers/pak_reader.py`; `.utoc` TOC parse via `iostore.read_toc`; `.ucas` chunk bodies not implemented — see [PAK](PAK) and [IoStore](IoStore) |
| `.ini` | **not implemented** | Zero matches in `src/`; UE `.ini` config files are not read |
| `.locres`, `.locmeta` | **not implemented** | Zero matches in `src/`; no localization-resource reader |
| `.ogg`, `.wav` | **not implemented** | Zero matches in `src/`; no audio-file parser and no decoder |

### Audio: what does exist

Audio is reached through the **package**, not through a loose media file:
`SoundHandler` in `src/uasset_read/parsers/asset_types/handlers_impl.py` enriches `SoundWave`, `SoundCue`
and `SoundAttenuation` objects with a `kind: "sound"` semantic block, pulling
`Duration`, `SampleRate` and `NumChannels` out of the parsed property bag and
recording `handler.SoundHandler` coverage. Actual audio samples are bulk payload;
`extract_payload` reads cooked `.uexp`/`.ubulk` sidecars when an export index
resolves, and returns `PAYLOAD_EXTRACTION_DEFERRED` otherwise.

## Removed from this page

These names appeared in the previous revision's "Core API" and "Supported Types"
tables. All have **zero occurrences in `src/`** and no equivalent exists; they were
documentation for an API that was never implemented here, and they are gone:

`parse_raw_file()` · `RawFileResult` · `parse_json_descriptor()` · `parse_ini_file()` ·
`parse_locres()` · `parse_locmeta()` · `parse_audio_metadata()`

## UE format background (reference only, not this project's capability)

Unreal stores localization strings, config and cooked bulk media in dedicated binary
formats, and audio is normally carried as bulk data inside a cooked package (or its
`.ubulk`/container sidecar) rather than as a standalone media file. Field-level notes
for audio live in `docs/formats/uasset/assets/audio-structure.md` and
`docs/formats/uasset/assets/audio-compression.md` in the main repository. Reading those
formats is **not** implemented in uasset_read.

## Target design (target)

Per `docs/designs/2026-08-26-package-first-uasset-parser-refactor.md` in the main
repository, large payloads are meant to be referenced and extracted on demand instead
of being embedded, with region-based sources for sidecars and containers. The gating
gaps are recorded in `tests/samples/manifest.json`:

- `sidecar_files` → `status: "missing"`, `needed_for`: "Phase 1 (bounded reader for
  sidecar regions), Phase 4 (payload descriptors)".
- `pak_container` / `iostore_container` / `zen_package` → `status: "missing"`, all
  gating Phase 5 container streaming.

Until then, treat "raw file" support as: one `.uasset`/`.umap` (with `.uexp`
spliced in when the layout allows), one optional `.usmap`/`.jmap` mapping file,
and discovery of `.ubulk`/`.uptnl` sidecars that are not read.

**Related**: [PAK](PAK) · [IoStore](IoStore)
