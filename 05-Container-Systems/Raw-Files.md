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
python -m uasset_read path/to/file.uasset --list-package-files
```

## What each raw file type is today

| Extension | Status | Reality |
|---------|--------|---------|
| `.uasset`, `.umap` | **current** | The only document input; parsed by `LegacyPackageReader` in `src/uasset_read/parsers/legacy_reader.py` |
| `.usmap` | **current** (optional input) | Loaded for `--mappings` / `mappings_path=`. Reader in `src/uasset_read/mappings.py`; compression method 0 (none), 2 (Brotli, needs the optional `brotli` package) and 3 (ZStandard, needs the optional `zstandard` package) — anything else raises `ParseError` |
| `.jmap`, `.jmap.gz` | **current** (optional input) | CUE4Parse-compatible JSON mapping files; `.gz` unwrapped with stdlib `gzip`. Dispatch is by extension, and an unknown extension raises `ParseError("Unsupported mapping file type: …")` |
| `.uexp` | **current (wired)** | `PACKAGE_PAYLOAD_EXTENSIONS` and `open_package_bundle()` in `src/uasset_read/package.py` discover it, `--list-package-files` reports it, and `PackageBundle.open_archive()` splices it into the `PackageArchive` the reader consumes. An address-space guard in `parsers/legacy_reader.py` rejects the `.uexp` region (`reject_uexp_region()`) when `main_size != TotalHeaderSize`, so SerialOffsets cannot misresolve. |
| `.ubulk`, `.uptnl` | **discovery only** | Same sidecar discovery as `.uexp`; no reader consumes them, and `payloads` is emitted as an empty list (`src/uasset_read/projection.py`) |
| `.json` | **output only** | PackageDocument JSON (`format: "uasset_read.package"`, `format_version: "2.0"`) to stdout or `--output`. No JSON *input* for assets, apart from `.jmap` mappings |
| `.pak`, `.utoc`, `.ucas` | **not implemented** | No container reader; see [PAK](PAK) and [IoStore](IoStore) |
| `.ini` | **not implemented** | Zero matches in `src/`; UE `.ini` config files are not read |
| `.locres`, `.locmeta` | **not implemented** | Zero matches in `src/`; no localization-resource reader |
| `.ogg`, `.wav` | **not implemented** | Zero matches in `src/`; no audio-file parser and no decoder |

### Audio: what does exist

Audio is reached through the **package**, not through a loose media file:
`SoundHandler` in `src/uasset_read/parsers/asset_types/handlers_impl.py` enriches `SoundWave`, `SoundCue`
and `SoundAttenuation` objects with a `kind: "sound"` semantic block, pulling
`Duration`, `SampleRate` and `NumChannels` out of the parsed property bag and
recording `handler.SoundHandler` coverage. Actual audio samples are bulk payload, and
payload extraction is deferred — the `extract_payload` agent tool always returns
`code="PAYLOAD_EXTRACTION_DEFERRED"` with `available_ids=[]` and reads no bytes.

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
