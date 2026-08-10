# Exceptions

## Exception Hierarchy

```
UAssetError (base)
├── VersionError        # Version-related issues
├── ParseError          # Parse failures
└── ErrorContext        # Exception with context
```

## Exception Classes

| Class | Description |
|-------|-------------|
| `UAssetError` | Base exception for all uasset_read errors |
| `VersionError` | Raised when version incompatibility is detected |
| `ParseError` | Raised when parsing fails (binary corruption, unexpected data) |
| `ErrorContext` | Wraps exceptions with additional context (file, offset, field) |

## Usage

```python
from uasset_read.exceptions import ParseError, ErrorContext

try:
    result = parse_single("file.uasset")
except ParseError as e:
    print(f"Parse failed: {e}")
except ErrorContext as e:
    print(f"Error in {e.context}: {e}")
```

## Tolerant Mode

In tolerant mode (default), parse errors are caught and recorded in `StatusInfo` rather than raising exceptions. Use `--strict` to disable tolerant mode.

## UFunction Failure Contracts (#77)

When UFunction script decoding fails, the parser preserves:

- `parse_status` — Set to appropriate `ExportParseStatus` enum value
- `failure_reason` — Human-readable description of the failure
- `diagnostics` — Bytecode-level diagnostic information

This ensures partial results are always available even when scripts cannot be fully decompiled.

**Related**: [Pipeline](../02-Architecture/Pipeline) · [Models](Models)
