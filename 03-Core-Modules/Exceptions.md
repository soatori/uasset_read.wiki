# Exceptions

**Status: current** (`uasset_read 0.6.3`, package-first).

All core exception types live in one module:
`src/uasset_read/exceptions.py` (in the main repository, 33 lines). Library code
raises these and never configures process-global logging; the CLI is the only
layer that turns an exception into an exit status. The 2026-09 cleanup wave
removed `ErrorContext` and the `ParseError.context` attribute — `ParseError`
now takes a single `message` argument, and exactly four classes remain.

## Hierarchy

```
BaseException
└── Exception
    ├── UAssetError                      # exceptions.py:14  base for uasset parsing errors
    │   ├── VersionError                 # exceptions.py:20  unsupported / invalid version
    │   └── ParseError                   # exceptions.py:26  parse failure (message only, no .context)
    │       └── ExportBoundsExceeded     # exceptions.py:30  read/seek past the export bound
    ├── MemoryError
    │   └── MemoryLimitExceeded          # memory_safety.py:48  budget quota exceeded
    ├── UnsupportedSerializationVersion  # kismet/ufunction_reader.py:73
    └── InvalidScriptPropertyRange       # kismet/ufunction_reader.py:81
```

## Exception Classes

| Class | Base | Raised by | Notes |
|-------|------|-----------|-------|
| `UAssetError` | `Exception` | never raised directly in `src/` | Catch-all base for the library hierarchy |
| `VersionError` | `UAssetError` | `serializers/package_summary.py:315` (big-endian `PACKAGE_FILE_TAG_SWAPPED` magic — explicitly unsupported, no swap reader), `:320`, `:325`, `:343` | Invalid package tag, bad legacy version, unsupported UE5 version |
| `ParseError` | `UAssetError` | `archive.py` (bad offsets/sizes, unreadable names), `package.py:179` (missing sidecar), `serializers/graph_helpers.py` (invalid `FText` FString length), `parsers/property_parser.py`, `kismet/archive.py`, `kismet/bytecode_extractor.py` | `ParseError(message)` — single positional argument since the 2026-09 cleanup; `str(exc)` is the message |
| `ExportBoundsExceeded` | `ParseError` | `archive.py:103`, `:107`, `:152` (read-range enforcement) | Enforced by the per-export read range of `package.PackageArchive`; caught per export at `parsers/legacy_reader.py:1538` (status downgrade to `partial`) |

`ExportBoundsExceeded` is a `ParseError` subclass, so a single
`except ParseError` handler catches both.

## Public Surface

Only `ParseError` is public:
`uasset_read.__all__ == ['__version__', 'parse_package_document', 'ParseError', 'FArchive']`.
The remaining classes are internal plumbing reachable as
`uasset_read.exceptions.<Name>`.

```python
from uasset_read import parse_package_document, ParseError
from uasset_read.exceptions import ExportBoundsExceeded, VersionError

try:
    doc = parse_package_document("MyAsset.uasset", depth="asset", tolerant=False)
except ExportBoundsExceeded as exc:      # subclass of ParseError — catch order matters
    print(f"out of bounds: {exc}")
except ParseError as exc:
    print(f"parse failed: {exc}")
```

A missing or unreadable input file is **not** a `ParseError`: `archive.FileSource`
lets `OSError`/`FileNotFoundError` propagate from `Path.stat()` and `open()`
(`package.FileSystemPackageProvider` likewise raises `FileNotFoundError` at
`package.py:220`).
The CLI pre-checks the path and exits with `EXIT_FILE_NOT_FOUND` (2,
`constants.py:16`); any other exception escaping the parse path is reported on
stderr with internal paths stripped (`cli.py._sanitize_error_message`) and exits
with `EXIT_PARSE_ERROR` (1, `constants.py:15`). Argument errors exit 3, success
exits 0.

## Tolerant Mode

Tolerant mode is the default (`parse_package_document(tolerant=True)`, CLI
`--tolerant`; `--strict` sets `tolerant = not args.strict`). It does **not**
swallow exceptions globally — the behaviour differs per layer:

- **Archive layer**: `FArchive.validate_size()` returns `False` when tolerant
  (raising `ParseError` in strict mode) without recording a diagnostic; the
  offset/range diagnostic class it used to record (`OffsetRangeDiagnostic`) was
  removed in the 2026-09 cleanup. `validate_offset()` always raises
  (`ParseError`, or `ExportBoundsExceeded` when the offset escapes the current
  export read range). Stable-coded records come from the string/name readers via
  `_record_structured_diagnostic()` (`read_fstring`, `read_name`). Collected
  records are read back with `FArchive.get_structured_diagnostics()` — the old
  `get_diagnostics()` no longer exists.
- **Property layer**: a failing property read is converted to
  `models/fallback.PropertyFallback` (see [[03-Core-Modules/Parsers|Parsers]]) rather than aborting the
  export.
- **Document layer**: `parsers/legacy_reader.py` catches `ExportBoundsExceeded`
  (`:1538`) and `(ParseError, EOFError, struct.error, ValueError, UnicodeError)`
  (`:1549`) per export and appends a `models/diagnostics.Diagnostic`
  (`severity`, `code`, `message`, `stage`, `object_id`, `offset`, `size`,
  `effect`, `recoverable`; `to_dict()` drops `None` fields) while downgrading the affected object's
  `status.parse` to `"partial"`. Real codes include
  `PACKAGE_READ_FAILED`, `MAPPINGS_LOAD_FAILED`,
  `EXPORT_PROPERTY_BOUNDS_EXCEEDED`, `EXPORT_PROPERTY_PARSE_FAILED`,
  `EXPORT_TRAILING_BYTES_UNCONSUMED`, `EMPTY_NAME_TABLE`, `HANDLER_FAILURE`,
  `BLUEPRINT_GRAPH_PARSE_FAILED`, `KISMET_DECOMPILE_FAILED`,
  `TABLE_ROWS_TRUNCATED`, `STRING_TABLE_TRUNCATED`.
- `ObjectStatus.parse` is declared `complete | partial | opaque | failed`
  (`models/object_model.py:31`); the legacy reader currently emits `complete` and
  `partial` (exercised by the sample baseline in `tests/test_samples.py`), so
  `opaque` / `failed` are
  reserved values on today's path.

## UFunction Failure Contract (#77)

**Current** shape: `read_ufunction_script()` never lets those two exceptions
escape — it converts them unconditionally (not tolerant-gated) into a
`FunctionScriptReadResult` with `status` of `"extracted"`, `"no_script"` or
`"failed"`, plus `serialized_script`, `serialized_script_size`,
`bytecode_buffer_size`, `native_fields` and a `failure` record.
`FunctionScriptFailure` carries `error_code`, `error_message`, `function_name`,
`export_index`, `class_name`, `package_offset`, `export_offset`,
`bytecode_buffer_size`, `serialized_script_size`, `remaining_serialized`. The
`UnsupportedSerializationVersion` and `InvalidScriptPropertyRange` exceptions
wrap that same record in `.failure`, so partial results survive a failed
decompile. Downstream, `kismet/result.KismetDecompiledResult` exposes
`bytecode_status`, `error_code`, `error_message`,
`error_context`, `warnings` and `fallback_reasons`, and a pass-level failure is
surfaced as the `KISMET_DECOMPILE_FAILED` diagnostic
(`stage="semantic.kismet"`).

**Superseded**: the `parse_status` / `failure_reason` / `ExportParseStatus`
triple listed on earlier revisions of this page has zero matches in `src/` (the
only surviving `parse_status` strings are per-struct/per-handler dict keys such
as `StructValue.parse_status` and `"opaque_unversioned"`). `StatusInfo` does not
exist either; its role is filled by `ObjectStatus` + `Diagnostic`.

**Related**: [[02-Architecture/Pipeline|Pipeline]] · [[03-Core-Modules/Models|Models]]
