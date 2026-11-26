# Public API Reference

> **Status: current API entry for the v0.6.4 candidate.** Check `src/uasset_read/__init__.py::__all__` for the current exported set. The canonical target is in the independent docs checkout at `docs/designs/2026-08-26-package-first-uasset-parser-refactor.md`.

## Package-document entry points

```python
from uasset_read import parse_package_document, project_document, write_projected_document

document = parse_package_document("tests/samples/Helm_BP.uasset")
normal = project_document(document, mode="normal")
debug = project_document(document, mode="debug")
```

The exported names are `__version__`, `parse_package_document`, `FORMAT_VERSION`, `project_document`, `write_projected_document`, `ParseError`, and `FArchive`. Internal reader and analysis symbols have no public stability promise.

`parse_package_document(file_path, *, tolerant=True, mappings_path=None, game=None, depth="decode", object_ids=None)` returns the typed package document. Low-level depth/object selection is for parsing and analysis; it is not a public output view. The v4 projector requires a complete decode document.

`project_document(document, *, mode="normal")` is the sole envelope producer. `write_projected_document(document, output_path, *, mode="normal")` writes the corresponding package output. Current output is one full document per package, modes normal/debug, schema `tests/package_document_v4.schema.json`.

## CLI and agent consumers

Use `python -m uasset_read file.uasset` for CLI output; inspect current help for supported options. `src/uasset_read/agent_tools.py` exposes the library tools `inspect_package(file_path, *, mode="normal")` and separate `extract_payload`; their capability/error boundaries come from source and real samples. `inspect_package` accepts no mappings path: packages that need a `.usmap` schema go through the mapped entry points under "Loading `.usmap` mappings" below instead. These tools do not provide a repository MCP server.

## Offline Blueprint evidence for agents

The package document is the offline translation basis for Blueprint evidence. Functions are addressed by stable in-package identity, not by display name: each function record under `objects[].semantic.functions[]` carries `object_id` (the function/UFunction export identity, e.g. `export:105`) and `owner_object_id` (the Blueprint/GeneratedClass export that owns it). The same function can appear under two owners — index by `object_id` and keep every owner context instead of collapsing records.

### Loading `.usmap` mappings

Mapped parsing goes through the existing entry points; no new API:

```python
from uasset_read import parse_package_document
from uasset_read.projection import project_document

asset = "tests/samples/BP_UnversionedTest.uasset"
usmap = "tests/samples/UnversionedTest.usmap"
package = project_document(parse_package_document(asset, mappings_path=usmap))
```

```bash
python -m uasset_read tests/samples/BP_UnversionedTest.uasset --mappings tests/samples/UnversionedTest.usmap
```

On the v0.6.4 candidate, `PROPERTY_VALUE_READ_FAILED` drops from 5 (no mappings) to 3 (with `UnversionedTest.usmap`) for `BP_UnversionedTest.uasset`, and both `BP_UnversionedTest_C` (`export:0`) and `Default__BP_UnversionedTest_C` (`export:1`) report `status.parse = "complete"`. Mappings reduce loss but do not eliminate it: the mapped class still reports `status.semantic = "partial"` with the unmapped tails as explicit opaque records.

### Extracting per-function evidence

Index functions by `object_id`, keep each `owner_object_id`, and read each owner's graph, pins, and links from its own context. Run against `tests/samples/BP_CombatCharacter.uasset` this yields 90 function records over 45 distinct function `object_id`s, each id owned by both `export:1` and `export:2`:

```python
from collections import defaultdict

from uasset_read import parse_package_document
from uasset_read.projection import project_document

package = project_document(parse_package_document("tests/samples/BP_CombatCharacter.uasset"))

by_function = defaultdict(list)
for obj in package["objects"]:
    for fn in (obj.get("semantic") or {}).get("functions") or []:
        by_function[fn["object_id"]].append(fn["owner_object_id"])

# Same name, different id stays independent: 'Aim' resolves to two keys,
# export:8 (the EdGraph) and export:105 (the UFunction).
aim_ids = [obj["id"] for obj in package["objects"] if obj["name"] == "Aim"]

fn = next(
    f
    for obj in package["objects"]
    for f in (obj.get("semantic") or {}).get("functions") or []
    if f["object_id"] == "export:105"
)
```

### Uncertainty fields agents should read

- `targets_known` (cfg edges): `False` marks an edge whose target cannot be pinned to a block: a jump whose target misses a decoded instruction boundary, an unresolved flow-stack pop, or a computed jump. The first two also record a `CFG_JUMP_TARGET_UNRESOLVED` diagnostic for that site in the function's `diagnostics`; a `computed_jump` is marked only by the edge itself — its target is a runtime value, nothing failed to decode, and no diagnostic is emitted for it. Targets are never guessed. Real instance: `export:114` (`ExecuteUbergraph_BP_CombatCharacter`) holds a `computed_jump` edge with `targets_known: false`; the `CFG_JUMP_TARGET_UNRESOLVED` entries in that function's `diagnostics` come from its flow-stack pop sites, not from the computed jump.
- Function `diagnostics`: structured per-function diagnostic records (code/stage/message); empty on the tracked clean fixtures, populated when bytecode or CFG evidence degrades.
- `source_node_reason`: every instruction reports `source_node_id: null` with `source_node_reason: "debug_mapping_unavailable"` — UE's node↔code mapping (`FBlueprintDebugData`) is editor-only and never serialized. Align the graph and bytecode views by (node id, pin guid), not by this field.
- `function_flags`: the raw `EFunctionFlags` bitfield read from the native UFunction tail (e.g. `201457664` for `Aim`); decode against `Engine/Source/Runtime/CoreUObject/Public/UObject/Object.h`, do not guess bits.

### Size: extract evidence per function

On the v0.6.4 candidate, compact UTF-8 JSON for `BP_CombatCharacter.uasset` in normal mode is about 4.84 MB. Use the function index above to extract the relevant instructions, CFG and graph evidence for each Agent task.

In v0.6.4, function declarations preserve native const/reference qualifiers
and Flags from legal empty scripts. At Pin level, retain
`autogenerated_default_value` alongside any current default. Use the owner's
graph for links and type evidence; consult the CFG and diagnostics for
instruction-level control flow.

## Development boundary

The current direction improves existing analysis and package output. It adds no separate report format or AI dependency. Necessary public changes follow the canonical contract process; no new fields are implemented by this Wiki update.

The pre-refresh page is historical and preserved at `docs/designs/archive/2026-10-29-wiki-public-api-before-refresh.md` in the independent docs checkout. Do not copy its old export list or obsolete API examples.
