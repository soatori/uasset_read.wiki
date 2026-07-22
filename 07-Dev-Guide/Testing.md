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

## Coverage Requirements

- Core parsing modules ≥ 90%
- New code must not decrease coverage
- Parser changes require integration tests

**Related**: [Contributing](Contributing) · [Public-API](Public-API)
