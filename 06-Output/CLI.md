# CLI Interface

Provides parsing and multi-format output for `.uasset`/`.umap` files via `python run.py` or `python -m uasset_read`.

## Architecture

```
CLI (cli.py) → core.py (parse_single/parse_batch) → IR → Renderers → Output
```

## Basic Usage

```bash
python run.py file.uasset              # JSON output (default)
python run.py file.uasset --markdown   # Markdown + Mermaid
```

## Command-Line Arguments

### Output Format Flags (Mutually Exclusive)

| Flag | Format | Description |
|------|--------|-------------|
| `--json` | json | Structured JSON (default) |
| `--markdown` | markdown | Markdown + Mermaid flowcharts |

### Parse Control Flags

| Flag | Description |
|------|-------------|
| `--verbose` | Output additional detailed fields |
| `--function-graphs` | Include `function_graphs` in output |
| `--tolerant` | Tolerant mode (enabled by default) |
| `--strict` | Disable tolerant mode |
| `--export INDEX` | Output only the export at the specified index |
| `--schema` | Include field semantic annotations |
| `--full-parse` | Full parse (including blueprint decompilation) |
| `--hex-view` | Hex view debug mode |

### Resource Parsing Flags

| Flag | Description |
|------|-------------|
| `--asset-root DIR` | Root directory for parent `.uasset` files |
| `--include-parent-assets` | Parse and include parent Blueprint assets |
| `--mappings FILE` | Load `.usmap`/`.jmap` type mappings |
| `--game NAME` | Enable game-specific property readers |

### Batch Mode Flags

| Flag | Description |
|------|-------------|
| `--batch` | Enable batch mode |
| `--batch-dir DIR` | Batch output directory |

### Debug and Utility Flags

| Flag | Description |
|------|-------------|
| `--output FILE` | Write output to file |
| `--list-formats` | List available formats |
| `--list-package-files` | List discovered package files |
| `--log-level LEVEL` | Logging level |
| `--log-dir DIR` | Log directory |

## Exit Codes

| Code | Description |
|------|-------------|
| `0` | Success |
| `1` | Parse error |
| `2` | File not found |
| `3` | Argument error |

## Batch Mode

```bash
python run.py /path/to/assets/ --batch
python run.py /path/to/assets/ --batch --batch-dir /path/to/output/
```

Batch reports output to stderr:

```
Batch export complete: 10 files
  Success: 8
  Failed: 2
    - BP_Error.uasset: ParseError: ...
```

## Output Stream Conventions

- **stdout**: Data output only
- **stderr**: Error messages, status information, batch reports

**Related**: [Renderers](Renderers) · [IR](../02-Architecture/IR)
