# Blueprint Parsing

> **Status: current, but there is no `blueprint/` module.** Blueprint decoding
> lives in the package-first layer: `parsers/asset_types/handlers_impl.py`
> (`BlueprintFamilyHandler`), `serializers/blueprint_graph.py` and
> `parsers/legacy_reader.py`. The module path
> `blueprint/` and its documented functions were removed with the v1 pipeline;
> they are **historical**.

Names below appeared on this page and have **zero occurrences in `src/`**, so
they must not be used as imports: `extract_blueprint_variables`,
`extract_blueprint_metadata`, `parse_component_transform`,
`extract_component_transforms`, `BlueprintVariable`, `BlueprintMetadata`.

## How blueprint assets are handled today (current)

Two handler registrations cover the family
(`src/uasset_read/parsers/asset_types/handlers_impl.py`):

| Registered classes | feature / role | Coverage prefix |
| --- | --- | --- |
| `Blueprint`, `BlueprintGeneratedClass` | `blueprint` | `blueprint.*` |
| `AnimBlueprint`, `AnimBlueprintGeneratedClass` | `anim_blueprint` | `anim_blueprint.*` |

Both are instances of `BlueprintFamilyHandler`. Detail depends on `depth`
(`package` → `object` → `asset` → `decode`); the semantic block below is
produced at decode depth.

```python
from uasset_read import parse_package_document

doc = parse_package_document("BP_CombatCharacter.uasset", depth="decode")
```

```
python -m uasset_read BP_CombatCharacter.uasset
```

## `semantic` output

| Key | Content | Verified source |
| --- | --- | --- |
| `name`, `kind` | the blueprint's own name and the handler classification (e.g. `"blueprint"`) | `handlers_impl.py` |
| `blueprint_type` | the export's class name as classified by the handler | `handlers_impl.py` |
| `declaration` | `parent_class`, `interfaces`, and declared `functions[{id, name}]` | `_extract_declaration` |
| `variables` | `UBlueprint.NewVariables` (`FBPVariableDescription`), each `{name, guid, type}` with **`VarType` decoded from `FEdGraphPinType`** into `type.pin_category` / `type.pin_subcategory` | `_extract_variables` |
| `components` | SCS components as `{id, name, type, parent}` | `_extract_components` |
| `graphs` | flattened graph / node / pin structure | `serializers/blueprint_graph.py` — see [[04-Advanced-Features/Graph|Graph]] |
| `truncated_graphs` | `true` when any graph hit a node or pin cap | `handlers_impl.py` |
| `state_machines` | AnimBlueprint family only (`_kind == "anim_blueprint"`) | `handlers_impl.py` |
| `functions` | Kismet function logic: `function_name`, `signature`, `bytecode_status`, K0 expression summary (`expression_count`, `expression_types`, `expressions_truncated`), plus full `expressions` at `depth=decode` | `kismet/decompile_bridge.py` — see [[04-Advanced-Features/Kismet|Kismet]] |

**`VarType` typing and Kismet decompilation are implemented**, not planned.
They are exercised by the sample contracts in `tests/test_samples.py` in the main repository.
Do not move them onto any "not migrated" list.

Verified output from the tracked fixture at `depth="decode"`, which is what the
row above means in practice — `BP_CombatCharacter.uasset` yields 29 variables,
e.g.:

```json
{"name": "Max HP", "guid": "93fb6715470c3fe8213691a7745d6b81",
 "type": {"pin_category": "real", "pin_subcategory": "double"}}
```

Graph `kind` is finalised from data, not guessed: graphs listed in
`FunctionGraphs` become `"function"`, graphs whose name contains `"State"`
become `"state_machine"`, otherwise `"unknown"`
(`_finalize_graph_kinds`).

### Two `functions` keys, deliberately different

- `semantic.declaration.functions` — declared functions, `{id, name}` only.
- `semantic.functions` — decompiled Kismet bodies for the same asset.

## Variable extraction: one path, not two

This page previously claimed a "fallback path" that infers variable types by
iterating properties. That is **not** what the code does:
`_extract_variables` reads the `NewVariables` property and returns an empty list
when it is absent or malformed. There is no type-inference fallback in v2.

Consequence: an asset without `NewVariables` (typically cooked, or a
non-`UBlueprint` export) yields `variables: []` rather than guessed types.

## Components

Current component records carry `id`, `name`, `type` and `parent` — that is the
whole set. **No transform data is extracted**: `parse_component_transform` and
`extract_component_transforms` do not exist, and no component position/rotation
output is produced today.

## Not implemented (target)

| Capability | Status |
| --- | --- |
| C++ skeleton generation (pseudocode body generation retired 2026-09-10) | target — see [CPP-Generator](CPP-Generator) |
| Parent-asset resolution (loading the parent blueprint's package) | **retired** 2026-09-10 (Gate G; D1 §7) — no cross-package parent load |
| Macro / execution-graph expansion | target — see [[04-Advanced-Features/Graph|Graph]] |
| Unversioned property schemas (`SchemaProvider`) | target — no such name exists in `src/`; only a partial mapping-driven `.usmap` path in `parsers/property_parser.py` |
| Zen-layout packages | target — no Zen reader; all 54 tracked samples are legacy layout |

## Data models that are current

The serialization-side graph models still exist, in
`src/uasset_read/models/core.py`: `FEdGraphPinType`, `UEdGraphPin`,
`UEdGraphNode`, `UEdGraph`, `FMemberReference`. These are direct UE binary
mappings consumed by `serializers/blueprint_graph.py`; they are not a presentation layer.

## Related

[[04-Advanced-Features/Graph|Graph]] · [[04-Advanced-Features/Kismet|Kismet]] · [CPP-Generator](CPP-Generator) · [[02-Architecture/Pipeline|Pipeline]]
