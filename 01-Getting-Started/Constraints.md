# Constraints

## Core Constraints

| Constraint | Description |
|------------|-------------|
| **Uncooked assets only** | Cooked assets have their graph data stripped — only unbaked/editor-saved assets are supported |
| **Read-only** | Parsing only, no modification or writing of `.uasset` files |
| **Zero runtime dependencies** | No third-party packages added to `dependencies` (PAK optional deps in `optional-dependencies`) |
| **UE source required** | Format understanding must trace back to UE C++ source code; guessing binary formats is prohibited |
| **No pip install** | Direct script execution (`python run.py`); `pip install -e .` is prohibited |
| **Temporary files in `temp/`** | Scripts, intermediate output, debug logs, test artifacts go in `temp/` |
| **Minimal implementation** | Implement in the simplest way possible; avoid over-abstraction |

## v0.5.1+ Constraints

| Constraint | Description |
|------------|-------------|
| **Unified state model** | All output formats use `success | partial | failed` |
| **Export-level status validation** | `parse_status` must be an `ExportParseStatus` enum value |
| **UE-style loading lifecycle** | Execution order: `link() → preload(idx) × N → post_load()` |
| **Class serialization strategy** | Registered via `class_serialization_strategy.py`, no hardcoded class name checks |
| **Payload offset default** | Uses `SerialOffset/SerialSize` (aligns with UE LinkerLoad.cpp:4793) |
| **Opaque class marking** | `OPAQUE_CLASS_PAYLOAD` must set both instance and export `parse_status` |
| **No backward compatibility** | APIs may be freely refactored without maintaining legacy compatibility layers |
| **Dead code cleanup** | Remove dead code in the same commit; no deprecated markers or transition periods |

## Branch & Commit Rules

- `develop` — Daily development
- `master` — Release branch (only `src/`, CI, README, `CLAUDE.md`, `pytest.ini`, `run.py`, `tests/`)
- Commit format: `<type>: <description>` where type is `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `release`

**Related**: [Overview](Overview) · [Contributing](../07-Dev-Guide/Contributing)
