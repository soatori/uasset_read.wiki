# Exceptions

**Status: current** (v2, `uasset_read 0.6.0-dev`).

All core exception types live in one module:
`src/uasset_read/exceptions.py` (in the main repository, 59 lines). Library code
raises these and never configures process-global logging; the CLI is the only
layer that turns an exception into an exit status.

## Hierarchy

```
BaseException
└── Exception
    ├── UAssetError                      # exceptions.py:17  base for uasset parsing errors
    │   ├── VersionError                 # exceptions.py:23  unsupported / invalid version
    │   └── ParseError                   # exceptions.py:49  parse failure, optional .context
    │       └── ExportBoundsExceeded     # exceptions.py:57  read/seek past the export bound
    ├── MemoryError
    │   └── MemoryLimitExceeded          # memory_safety.py:48  budget quota exceeded
    ├── UnsupportedSerializationVersion  # kismet/ufunction_reader.py:73
    └── InvalidScriptPropertyRange       # kismet/ufunction_reader.py:81

ErrorContext                             # exceptions.py:30 — NOT an exception: a @dataclass
                                         #   payload attached to ParseError.context
```

## Exception Classes

| Class | Base | Raised by | Notes |
|-------|------|-----------|-------|
| `UAssetError` | `Exception` | never raised directly in `src/` | Catch-all base for the library hierarchy |
| `VersionError` | `UAssetError` | `serializers/package_summary.py:330`, `:335`, `:353` | Invalid package tag, bad legacy version, unsupported UE5 version |
| `ParseError` | `UAssetError` | `archive.py` (bad offsets/sizes, unreadable names), `package.py:139` (missing sidecar), `serializers/graph_helpers.py` (invalid `FText` FString length), `parsers/property_types.py`, `kismet/archive.py`, `kismet/bytecode_extractor.py` | `ParseError(message, context=None)`; `str(exc)` is the message, `exc.context` is an optional `ErrorContext` |
| `ExportBoundsExceeded` | `ParseError` | `archive.py:115`, `:119`, `:182` | Enforced by the per-export read range of `package.PackageArchive`; caught by `v2/package/legacy.py:759`, `:1184` |
| `ErrorContext` | `dataclass` | constructed with `context=ErrorContext(...)` in `parsers/property_parser.py`, `parsers/property_types.py`, `serializers/graph_node.py` | Fields: `offset`, `phase`, `operation`, `context_name`, `export_index`, `expected_offset`, `actual_offset`, `field_name`, `version_info` |

`ExportBoundsExceeded` is a `ParseError` subclass, so a single
`except ParseError` handler catches both.

## Public Surface

Only `ParseError` is public:
`uasset_read.__all__ == ['__version__', 'LogConfig', 'parse_package_document', 'ParseError', 'FArchive']`.
The remaining classes are internal plumbing reachable as
`uasset_read.exceptions.<Name>`.

```python
from uasset_read import parse_package_document, ParseError
from uasset_read.exceptions import ErrorContext, ExportBoundsExceeded, VersionError

try:
    doc = parse_package_document("MyAsset.uasset", depth="asset", tolerant=False)
except ExportBoundsExceeded as exc:      # subclass of ParseError — catch order matters
    print(f"out of bounds: {exc}")
except ParseError as exc:
    ctx = exc.context                    # ErrorContext | None
    if ctx is not None:
        print(f"{ctx.phase}/{ctx.operation} failed at offset {ctx.offset}: {exc}")
    else:
        print(f"parse failed: {exc}")
```

A missing or unreadable input file is **not** a `ParseError`: `v2/source.FileSource`
lets `OSError`/`FileNotFoundError` propagate from `Path.stat()` and `open()`.
The CLI pre-checks the path and exits with `EXIT_FILE_NOT_FOUND` (2,
`constants.py:14`); any other exception escaping the parse path is reported on
stderr with internal paths stripped (`cli.py._sanitize_error_message`) and exits
with `EXIT_PARSE_ERROR` (1, `constants.py:13`). Argument errors exit 3, success
exits 0.

## Tolerant Mode

Tolerant mode is the default (`parse_package_document(tolerant=True)`, CLI
`--tolerant`; `--strict` sets `tolerant = not args.strict`). It does **not**
swallow exceptions globally — the behaviour differs per layer:

- **Archive layer**: `FArchive.validate_size()` records an
  `models/diagnostics.OffsetRangeDiagnostic` and returns `False` when tolerant;
  when strict it raises `ParseError` instead. `validate_offset()` always raises
  (`ParseError`, or `ExportBoundsExceeded` when the offset escapes the current
  export read range) and records the diagnostic before raising. Stable-coded
  records are produced by `_record_structured_diagnostic()`. Collected records
  are read back with `FArchive.get_diagnostics()` and
  `FArchive.get_structured_diagnostics()`.
- **Property layer**: a failing property read is converted to
  `models/fallback.PropertyFallback` (see [[03-Core-Modules/Parsers|Parsers]]) rather than aborting the
  export.
- **Document layer**: `v2/package/legacy.py` catches
  `(ExportBoundsExceeded, ParseError, EOFError, struct.error, ValueError,
  UnicodeError)` per export and appends a `v2/diagnostics.Diagnostic`
  (`severity`, `code`, `message`, `stage`, `object_id`, `offset`, `size`,
  `effect`, `recoverable`) while downgrading the affected object's
  `status.parse` to `"partial"`. Real codes include
  `PACKAGE_READ_FAILED`, `MAPPINGS_LOAD_FAILED`,
  `EXPORT_PROPERTY_BOUNDS_EXCEEDED`, `EXPORT_PROPERTY_PARSE_FAILED`,
  `EXPORT_TRAILING_BYTES_UNCONSUMED`, `EMPTY_NAME_TABLE`, `HANDLER_FAILURE`,
  `BLUEPRINT_GRAPH_PARSE_FAILED`, `KISMET_DECOMPILE_FAILED`,
  `TABLE_ROWS_TRUNCATED`, `STRING_TABLE_TRUNCATED`.
- `ObjectStatus.parse` is declared `complete | partial | opaque | failed`
  (`v2/object_model.py:31`); the legacy reader currently emits `complete` and
  `partial` (asserted in `tests/test_core.py:1050`), so `opaque` / `failed` are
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
`bytecode_status`, `translation_status`, `error_code`, `error_message`,
`error_context`, `warnings` and `fallback_reasons`, and a pass-level failure is
surfaced as the `KISMET_DECOMPILE_FAILED` diagnostic
(`stage="semantic.kismet"`).

**Superseded**: the `parse_status` / `failure_reason` / `ExportParseStatus`
triple listed on earlier revisions of this page has zero matches in `src/` (the
only surviving `parse_status` strings are per-struct/per-handler dict keys such
as `StructValue.parse_status` and `"opaque_unversioned"`). `StatusInfo` does not
exist either; its role is filled by `ObjectStatus` + `Diagnostic`.

**Related**: [[02-Architecture/Pipeline|Pipeline]] · [[03-Core-Modules/Models|Models]]
