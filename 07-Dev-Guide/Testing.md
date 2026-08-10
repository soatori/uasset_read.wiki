# Testing Guide

## Running Tests

```bash
python -m pytest tests/ -v                    # Unit tests
python -m pytest tests/ -v -m integration     # Integration tests
python -m pytest tests/ -v --cov=uasset_read  # Coverage
python -m pytest tests/ -v -m "not slow"      # Skip slow tests
```

## pytest Markers

| Marker | Description |
|--------|-------------|
| `integration` | Requires real asset files |
| `quality` | Quality assurance |
| `regression` | Regression tests |
| `slow` | Long-running |

## Test Structure

- **`tests/`** — 5 benchmark test files + `tests/samples/` directory
- **`tests/samples/`** — `.uasset` sample files only (no Python code)
- **`tests/temp/`** — Experimental, temporary, and issue-specific tests (not collected by CI)
- **`temp/`** — Non-test artifacts relocated from `tests/temp/` (#515)

## Coverage Requirements

- Core parsing modules ≥ 90%
- New code must not decrease coverage
- Parser changes require integration tests

## Issue-Specific Tests

Tests for specific issues (#77, #515, #521, #522, etc.) go in `tests/temp/` with naming convention:

```
tests/temp/test_issue_{number}_{description}.py
```

**Related**: [Contributing](Contributing) · [Public-API](Public-API)
