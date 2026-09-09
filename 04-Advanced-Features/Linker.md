# Object Linker

> **Status: historical module, superseded by v2 relations.** The `link/`
> package described on this page has been removed from `src/`. `PackageLinker`,
> `UObjectInstance`, `ParseResult` and `_cleanup_archive_diagnostics` have **zero
> occurrences in `src/`** and must not be used as imports or as a description of
> current behaviour.

The v1 design reconstructed an FLinkerLoad-style object graph in phases
(`link()` → `preload()` → `post_load()`), creating live instance objects with
`super_object` / `template_object` / `dependencies` links. **Nothing like that
runs today**: v2 does not instantiate objects, resolve a class default object at
runtime, or run a `post_load` fix-up pass.

## What v2 does instead (current)

Object references are recorded as *data* on each object and as explicit edges in
a document-level relation table.

Per-object reference fields on `ObjectRecord`
(`src/uasset_read/models/object_model.py`): `class_ref`, `outer_ref`, `super_ref`,
`template_ref`, each an `ObjectRef` carrying a single `index` field.

Table-level edges live in `PackageDocument.relations`. Each `Relation` carries
`kind`, `from`, `to` and an optional `target_path`, and the JSON-schema enum
allows nine kinds:

```
outer_of, class_of, generated_class_of, default_object_of,
template_of, super_of, depends_on, preload_of, references
```

Of those, **eight are actually emitted** by the legacy reader
(`src/uasset_read/parsers/legacy_reader.py`): `outer_of`, `class_of`,
`template_of`, `super_of`, `default_object_of`, `generated_class_of`,
`depends_on`, `preload_of`. `references` is reserved in the contract and is not
produced by any reader today.

`PackageDocument.dependencies` is the import-table view: entries carry `index`,
`class`, `object_name` and `package_name`.

Because references are stored rather than resolved, consumers walk
`relations` / `*_ref` to answer "what points at what". Cross-package parent-asset
resolution was retired 2026-09-10 (Gate G; D1 §7); there is no
`parent_resolver.py`.
## Bundle discovery (current)

Sidecar discovery is what the old linker's file-level work grew into, and it
lives in `src/uasset_read/package.py`:

```python
class FileSystemPackageProvider: ...          # package.py:183

def open_package_bundle(path: str, tolerant: bool = False) -> PackageBundle:
    ...                                      # package.py:238
```

(`FileSystemPackageProvider.open_package_bundle` — `package.py:203` — keeps a
`budget=` parameter; the module-level function does not.)

The CLI surfaces this as `--list-package-files` ("List discovered package
files"), and `source` in the projected document records what was opened — note
that `SourceInfo.kind` only ever reports `loose` today, since `pak`, `iostore`
and `memory` are reserved values without a reader behind them.

## Diagnostics API (current)

This part of the page was accurate in shape but wrong in names. The archive
exposes structured diagnostics directly (`src/uasset_read/archive.py`):

| Member | Location |
| --- | --- |
| `get_structured_diagnostics() -> list[StructuredDiagnostic]` | `archive.py:283` |

`OffsetRangeDiagnostic`, `get_diagnostics()`, `diagnostics_dropped_count` and
`BoundedEventBuffer` (with the whole `bounded_events.py` module) were deleted
in the 2026-09 cleanup and no longer exist. There is **no**
`_cleanup_archive_diagnostics()` merge step; collection and per-object
attribution happen in the reader, and the outcome is a
`PackageDocument.diagnostics` list of `Diagnostic` entries
(`severity`, `code`, `message`, `stage`, plus optional `object_id`,
`offset`, `size`, `effect`, and `recoverable`).

## Related

[[02-Architecture/Pipeline|Pipeline]] · [[02-Architecture/IR|IR]] · [[03-Core-Modules/Serializers|Serializers]] · [[04-Advanced-Features/Graph|Graph]]
