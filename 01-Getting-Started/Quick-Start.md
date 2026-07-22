# Quick Start

## Installation

```bash
git clone https://github.com/soatori/uasset_read.git
cd uasset_read
```

Zero runtime dependencies, Python 3.10+.

## CLI Usage

```bash
# Basic parsing
python run.py file.uasset                      # JSON output (default)
python run.py file.uasset --markdown           # Markdown + Mermaid
python run.py file.uasset --output out.json    # Save to file

# Batch mode
python run.py /path/to/assets/ --batch
python run.py /path/to/assets/ --batch --batch-dir /path/to/output/

# Debug
python run.py file.uasset --verbose            # Debug logging
python run.py file.uasset --full-parse         # Full parse (including blueprint decompilation)
python run.py file.uasset --hex-view           # Hex view debugging

# Strictness
python run.py file.uasset --strict             # Stop on warnings
python run.py file.uasset --tolerant           # Continue on errors (default)

# Utility
python run.py --list-formats                   # List available formats
python run.py file1.uasset --diff file2.uasset # Compare two files
```

## Python API

### Recommended API

```python
from uasset_read import parse_single, parse_batch, diff_single, list_formats

# Parse a single file
output = parse_single("path/to/MyBlueprint.uasset", format="json")
print(output)  # JSON string

# Batch parse
result = parse_batch("path/to/assets/", format="json")
print(f"Success: {len(result.success)}, Failed: {len(result.failed)}")

# Compare two files
diff_output = diff_single("file1.uasset", "file2.uasset", format="json")
print(diff_output)

# View available formats
print(list_formats())  # ['json', 'markdown']
```

### Low-level API

```python
from uasset_read import parse_uasset
result = parse_uasset("path/to/MyBlueprint.uasset")
print(result.exports)      # Export list
print(result.blueprint)    # Blueprint data
print(result.graphs)       # Graph structure
```

## PAK Parsing

```python
from uasset_read import parse_package
from uasset_read.pak import PakFileReader

reader = PakFileReader("game.pak")
result = parse_package("Game/Content/MyAsset.uasset", provider=reader)
```

**Related**: [Overview](Overview) · [CLI](../06-Output/CLI) · [Public-API](../07-Dev-Guide/Public-API)
