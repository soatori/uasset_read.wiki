# CLI Interface

> **Status: current — matches `v0.6.0-dev`.** This page mirrors the live `--help`
> surface of `python -m uasset_read`. The v1 pipeline is deleted: the CLI holds no
> parse logic, has exactly one parse path (the v2 package document), and produces
> exactly one output format.

## Invocation

The entry point is `python -m uasset_read`. **There is no `run.py`** in the
repository; every `python run.py ...` example you may find in older revisions of
this wiki is **historical** and cannot run.

```text
usage: uasset_read [-h] [--version] [--depth {package,object,asset,decode}]
                   [--limit LIMIT] [--max-bytes MAX_BYTES] [--output FILE]
                   [--mappings FILE] [--game NAME] [--tolerant] [--strict]
                   [--log-level {debug,info,warning,error,off}]
                   [--log-dir DIR] [--log-cleanup | --no-log-cleanup]
                   [--log-keep-latest N] [--log-max-total-mb MB]
                   [--log-max-bytes BYTES] [--log-backup-count N]
                   [--log-format {text,json}] [--clean-logs]
                   [--list-package-files]
                   [file]

Parse Unreal Engine .uasset/.umap files and output structured data
```

```bash
python -m uasset_read path/to/file.uasset
python -m uasset_read --version          # -> uasset_read 0.6.0-dev
```

`file` is a **single optional positional** argument: the path to one
`.uasset`/`.umap` file. The CLI parses one package per run — there is no
directory argument and no batch mode.

## Live Flags

This is the complete flag set (21 flags plus the positional `file`). Anything
not listed here does not exist.

### Positional

| Argument | Description |
|----------|-------------|
| `file` | Path to `.uasset`/`.umap` file to parse |

### General

| Flag | Description |
|------|-------------|
| `-h`, `--help` | Show the help message and exit |
| `--version` | Show the program version and exit |

### Projection controls

| Flag | Values / type | Default | Description |
|------|---------------|---------|-------------|
| `--depth` | `{package, object, asset, decode}` | `asset` | Projection depth: package (headers only), object (properties), asset (semantic), decode (full) |
| `--limit` | int | unset | Maximum number of objects to include in output |
| `--max-bytes` | int | unset | Maximum output size in bytes (truncates objects to fit) |

`--depth` is the only projection knob on the CLI. The document `view`
(`semantic` / `raw` / `debug`) and the envelope `sections` allowlist are
**Python-side arguments of `project_document(...)`** and have no CLI switch —
CLI output is always `view: "semantic"`. See [[06-Output/Formatters|Formatters]].

### Input / mode

| Flag | Values / type | Description |
|------|---------------|-------------|
| `--output` | `FILE` | Write output to file instead of stdout |
| `--mappings` | `FILE` | Load `.usmap`/`.jmap` type mappings |
| `--game` | `NAME` | Enable game-specific property readers |
| `--tolerant` | switch | Enable tolerant mode (default) |
| `--strict` | switch | Disable tolerant mode |

Effective mode is `tolerant = not args.strict`, so `--tolerant` is a no-op
against the already-default `True`, and `--strict` wins when both are given.

`--mappings` is loaded through `TypeMappingsProvider.from_file(...)` inside the
legacy reader. Unversioned property support driven by mappings is **partial**:
an unversioned export with no mappings is returned as an opaque block rather
than decoded field-by-field. There is no `SchemaProvider` in
`src/` at all — not even an interface; the name has zero matches.

### Logging controls

| Flag | Values / type | Default | Description |
|------|---------------|---------|-------------|
| `--log-level` | `{debug, info, warning, error, off}` | unset → `debug` in `LogConfig` | File log level: debug, info, warning, error, or off |
| `--log-dir` | `DIR` | unset → `./log` | Write project logs to DIR instead of ./log |
| `--log-cleanup` / `--no-log-cleanup` | `BooleanOptionalAction` | enabled | Clean old run logs automatically (default: enabled) |
| `--log-keep-latest` | `N` (int) | unset → 20 | When cleanup is enabled, keep only the newest N complete runs |
| `--log-max-total-mb` | `MB` (int) | unset → 500 MiB | When `--log-cleanup` is set, cap total log storage to MB megabytes |
| `--log-max-bytes` | `BYTES` (int) | 10000000 | Max size per log file in bytes (default: 10MB) |
| `--log-backup-count` | `N` (int) | 5 | Number of backup log files to keep (default: 5) |
| `--log-format` | `{text, json}` | `text` | Log output format: text (default) or json |

`--log-cleanup` and `--no-log-cleanup` are one option pair (argparse
`BooleanOptionalAction`); `--help` lists them as a single entry
`--log-cleanup | --no-log-cleanup`.

**What these flags actually drive today (current).** Library code does not
configure process-global logging, and the log-writing machinery was deleted with
the v1 pipeline. `_log_config_from_args()` builds a `LogConfig`, but only
`dir`, `keep_latest` and `max_total_bytes` are read — by the `--clean-logs` path
(see `src/uasset_read/config.py` and `src/uasset_read/project_logging.py` in the
main repository). `--log-level`, `--log-max-bytes`, `--log-backup-count`,
`--log-format` and the `--log-cleanup` pair are accepted and carried in
`LogConfig` without a live consumer; several are documented in the source
docstring as historical fields.

### Utility

| Flag | Description |
|------|-------------|
| `--clean-logs` | Dry-run log cleanup plan and exit; never deletes files |
| `--list-package-files` | List discovered package files |

`--clean-logs` runs before the positional `file` is validated, so it needs no
file argument. It prints `Would delete N log file(s)` plus one path per planned
file and exits 0. Deletion requires an explicit `dry_run=False` from Python
code (`cleanup_project_logs(...)`); **no CLI flag deletes log files.**

`--list-package-files` still requires a `file` argument. Verified output shape:

```text
$ python -m uasset_read --list-package-files tests/samples/Lyra_PM_Concrete.uasset
{
  "package_kind": "asset",
  "container": "filesystem",
  "files": {
    ".uasset": "tests\\samples\\Lyra_PM_Concrete.uasset"
  }
}
```

`package_kind` is `"map"` for a `.umap` argument and `"asset"` otherwise;
`container` is `"filesystem"` (the only provider class,
`FileSystemPackageProvider`); `files` maps each discovered extension
(`.uasset`/`.umap` plus any `.uexp`/`.ubulk`/`.uptnl` sidecar present on disk)
to its path. No tracked sample ships sidecars, so `.uexp`/`.ubulk`/`.uptnl`
entries are **not** exercised by the test corpus.

## Retired Flags

These five flags are recognised only to be rejected. They error out because they
were removed together with the v1 pipeline:

| Retired flag | Replacement |
|--------------|-------------|
| `--legacy-json` | default v2 package-document output |
| `--markdown` | none — Markdown output no longer exists, see [[06-Output/Renderers|Renderers]] |
| `--list-formats` | none — there is one output format |
| `--diff` | none in the CLI; the underlying diff workflow is **deferred**, not replaced |
| `--batch` | none in the CLI; the underlying batch workflow is **deferred**, not replaced |

Only the *flags* are gone. `docs/designs/2026-08-31-v1-retirement-plan.md` §5 in
the main repository records `--batch` and `--diff` capabilities as deferred
pending a separate product decision, while Markdown, Semantic 1.x JSON and the
format registry are closed as `wontfix` forever. Neither status makes a flag
usable today.

```text
Rejected input:  python -m uasset_read --batch dir/
 stderr:         uasset_read: error: --batch was removed together with the v1
                 pipeline; the v2 document output (--depth) is the only parse path
```

That command produces no document and no output file; it is shown only so the
rejection text is recognisable. Do not treat it as a supported invocation.

The check runs before `parse_args()`, so a retired flag exits **2** (argparse's
own error status), not 3. Batch mode, its `--batch-dir` option, and its stderr
`Batch export complete: N files / Success / Failed` report are all **removed**;
the batch report no longer appears from any code path.

## Flags That Do Not Exist

The following names appear in older wiki revisions or "sound obvious" but have no
option in `create_parser()`. Any of them is an unknown-argument error
(exit 3). Do **not** write examples using them:

- `--view` — `view` is Python-side only (`project_document(doc, view=...)`).
- `--object`, `--objects` — id selection is the Python parameter `object_ids`.
- `--extract-payload` — no such flag; payload extraction is deferred even in the
  Agent tool (`code="PAYLOAD_EXTRACTION_DEFERRED"`, `available_ids=[]`, reads no
  bytes).
- `--json` — there is no format switch; output is always the package document.
- `--full-parse`, `--verbose`, `--function-graphs`, `--export`, `--schema`,
  `--asset-root`, `--include-parent-assets` — v1-era options, gone.
- `--hex-view` — never a v2 flag. Hex-view recording survives only as a
  **library-level** `FArchive` capability (`enable_hex_view()`,
  `set_hex_view_context()`, `get_hex_view_entries()` in
  `src/uasset_read/archive.py` in the main repository). It is off by default and
  no v2 parse path or CLI flag turns it on.
- `--keep-latest`, `--max-total-bytes` — never existed; the real names are
  `--log-keep-latest` and `--log-max-total-mb`.

## Exit Codes

Defined in `src/uasset_read/constants.py` as `EXIT_SUCCESS`, `EXIT_PARSE_ERROR`,
`EXIT_FILE_NOT_FOUND`, `EXIT_ARGUMENT_ERROR`. All rows below were reproduced
against `v0.6.0-dev`.

| Code | Meaning | Verified trigger / stderr line |
|------|---------|--------------------------------|
| `0` | Success | Normal document output; also `--clean-logs` and `--list-package-files`, which print and exit 0 |
| `1` | Parse error that escaped the parse/projection path | `Error: Invalid package tag: 0x0` on a file whose package tag is unreadable |
| `2` | File not found / not a file | `Error: File not found: <arg>`; `Error: Not a file: <arg>` when the argument is a directory |
| `2` | Retired v1 flag | `uasset_read: error: --markdown was removed together with the v1 pipeline; ...` |
| `3` | Argument error | `Error: file argument is required` when no positional is given (and no `--clean-logs`); unknown flag such as `--bogus`; failure writing `--output` (`Error writing to file: ...`) |

**Important caveat (current behaviour).** Default tolerant mode converts most
structural failures into the document itself: parsing a 7-byte garbage file with
no flags still exits **0** and returns a valid envelope carrying
`{"severity": "error", "code": "PACKAGE_READ_FAILED", ...}` in `diagnostics[]`
with an empty `objects[]`. `--strict` on the same file also exited 0 in
verification — treat "exit 1" as "an exception escaped", not as "the parse
failed". Always check `diagnostics[]` and `summary.object_count`.

Error messages on stderr are path-sanitized: absolute paths in exception text
are collapsed to their basename by `_sanitize_error_message()`; full detail goes
to the debug logger.

## Examples

All commands below were run from a checkout of the main repository, where
`tests/samples/` is tracked; the referenced files exist there.

```bash
# Default projection (asset depth, semantic view)
python -m uasset_read tests/samples/Lyra_PM_Concrete.uasset

# Headers only, first 2 objects, byte-capped -> compact JSON (no pretty printing)
python -m uasset_read --depth package --limit 2 --max-bytes 4096 tests/samples/Lyra_PM_Concrete.uasset

# Budget so tight that no object fits: truncation block + TRUNCATED/BUDGET_EXHAUSTED
python -m uasset_read --max-bytes 1200 tests/samples/ALS_FootstepDataTable.uasset

# Full decode (properties + handler semantics)
python -m uasset_read --depth decode tests/samples/ALS_FootstepDataTable.uasset

# File output instead of stdout
python -m uasset_read --output out.json tests/samples/Lyra_PM_Concrete.uasset

# Non-tolerant mode
python -m uasset_read --strict tests/samples/Lyra_PM_Concrete.uasset

# Sidecar / bundle discovery, then exit
python -m uasset_read --list-package-files tests/samples/Lyra_PM_Concrete.uasset

# Log cleanup dry-run (needs no file argument, never deletes)
python -m uasset_read --clean-logs
```

## Output

The single output is the v2 package document, specified in [[06-Output/Output-Format|Output-Format]].

- No `--max-bytes`: JSON is written with `indent=2`.
- With `--max-bytes`: JSON is written with compact separators, matching the byte
  measure inside `project_document`, so the cap is not broken by indentation.
- Without `--output`: JSON goes to stdout (reconfigured to UTF-8 with
  `errors="replace"` where the stream allows it).
- With `--output FILE`: the JSON is written to that file and the single line
  `Output written to <path>` goes to stderr.

Verified minimal run:

```text
$ python -m uasset_read tests/samples/Lyra_PM_Concrete.uasset
{
  "format": "uasset_read.package",
  "format_version": "2.0",
  "view": "semantic",
  "depth": "asset",
  ...
}
```

### Object-count and byte limits

`--limit` paginates the object page. When items remain, `next_offset` and a
`truncation` block appear:

```text
$ python -m uasset_read --limit 2 tests/samples/ALS_FootstepDataTable.uasset
  "next_offset": 2,
  "truncation": {"total": 3, "offset": 0, "returned": 2, "truncated": 1}
```

`--max-bytes` drops trailing objects until the encoding fits. When objects were
dropped you get `truncation` with `reason`/`budget`/`actual`/`objects_dropped`
plus diagnostics carrying `code: "TRUNCATED"` and, if nothing at all fit,
`code: "BUDGET_EXHAUSTED"` whose message tells you to retry with a larger
`max_bytes`. A budget too small for the minimal envelope raises instead. See
[[06-Output/Output-Format|Output-Format]] for the full field contract.

## Stream Conventions

- **stdout**: document JSON only (and the `--list-package-files` / `--clean-logs`
  reports).
- **stderr**: `Output written to ...`, all `Error: ...` lines, argparse usage
  errors.
- Batch reports and format listings described by older revisions of this page are
  **historical**.

## Related

- [[06-Output/Output-Format|Output-Format]] — the document envelope and field contract
- [[06-Output/Formatters|Formatters]] — projection views, selection, pagination, byte budget
- [[06-Output/Renderers|Renderers]] — **historical**: the removed renderer/Markdown pipeline
- [[02-Architecture/Pipeline|Pipeline]] — how a run flows through the v2 readers
- [[07-Dev-Guide/Public-API|Public-API]] — the Python API these flags wrap
