# Contributing Guidelines

## Code Style

- **Python**: 3.10+, `match/case`, type annotations
- **Comments**: English
- **Error Messages**: English
- **Layout**: src layout (`src/uasset_read/`)

## Git Workflow

- **Development**: `develop` branch
- **Release**: `master` branch
- **Commit format**: `<type>: <description>` (feat, fix, refactor, test, docs, chore, release)

## Dependency Rules

- **Runtime**: Zero dependencies
- **PAK**: `lz4`, `zstandard` (optional)
- **Prohibited**: Third-party packages in main `dependencies`

## Development Commands

```bash
python -m pytest tests/ -v                    # All tests
python -m pytest tests/ -v --cov=uasset_read  # With coverage
python -m pytest tests/ -v -m integration     # Integration tests
```

## CodeGraph Usage

| Question | Tool |
|----------|------|
| "Where is X defined?" | `codegraph_search` |
| "Who calls Y?" | `codegraph_callers` |
| "How does X reach Y?" | `codegraph_trace` |
| "What would break?" | `codegraph_impact` |

**Related**: [Testing](Testing) · [Constraints](../01-Getting-Started/Constraints)
