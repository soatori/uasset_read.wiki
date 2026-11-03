# Public API Reference

> **Status: current API entry, refreshed 2026-10-29 against `dev-0.6.0@ecb61e88`.** Check `src/uasset_read/__init__.py::__all__` for the current exported set. The canonical target is in the independent docs checkout at `docs/designs/2026-08-26-package-first-uasset-parser-refactor.md`.

## Package-document entry points

```python
from uasset_read import parse_package_document, project_document, write_projected_document

document = parse_package_document("tests/samples/Helm_BP.uasset")
normal = project_document(document, mode="normal")
debug = project_document(document, mode="debug")
```

At the refresh baseline the exported names are `__version__`, `parse_package_document`, `FORMAT_VERSION`, `project_document`, `write_projected_document`, `ParseError`, and `FArchive`. Internal reader and analysis symbols have no public stability promise.

`parse_package_document(file_path, *, tolerant=True, mappings_path=None, game=None, depth="decode", object_ids=None)` returns the typed package document. Low-level depth/object selection is for parsing and analysis; it is not a public output view. The v4 projector requires a complete decode document.

`project_document(document, *, mode="normal")` is the sole envelope producer. `write_projected_document(document, output_path, *, mode="normal")` writes the corresponding package output. Current output is one full document per package, modes normal/debug, schema `tests/package_document_v4.schema.json`.

## CLI and agent consumers

Use `python -m uasset_read file.uasset` for CLI output; inspect current help for supported options. `src/uasset_read/agent_tools.py` exposes the library tools `inspect_package(file_path, *, mode="normal")` and separate `extract_payload`; their capability/error boundaries come from source and real samples. These tools do not provide a repository MCP server.

## Development boundary

The current direction improves existing analysis and package output. It adds no separate report format or AI dependency. Necessary public changes follow the canonical contract process; no new fields are implemented by this Wiki update.

The pre-refresh page is historical and preserved at `docs/designs/archive/2026-10-29-wiki-public-api-before-refresh.md` in the independent docs checkout. Do not copy its old export list or obsolete API examples.
