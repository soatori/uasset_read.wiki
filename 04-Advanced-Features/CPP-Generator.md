# C++ Code Generation

> **Retired 2026-09-10 (Gate K).** C++ pseudocode generation is gone; function logic is published as expression summaries/trees in `semantic.functions[]` (K0). This page is historical.

> **Status: retired as a target — NOT implemented, and no longer a product
> target.** The 2026-09-28 v4 amendment retired typed Blueprint C++ projection
> (`cpp_declaration` / `cpp_migration`); C++ skeleton generation is not planned
> work. `uasset_read` cannot generate C++ code
> today. There is no `src/uasset_read/cpp_gen/` package, and
> `extract_cpp_class_skeleton`, `format_cpp_header`, `format_cpp_class_json`,
> `extract_cpp_constructor`, `CppClassIR`, `CppProperty`, `CppMethodIR`,
> `CppHeaderMeta` have **zero occurrences anywhere in `src/`**. Earlier
> revisions of this page listed those as a "Core API"; they never existed. Do
> not copy an import block from this page — it will fail.

The repository feature list is explicit about this: C++ skeleton generation is
*retired* (not implemented and not a target).

## What is current: the decoded inputs

Everything a hypothetical future generator would consume is already produced at decode
depth. This is **current** output, from
`parsers/asset_types/handlers_impl.py` (`BlueprintFamilyHandler`) and
`parsers/legacy_reader.py`:

| Data | Where it appears in the document | Verified source |
| --- | --- | --- |
| Blueprint kind | `semantic.blueprint_type` | `handlers_impl.py` |
| Declared parent + interfaces + declared functions | `semantic.declaration` → `parent_class`, `interfaces`, `functions[{id, name}]` | `handlers_impl.py`, `_extract_declaration` |
| Typed variables | `semantic.variables` — `UBlueprint.NewVariables` (`FBPVariableDescription`) with `VarType` decoded as `FEdGraphPinType` | `handlers_impl.py` |
| SCS component list | `semantic.components` | `handlers_impl.py`, `_extract_components` |
| Graph / node / pin structure | `semantic.graphs` | `serializers/blueprint_graph.py` — see [[04-Advanced-Features/Graph|Graph]] |
| Function logic | expression summary in `semantic.functions[]`; full `expressions` at `depth=decode` | `kismet/decompile_bridge.py`, `handlers_impl.py` — see [[04-Advanced-Features/Kismet|Kismet]] |

Reach it through the public API or the CLI (both current):

```python
from uasset_read import parse_package_document

doc = parse_package_document("BP_CombatCharacter.uasset", depth="decode")
```

```
python -m uasset_read BP_CombatCharacter.uasset
```

No C++-style function text is emitted. At `depth=asset`, each function exposes
`expression_count`, ordered `expression_types`, and `expressions_truncated`;
at `depth=decode`, it also exposes the serialized expression tree.

## What is missing before generation is possible (target)

No part of this list exists in `src/` today:

| Gap | Status |
| --- | --- |
| UE type path → C++ type mapping table | target |
| CPF property flags → `UPROPERTY` specifiers | target |
| Constructor / function-body injection into a real `.cpp` | target |
| Compilable `.h`/`.cpp` emission and formatting | target |
| Parent-asset resolution (a skeleton usually needs its parent class) | **retired** 2026-09-10 (Gate G; D1 §7) |
| Unversioned / cooked property schemas (needed for cooked assets) | target — unversioned properties are not implemented; see [[01-Getting-Started/Constraints|Constraints]] |

## UE-side background (design reference, not this project's capability)

This section describes **Unreal Engine**, not `uasset_read`. It is kept because
it constrains any future generator.

- An editor-saved `UBlueprint` keeps declared variables in `NewVariables` as
  `FBPVariableDescription` structs, whose `VarType` is an `FEdGraphPinType`.
  Cooked assets normally keep only the generated-class layout, so a generator
  aimed at cooked input needs schema data the parser does not have yet.
- `UCLASS` / `UPROPERTY` / `UFUNCTION` macros require the generated-class
  prefix and a build step to be meaningful; emitting text without resolving the
  parent class produces non-compilable headers.
- Macro semantics used by such output are catalogued in
  `docs/reference/ue-macro-reference.md in the main repository`. That file is a
  UE reference; it is not a description of implemented generator code.

## Related

[[04-Advanced-Features/Kismet|Kismet]] · [[04-Advanced-Features/Blueprint|Blueprint]] · [[04-Advanced-Features/Graph|Graph]] · [[02-Architecture/Pipeline|Pipeline]]
