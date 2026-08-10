# Object Linker

`link/` implements FLinkerLoad-style two-phase object graph reconstruction.

## Core API

```python
PackageLinker(archive, summary, name_map, import_map, export_map, version_container)
```

## Two-Phase Loading

```
link() → Phase 1: create instances, build outer tree
preload(index) → Phase 2: parse properties (deferred)
post_load() → Stage 4: resolve references
```

## UObjectInstance

| Field | Type | Description |
|-------|------|-------------|
| `package_index` | int | +export, -import, 0=null |
| `object_name` | str | Object name |
| `object_class` | str | Class name |
| `outer_index` | PackageIndex | Outer object |
| `super_object` | UObjectInstance | Parent class |
| `template_object` | UObjectInstance | CDO reference |
| `dependencies` | List[UObjectInstance] | Dependency list |

## Linker Diagnostics

The linker collects diagnostics during parsing:

- `diagnostics` — List of diagnostic entries
- `_diagnostics` — BoundedEventBuffer for truncation tracking
- `diagnostics_dropped_count` — Aggregated truncation count

These are merged into `ParseResult.diagnostics` via `_cleanup_archive_diagnostics()`.

**Related**: [Pipeline](../02-Architecture/Pipeline) · [Serializers](../03-Core-Modules/Serializers)
