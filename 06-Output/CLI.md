# CLI Interface

> **Status: current — matches `v0.6.4`.** This page mirrors the live `--help`
> surface of `python -m uasset_read`. The v1 pipeline is deleted: the CLI holds no
> parse logic, has exactly one parse path (the package document), and produces
> exactly one output in two modes (`normal` / `debug`).

## Invocation

The entry point is `python -m uasset_read`. **There is no `run.py`** in the
repository; every `python run.py ...` example you may find in older revisions of
this wiki is **historical** and cannot run.

```text
usage: uasset_read [-h] [--version] [--debug] [--verbose] [-o FILE]
                   [--mappings FILE] [--game NAME] [--strict]
                   [file]

Parse Unreal Engine .uasset/.umap files and output structured data
```

```bash
python -m uasset_read path/to/file.uasset
python -m uasset_read --version          # -> uasset_read 0.6.4
```

`file` is a **single optional positional** argument: the path to one
`.uasset`/`.umap` file. The CLI always parses that one package at
`depth="decode"` and emits one [[06-Output/Output-Format|package document]].

## Live Flags

This is the complete flag set — eight options plus the positional. Anything not
listed here does not exist.

| Flag | Values / type | Default | Description |
|------|---------------|---------|-------------|
| `file` | path | — | `.uasset`/`.umap` package for a parse invocation |
| `-h`, `--help` | switch | — | Show help and exit |
| `--version` | switch | — | Show `uasset_read <version>` and exit |
| `--debug` | switch | off | Emit `mode: "debug"` (evidence block); default is `mode: "normal"` |
| `--verbose` | switch | off | Show detailed parser logs on stderr |
| `-o`, `--output` | `FILE` | stdout | Write the JSON document to a file |
| `--mappings` | `FILE` | none | Load `.usmap` type mappings |
| `--game` | `NAME` | none | Enable game-specific property readers |
| `--strict` | switch | off | Disable tolerant mode (`tolerant = not args.strict`) |

There is **no** `--depth`, `--limit`, `--max-bytes`, `--view`, `--batch`,
`--list-package-files` or format switch. Parse depth is a Python-side input of
`parse_package_document(...)`; the CLI's one path is fixed at `decode`.

`--mappings` is loaded through `TypeMappingsProvider.from_file(...)` inside the
legacy reader. Unversioned property support driven by mappings is **partial**:
an unversioned export with no mappings is returned as an opaque block rather
than decoded field-by-field. There is no `SchemaProvider` in `src/` at all —
not even an interface; the name has zero matches.

### Logging controls

Each parse invocation attempts to write a DEBUG log under `temp/` in the
current working directory, named `uasset_read-{run_id}.log` with a 12-digit
hex run ID. Logs are uncapped and are neither rotated nor deleted. Passing
`--verbose` also sends detailed logs to stderr. Library calls expose structured
diagnostics without configuring process-global logging.

## Retired / Removed Flags

Older wiki revisions document flags that no longer exist. The v4 CLI does **not**
carry a custom rejection message for them — argparse reports
`unrecognized arguments: <flag>` and exits **3**:

- `--legacy-json`, `--markdown`, `--list-formats`, `--diff` (v1 pipeline flags)
- `--batch`, `--batch-format` (batch was live in the v2-era CLI; **retired by
  the 2026-09-28 v4 output amendment**)
- `--depth`, `--limit`, `--max-bytes` (v2/v3 output surfaces, retired at the
  v4 freeze)
- `--list-package-files`, `--include-parent-assets`, `--asset-root` (Gate G /
  v4)
- `--clean-logs`, `--log-dir`, `--log-keep-latest`, `--log-max-total-mb`,
  `--log-level`, `--log-cleanup`, `--no-log-cleanup`, `--log-max-bytes`,
  `--log-backup-count`, `--log-format` (Gate L / Phase A)
- `--tolerant` (removed in the 2026-09 cleanup; tolerant mode is simply *not*
  passing `--strict`)
- `--view`, `--json`, `--object(s)`, `--extract-payload`, `--full-parse`,
  `--schema`, `--hex-view`

`docs/designs/2026-08-31-v1-retirement-plan.md` §5 in the main repository keeps
the `--diff` capability as *deferred pending a product decision*, while Markdown,
Semantic 1.x JSON and the format registry are closed as `wontfix` forever.

## Exit Codes

Defined in `src/uasset_read/cli.py` as `EXIT_SUCCESS`, `EXIT_PARSE_ERROR`,
`EXIT_FILE_NOT_FOUND`, `EXIT_ARGUMENT_ERROR`. All rows below were reproduced
against `v0.6.3`:

| Code | Constant | Verified trigger |
|------|----------|------------------|
| `0` | `EXIT_SUCCESS` | Normal document output |
| `1` | `EXIT_PARSE_ERROR` | An exception escaped the parse/projection path (`Error: <sanitized message>` on stderr) |
| `2` | `EXIT_FILE_NOT_FOUND` | `Error: File not found: <arg>` / `Error: Not a file: <arg>` when the argument is a directory |
| `3` | `EXIT_ARGUMENT_ERROR` | Missing positional (`Error: file argument is required`), any unknown/retired flag (argparse usage error), a `ValueError` from projection, or a failed `--output` write |

**Important caveat (current behaviour).** Default tolerant mode converts most
structural failures into the document itself: parsing a 7-byte garbage file with
no flags still exits **0** and returns a valid envelope carrying
`{"severity": "error", "code": "PACKAGE_READ_FAILED", ...}` in `diagnostics[]`
with an empty `objects[]`. Treat "exit 1" as "an exception escaped", not as "the
parse failed". Always check `diagnostics[]` and `summary.object_count`.

Error messages on stderr are path-sanitized: absolute paths in exception text
are collapsed to their basename by `_sanitize_error_message()`; full detail goes
to the debug logger.

## Examples

All commands below were run from a checkout of the main repository, where
`tests/samples/` is tracked; the referenced files exist there.

```bash
# Normal mode to stdout (pretty-printed, indent=2)
python -m uasset_read tests/samples/Lyra_PM_Concrete.uasset

# Debug mode (evidence block) to a file (compact, sorted keys)
python -m uasset_read tests/samples/Lyra_PM_Concrete.uasset --debug -o out.json

# Non-tolerant mode
python -m uasset_read --strict tests/samples/Lyra_PM_Concrete.uasset

# With a .usmap mappings file for editor-unversioned fixtures
python -m uasset_read tests/samples/BP_UnversionedTest.uasset --mappings tests/samples/UnversionedTest.usmap
```

## Output

The single output is the v4 package document, specified in
[[06-Output/Output-Format|Output-Format]].

- Without `--output`: JSON goes to stdout with `indent=2`,
  `ensure_ascii=False` (stream reconfigured to UTF-8 with
  `errors="replace"` where the stream allows it).
- With `--output FILE`: `write_projected_document()` writes the same payload
  the API would return, serialized compact (`separators=(",", ":")`,
  `sort_keys=True`), and the single line `Output written to <path>` goes to
  stderr.

Verified minimal run:

```text
$ python -m uasset_read tests/samples/Lyra_PM_Concrete.uasset
{
  "format": "uasset_read.package",
  "format_version": "4.0",
  "mode": "normal",
  "source": {
    ...
}
```

There is no `--limit`/`--max-bytes` truncation: the document is always the full
package (one document per input package).

## Stream Conventions

- **stdout**: document JSON only.
- **stderr**: output-path confirmation, errors, argparse usage, and detailed
  parser logs when `--verbose` is set.

## Related

- [[06-Output/Output-Format|Output-Format]] — the document envelope and field contract
- [[06-Output/Projection|Projection]] — the projection layer behind `--debug`
- [[06-Output/Renderers|Renderers]] — **historical**: the removed renderer/Markdown pipeline
- [[02-Architecture/Pipeline|Pipeline]] — how a run flows through the readers
- [[07-Dev-Guide/Public-API|Public-API]] — the Python API these flags wrap
