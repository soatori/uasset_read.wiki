# Quick Start

> **Status: current (`0.6.0-dev`, package document `format_version: "4.0"`).**
> Every command and code block on this page was run against the repository's own
> sample assets. If a flag is not listed here or in [[06-Output/CLI|CLI]], it
> does not exist.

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

# Parse one package to stdout (normal mode, always full decode)
python -m uasset_read tests/samples/BP_CombatCharacter.uasset

# Save to a file instead of stdout (compact JSON, sorted keys)
python -m uasset_read tests/samples/BP_CombatCharacter.uasset --output out.json

# Debug mode: normal + evidence block
python -m uasset_read tests/samples/BP_CombatCharacter.uasset --debug

# Strictness (tolerant mode is the default; there is no --tolerant flag)
python -m uasset_read tests/samples/BP_CombatCharacter.uasset --strict

# Mapping-driven unversioned fixtures
python -m uasset_read tests/samples/BP_UnversionedTest.uasset --mappings path/to/types.usmap
```

A default run emits one `uasset_read.package` document (`format_version: "4.0"`,
`mode: "normal"` — no `view`/`depth` keys). For the sample above:

```json
{
  "format": "uasset_read.package",
  "format_version": "4.0",
  "mode": "normal",
  "package": { "name": "/Game/Variant_Combat/Blueprints/BP_CombatCharacter", "layout": "legacy" },
  "objects": ["... 440 entries, every export preserved ..."]
}
```

There is no pagination or byte budget: the document is always the full package
(one document per input package).

### Flags that do not exist

These are **not** CLI options; the parser will reject them (argparse
`unrecognized arguments`, exit 3). Do not copy them from older documentation or
from third-party uasset tools:

`--view`, `--object`, `--objects`, `--extract-payload`, `--hex-view`,
`--full-parse`, `--json`, `--verbose`, `--export`, `--schema`,
`--depth`, `--limit`, `--max-bytes`, `--batch`, `--batch-format`,
`--list-package-files`,
`--keep-latest`, `--max-total-bytes`, `--log-keep-latest`,
`--log-max-total-mb`, and `--clean-logs`. File logging and cleanup were retired
2026-09-10 (Gate L).
View selection, depth selection, pagination and per-object selection do not
exist as output surfaces at all (v4); parse depth and `object_ids` are Python
API inputs to `parse_package_document`.

### Retired v1 flags

`--legacy-json`, `--markdown`, `--list-formats` and `--diff` were removed with
the v1 pipeline. They are rejected rather than silently ignored — but since the
v4 CLI carries no custom rejection text, argparse reports them as unknown:

```text
$ python -m uasset_read tests/samples/BP_CombatCharacter.uasset --legacy-json
usage: uasset_read [-h] [--version] [--debug] [-o FILE] [--mappings FILE]
                   [--game NAME] [--strict]
                   [file]
uasset_read: error: unrecognized arguments: --legacy-json
```

The CLI exits with status `3` on this. Missing input files exit `2`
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
print(doc.depth)             # decode (the default)

print(len(doc.diagnostics))   # structured diagnostics, not just exit codes
```

`PackageDocument` is a data model: it has **no `to_dict()` method**. To get the
JSON shape the CLI writes, project it:

```python
from uasset_read.projection import project_document

d = project_document(doc)                 # mode="normal"
print(d["format"], d["format_version"], d["mode"])  # uasset_read.package 4.0 normal
print(len(d["objects"]))                  # 440

project_document(doc, mode="debug")       # adds the evidence block
```

`project_document(document, *, mode=...)` is the sole envelope producer; there
are no `view` / `sections` / `offset` / `limit` / `max_bytes` parameters.

Only `file_path` is positional; everything else is keyword-only:
`tolerant=True`, `mappings_path=None`, `game=None`, `depth="decode"`
(`package` / `object` / `asset` / `decode`), `object_ids=None`.

Full blueprint decoding happens at the default `depth="decode"`; `object_ids`
narrows the expensive work to the objects you actually care about. Object ids
use the `export:<index>` form:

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
- No C++ skeleton generation (`cpp_gen/` does not exist; typed C++ projection
  was retired by the v4 amendment) and no parent-asset resolution (retired,
  Gate G).
- Unversioned property support is partial and mapping-driven only.

## Related

[[01-Getting-Started/Overview|Overview]] · [[01-Getting-Started/Constraints|Constraints]] · [[06-Output/CLI|CLI]] · [[06-Output/Output-Format|Output-Format]] · [[07-Dev-Guide/Public-API|Public-API]]
