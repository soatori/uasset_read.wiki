# Graph Analysis

> **Status: current at `depth="decode"`, but there is no `graph/` module.**
> Graph reading lives in `src/uasset_read/v2/blueprint_graph.py`, built on the
> binary readers in `src/uasset_read/serializers/`. The module path `graph/` and
> every function it documented are **historical** (removed with the v1
> pipeline).

Zero occurrences in `src/`, so these must never appear as imports on this page:
`extract_blueprint_graphs`, `build_execution_flow_entries`, `build_data_flows`,
`build_connections_map`, `build_execution_chains`, `_resolve_knot_chain`. There
is also **no `models/ir.py`** and no `GraphIR`, `NodeIR` or `PinIR` class — those
were v1 presentation models.

## Current API (internal)

```python
# src/uasset_read/v2/blueprint_graph.py
def read_blueprint_graphs(
    archive: FArchive,
    summary: PackageFileSummary,
    name_map: list[str],
    import_map: list[Any],
    export_map: list[ObjectExport],
    *,
    max_graphs: int = MAX_GRAPHS_PER_PACKAGE,   # 512
) -> list[dict[str, Any]]: ...

def resolve_pin_links(graphs: list[dict[str, Any]]) -> None: ...
```

`read_blueprint_graphs` runs `read_ue_graph` (`serializers/graph.py:80`, with
`read_ue_graph_node` and `read_ue_graph_pin` alongside) once per graph export
and converts each `UEdGraph` tree to plain dicts. It never raises on a bad
graph: a failed export becomes an error-graph record
(`_error_graph(export_idx, class_name, reason)`).

A "graph export" is selected narrowly by class name suffix —
`_is_graph_class` returns `class_name.endswith("Graph")`.

## Output shape

Per graph (`_graph_to_dict`):

| Key | Meaning |
| --- | --- |
| `id` | `export:<n>` of the graph export |
| `name` | `graph_name` |
| `graph_class` | the export's class name |
| `kind` | `function` \| `state_machine` \| `unknown` — finalised by `BlueprintFamilyHandler._finalize_graph_kinds` (listed in `FunctionGraphs` → `function`; name contains `State` → `state_machine`; else `unknown`) |
| `nodes` | flat node list (see below) |
| `node_count`, `pin_count`, `edge_count` | counts; `edge_count` is set by `resolve_pin_links` |
| `truncated` | `{"nodes": bool, "pins": bool}` |
| `unresolved_links` | links whose target pin GUID was absent (cross-package or clipped pin); counted, never silently dropped |

Per node: `id` (`export:<n>` when the node carries an export index, else `""`),
`type` (node class name), `name` (owning graph name), `position` `{x, y}`,
`pins`. Per pin: `id`, `name`, `direction` (`input` \| `output` \| `unknown`,
mapped from `EEdGraphPinDirection` 0/1 by `_pin_direction`), `category` (from
`pin_type.pin_category`), `linked`.

**Subgraphs are flattened**: UE subgraphs are a visual-organisation concept, so
their nodes are appended into the parent graph's `nodes` list rather than nested.

## Pin link resolution

`resolve_pin_links` builds one package-wide index of pin GUID →
`(node id, pin id)`, rewrites each `_pin_links` record into `(to_node, to_pin)`
links, counts misses in `unresolved_links`, sets `edge_count`, and then
**consumes and deletes `_pin_links`**. The reader pass turns that counter into a
diagnostic rather than a silent loss.

## Bounds

| Constant | Value |
| --- | --- |
| `MAX_GRAPHS_PER_PACKAGE` | 512 |
| `MAX_NODES_PER_GRAPH_OUTPUT` | 512 |
| `MAX_PINS_PER_NODE_OUTPUT` | 64 |

Hitting a cap flips `truncated.nodes` / `truncated.pins`, and
`BlueprintFamilyHandler` aggregates that into `semantic.truncated_graphs`.

## Not implemented

| Capability | Status | Evidence |
| --- | --- | --- |
| **Macro / execution-graph expansion** | target | The node is only *recognised*, never expanded: `K2Node_MacroInstance` is listed in `constants.py:167`, normalised to `"macro_instance"` by the map at `constants.py:227`, and read by a raw-property-copy handler at `serializers/graph_node.py:389`. There is **no** `build_execution_flows` and **no** `stopped_at` anywhere in `src/`. |
| Data-flow (`build_data_flows`) and connection-map construction | historical — removed with v1 `graph/` | zero occurrences |
| Cycle detection (DFS three-colour marking) | historical | no equivalent in `v2/blueprint_graph.py` |
| Knot penetration (`_resolve_knot_chain`, max depth 20) | historical | zero occurrences |
| `PKG_Cooked` early-out for graph data | historical | `PKG_Cooked` exists in `constants.py` but is **not** referenced by `v2/blueprint_graph.py` |
| Graph IR presentation layer | superseded | no `GraphIR`/`NodeIR`/`PinIR`, no `models/ir.py` |

Do **not** generalise the last row: an IR layer does survive for animation.
`src/uasset_read/models/ir_anim.py` is current and defines `AnimBlueprintIR`,
`AnimSequenceIR`, `AnimMontageIR`, `AnimNotifyIR`, `BakedStateMachineIR`,
`BakedStateIR`, `BakedTransitionIR`, `BakedExitTransitionIR`, imported by the
four `parsers/asset_types/anim_*.py` modules. Animation IR is current; graph IR
is not.

## Current serialization models

`src/uasset_read/models/core.py` — direct UE binary mappings used by the
serializers: `UEdGraph`, `UEdGraphNode`, `UEdGraphPin`, `FEdGraphPinType`,
`FMemberReference`.

## Related

[[04-Advanced-Features/Blueprint|Blueprint]] · [[04-Advanced-Features/Kismet|Kismet]] · [[02-Architecture/Pipeline|Pipeline]] · [[03-Core-Modules/Serializers|Serializers]]
