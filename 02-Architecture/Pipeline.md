# Package-First Pipeline

> **Status: current architecture reference, refreshed 2026-10-29 at `dev-0.6.0@ecb61e88`.** Future direction is governed by `docs/designs/2026-08-26-package-first-uasset-parser-refactor.md` in the independent docs checkout.

```text
package and sidecars
  → layout-specific bounded readers
  → PackageDocument / ObjectRecord / property values
  → existing object-scoped handlers and Blueprint analysis
  → project_document
  → one full v4 package document in normal or debug mode
```

The complete package is the public boundary. All exports remain addressable; `bIsAsset` adds a role. Domain semantics do not replace the envelope. Library code returns structured diagnostics; the CLI owns process logging.

## Current entry locations

| Responsibility | Source |
| --- | --- |
| Package parse/cache/sidecars | `package.py` |
| Legacy package reader | `parsers/legacy_reader.py` |
| Byte sources/layout detection | `sources.py`, `layout.py` |
| Properties and domain handlers | `parsers/properties/`, `parsers/asset_types/` |
| Blueprint graph/instruction analysis | `serializers/`, `parsers/blueprint/`, `models/analysis.py` |
| Sole package-output envelope | `projection.py` |
| CLI/library agent consumers | `cli.py`, `agent_tools.py` |

Separate binary layouts and a unified model are architectural boundaries, not a claim that Zen full body decoding or every property family is supported. Container index code is distinct from a complete container-to-package product path. Check source, fixtures and status before claiming capability.

## Current development direction

Keep the parser pure Python and read-only. Improve existing Blueprint analysis and output with one evidence-backed gap at a time; preserve nodes/pins/link facts, identity and uncertainty. The rejected standalone report proposal adds no new layer or output format. New public fields require the canonical contract decision process.

The old page's historical migration sections are preserved at `docs/designs/archive/2026-10-29-wiki-pipeline-before-refresh.md`. They are not current execution gates.
