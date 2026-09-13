# Quick Start

> **Status: current (`0.6.0-dev`, PackageDocument v2).** Every command and code
> block on this page was run against the repository's own sample assets. If a
> flag is not listed here or in [[06-Output/CLI|CLI]], it does not exist.

## Installation

```bash
git clone https://github.com/soatori/uasset_read.git
cd uasset_read
pip install -e .
```

- Requires **Python 3.10+** (`requires-python = ">=3.10"` in `pyproject.toml`).
- **Zero runtime dependencies.** The distribution name is `uasset-read`; the
  import name is `uasset_read`.
- Optional compression extra, used only when a `.usmap` mapping file is Brotli
  or Zstandard compressed:

  ```bash
  pip install -e ".[compression]"    # installs brotli + zstandard
  ```

  Without it, loading a compressed mapping raises `ParseError` with the message
  `Usmap Brotli compression requires the brotli package`.

The project uses a **src layout**. If you do not want to install it, prefix
commands with `PYTHONPATH=src` (the examples below were run that way); `pytest`
needs no prefix because `pytest.ini` already sets `pythonpath = src`.

There is **no `run.py`** in this repository. The CLI entry point is
`python -m uasset_read`.

## CLI Usage

```bash
# Confirm the install
python -m uasset_read --version          # -> uasset_read 0.6.0-dev

# Parse to stdout (default: depth=asset, view=semantic)
python -m uasset_read tests/samples/BP_CombatCharacter.uasset

# Save to a file instead of stdout
python -m uasset_read tests/samples/BP_CombatCharacter.uasset --output out.json

# Choose how deep to parse
python -m uasset_read tests/samples/BP_CombatCharacter.uasset --depth package
python -m uasset_read tests/samples/BP_CombatCharacter.uasset --depth object
python -m uasset_read tests/samples/BP_CombatCharacter.uasset --depth asset
python -m uasset_read tests/samples/BP_CombatCharacter.uasset --depth decode

# Cap the response
python -m uasset_read tests/samples/BP_CombatCharacter.uasset --depth object --limit 5
python -m uasset_read tests/samples/BP_CombatCharacter.uasset --max-bytes 20000

# Strictness (tolerant mode is the default; there is no --tolerant flag)
python -m uasset_read tests/samples/BP_CombatCharacter.uasset --strict

# List the package files discovered for an asset
python -m uasset_read tests/samples/BP_CombatCharacter.uasset --list-package-files

# Batch-parse every .uasset under a directory (uasset_read.batch report; --batch-format jsonl|json)
python -m uasset_read --batch tests/samples
```

A default run emits one `uasset_read.package` document. For the sample above:

```json
{
  "format": "uasset_read.package",
  "format_version": "2.0",
  "view": "semantic",
  "depth": "asset",
  "package": { "name": "/Game/Variant_Combat/Blueprints/BP_CombatCharacter", "layout": "legacy" },
  "objects": ["... 440 entries, every export preserved ..."]
}
```

The pagination and byte-budget flags report what they dropped, which is the
honest way to read large packages:

```text
--depth object --limit 5   -> objects: 5   truncation: {"total": 440, "offset": 0, "returned": 5, "truncated": 1}
--max-bytes 20000          -> objects: 9   truncation: {"reason": "max_bytes", "budget": 20000, "actual": 16202, "objects_dropped": 431}
```

### Flags that do not exist

These are **not** CLI options; the parser will reject them. Do not copy them
from older documentation or from third-party uasset tools:

`--view`, `--object`, `--objects`, `--extract-payload`, `--hex-view`,
`--full-parse`, `--json`, `--verbose`, `--export`, `--schema`,
`--keep-latest`, `--max-total-bytes`, `--log-keep-latest`,
`--log-max-total-mb`, and `--clean-logs`. File logging and cleanup were retired
2026-09-10 (Gate L).
View selection (`semantic` / `raw` / `debug`) and per-object selection exist
only in the Python API, not in the CLI.

### Retired v1 flags

`--legacy-json`, `--markdown`, `--list-formats` and `--diff` were
removed with the v1 pipeline. They are rejected rather than silently ignored:

```text
$ python -m uasset_read tests/samples/BP_CombatCharacter.uasset --legacy-json
uasset_read: error: --legacy-json was removed together with the v1 pipeline; the v2 document output (--depth) is the only parse path
```

The CLI exits with status `2` on this, and also when the input file is missing
(`Error: File not found: <path>`).

## Python API

`parse_package_document` is the public entry point.
`uasset_read.__all__` is exactly `['__version__',
'parse_package_document', 'ParseError', 'FArchive']` — nothing else is public.

```python
from uasset_read import parse_package_document

doc = parse_package_document("tests/samples/BP_CombatCharacter.uasset")

print(doc.package.name)      # /Game/Variant_Combat/Blueprints/BP_CombatCharacter
print(doc.package.layout)    # legacy
print(len(doc.objects))      # 440 — every export is preserved
print(doc.summary.object_count)
print(doc.depth)             # asset

print(len(doc.diagnostics))   # structured diagnostics, not just exit codes
```

`PackageDocument` is a data model: it has **no `to_dict()` method**. To get the
JSON shape the CLI writes, project it:

```python
from uasset_read.projection import project_document

d = project_document(doc, view="semantic", depth="asset")
print(d["format"])        # uasset_read.package
print(len(d["objects"]))  # 440
```

`project_document` is where the CLI-only concepts become available to Python:
`view` (`semantic` / `raw` / `debug`), `sections`, `offset`, `limit`,
`max_bytes`, plus `roles` / `classes` / `fields` filters.

Only `file_path` is positional; everything else is keyword-only:
`tolerant=True`, `mappings_path=None`, `game=None`, `depth="asset"`
(`package` / `object` / `asset` / `decode`), `object_ids=None`.

Full blueprint decoding is opt-in via `depth="decode"`, and `object_ids` narrows
the expensive work to the objects you actually care about. Object ids use the
`export:<index>` form:

```python
doc = parse_package_document(
    "tests/samples/BP_CombatCharacter.uasset",
    depth="decode",
    object_ids=["export:1"],
)
bp = next(o for o in doc.objects if o.id == "export:1")

print(len(bp.semantic["variables"]))        # 29
print(bp.semantic["variables"][0]["type"])  # {'pin_category': 'real', 'pin_subcategory': 'double'}

fns = bp.semantic["functions"]
print(len(fns), fns[0]["function_name"], fns[0]["bytecode_status"])  # 3 Aim parsed

print([c.feature for c in bp.coverage])
# includes 'blueprint.variables' and 'blueprint.kismet'
```

Note the shape of a decoded variable: `VarType` is decoded into
`FEdGraphPinType` and appears as `semantic.variables[].type`, with keys such as
`pin_category` / `pin_subcategory`. There is no literal `VarType` key in the
output.

### Handling failure

Recoverable problems are **diagnostics, not exceptions**. A file that exists but
is not a valid package still returns a document:

```python
from pathlib import Path

Path("temp_bad.bin").write_bytes(b"not a uasset")
doc = parse_package_document("temp_bad.bin")
print([(d.code, d.severity) for d in doc.diagnostics])
# [('PACKAGE_READ_FAILED', 'error')]
```

A path that does not exist raises `FileNotFoundError` (not `ParseError`).
`ParseError` surfaces from other boundaries, for example a compressed `.usmap`
file when the optional `compression` extra is absent.

## What this library does not do yet

Everything below is **target**, not current — see [[01-Getting-Started/Constraints|Constraints]]:

- No `.pak` package reader and no Zen package body reader. IoStore `.utoc`
  directory indexes can be inspected via `iostore.read_toc`; `.ucas` chunk
  extract is target. Only loose `legacy`-layout packages are fully read today.
- Payload extraction is cooked-sidecar only: `extract_payload` reads
  `.uexp`/`.ubulk` when an export index resolves; otherwise it returns
  `code="PAYLOAD_EXTRACTION_DEFERRED"` with `available_ids=[]`.
- No C++ skeleton generation (`cpp_gen/` does not exist) and no parent-asset
  resolution.
- Unversioned property support is partial and mapping-driven only.

## Related

[[01-Getting-Started/Overview|Overview]] · [[01-Getting-Started/Constraints|Constraints]] · [[06-Output/CLI|CLI]] · [[06-Output/Output-Format|Output-Format]] · [[07-Dev-Guide/Public-API|Public-API]]
