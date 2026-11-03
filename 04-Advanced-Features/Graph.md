# Blueprint Graph Facts

> **Status: current structure reference, refreshed 2026-10-29 at `dev-0.6.0@ecb61e88`.** Source/tests determine coverage; this page does not certify every node type.

## Where facts live

- `serializers/graph_pin.py` and `serializers/blueprint_graph.py` read pins and serialized links.
- `serializers/k2_metadata.py` extracts available member/event/variable identities.
- `parsers/blueprint/graph.py` constructs owner-aware graph/node identities.
- `models/analysis.py` defines `BlueprintGraph`, `BlueprintNode`, `BlueprintPin`, `GraphLinkRecord`, and the corresponding projections.

Use the complete package-document API; these are internal implementation locations, not a second public parser interface.

## What connections mean

The existing graph output includes nodes/pins, graph-level `links`, counts, parse errors and truncation state. A `GraphLinkRecord` preserves one serialized reference slot and its `resolved`, `unresolved`, or `ambiguous` state and reason. Pin-level adjacency references the neighboring node and Pin.

The serialized source/target direction may point from an input toward an output. It is not automatically a program dataflow edge. Reciprocal slots may describe the same physical connection; slot/adjacency counts must not be described as runtime execution counts.

Pins carry identity, name, direction, category and available default/member structure. A function reference identifies what is called; Pin connections supply the evidence for how values reach that call. Execution relationships and data dependencies must stay distinct.

## Development rules

Preserve original facts. Any analysis of output → input must validate identities, endpoint directions, category/role and unknown states; do not rewrite raw slots or hide ambiguity. Only source-backed rules may interpret defaults, split Pins, reference pass-through or special nodes. Do not infer execution order from node position or array order.

These are target constraints from the canonical design at `docs/designs/2026-08-26-package-first-uasset-parser-refactor.md`, not a statement that all such analysis already exists. The former page is preserved at `docs/designs/archive/2026-10-29-wiki-graph-before-refresh.md` as historical reference.
