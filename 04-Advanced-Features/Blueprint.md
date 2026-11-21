# Blueprint Parsing

> **Status: current structure reference for the v0.6.4 candidate. Coverage varies by asset.**

## Current pipeline

Blueprint-family objects are handled by `parsers/asset_types/handlers_impl.py`. Typed graph facts live in `models/analysis.py` and `parsers/blueprint/graph.py`; binary graph readers live under `serializers/`. Bytecode and correlation are attached through the existing package pipeline.

```python
from uasset_read import parse_package_document, project_document

document = parse_package_document("tests/samples/Helm_BP.uasset")
package = project_document(document)
```

## Object-scoped semantics

`project_semantic_blueprint` in `parsers/blueprint/correlation.py` is the source for the current field set. Important groups include `declaration`, `variable_definitions`, `function_declarations`, `entrypoints`, `graphs`, `functions`, `calls`, `variable_accesses`, `components`, `control_flow`, `external_refs`, and `diagnostics`. Availability depends on the object and sample; an empty field does not establish complete support.

`functions` contains parsed instruction/CFG and static-analysis facts. `graphs` retains editor nodes/pins/link records. They have distinct provenance and are not assumed to map one-to-one. Function names alone do not prove native C++ identity.

For translation, start with declarations, Pin types and defaults, then inspect
the owning function's instructions and CFG. Use `targets_known`, function
diagnostics and object coverage before deriving behavior. Unresolved CFG jump
diagnostics or an undetermined member C++ type downgrade Blueprint semantic
coverage to `partial`. The [[07-Dev-Guide/Public-API|Public API guide]] has
the stable identity and mapping examples.

## Target direction

The canonical design's 2026-10-29 revision calls for the smallest evidence-backed improvements to identity, parameter sources and execution/data relationships within this existing pipeline. Preserve original graph facts and explicit uncertainty. There is no separate logic-report tool or output format, and C++/Verse generation is outside this work.

For graph details see [[04-Advanced-Features/Graph|Graph]], for bytecode see [[04-Advanced-Features/Kismet|Kismet]]. The old page is preserved at `docs/designs/archive/2026-10-29-wiki-blueprint-before-refresh.md`; its former field names and target table are historical.
