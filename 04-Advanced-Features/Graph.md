# Graph Analysis

**Module path**: `graph/`

Extracts and analyzes blueprint execution flow, data flow, and connection relationships.

## Core API

```python
extract_blueprint_graphs(archive, summary, name_map, import_map, export_map, linker=None) -> List[UEdGraph]
build_execution_flow_entries(graph) -> List[Dict]
build_data_flows(graph, mode="name") -> List[Dict]
build_connections_map(graph) -> Tuple[List[Dict], List[str]]
build_execution_chains(graph, execution_flows=None) -> List[Dict]
```

## Key Design

- **PKG_Cooked check** — Graph data stripped from cooked assets
- **Cycle detection** — DFS three-color marking
- **Knot penetration** — `_resolve_knot_chain` (max depth 20)
- **Normalized edge iteration** — Unified output→input direction

**Related**: [Blueprint](Blueprint) · [Kismet](Kismet)
