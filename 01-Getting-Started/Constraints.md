# Constraints

> **Status: current (`0.6.0-dev`) limitations, separated from target
> constraints.** The design that set the target architecture is
> `docs/designs/2026-08-26-package-first-uasset-parser-refactor.md` in the
> independent docs repository (nested at `docs/`, not tracked by the main
> repository).

## Current Limitations

These describe what `0.6.0-dev` actually does today.

| Limitation | Detail |
|---|---|
| **Editor-saved / uncooked assets are the strong path** | Cooked packages strip graph data, so blueprint graphs and Kismet bodies degrade. Payload data is inline in every tracked sample. |
| **`legacy` package layout only** | No Zen package support: `FZenPackageSummary` has no matches anywhere in `src/`. The `layout` field can only ever be `"legacy"` today. |
| **Loose files only** | No `.pak` reader, no IoStore `.utoc` / `.ucas` reader, no container filesystem. `SourceInfo.kind` declares `loose / pak / iostore / memory`, but the document path produces only `loose` (`parse_package_document` builds a `FileSource`); `memory` exists as a lower-level `MemorySource` used by tests, and `pak` / `iostore` are never produced. |
| **No payload extraction** | Cooked sidecar extraction is implemented for `.uexp`/`.ubulk` when BulkData headers resolve. Zen/`.ucas` and payloads without a derivable export index still return `code="PAYLOAD_EXTRACTION_DEFERRED"`. |
| **Unversioned properties are not implemented as designed** | `_handle_unversioned_properties()` (`parsers/property_parser.py`) only decodes them when a mapping file supplies the schema; otherwise it returns `None` and parsing falls back, marking the export `opaque_unversioned`. There is no `SchemaProvider` at all in `src/` — not even an interface. |
| **Read-only** | No `.uasset` writer exists; writer support requires a separate approved design. |
| **No C++ output** | No `cpp_gen/` package, no C++ skeleton generation. Blueprint variables and decompiled Kismet are readable, but not as generated C++. |
| **No parent-asset resolution** | Parent chains are not followed; `super_ref` is reported, not resolved into another package's document. |
| **Handler coverage is explicit, not implied** | Unhandled classes surface through `coverage[].status` (`present` / `partial` / `missing` / `unsupported`) rather than failing the parse. |
| **Fixture gaps cap what is proven** | `tests/samples/manifest.json` tracks 67 samples with 7 recorded gaps, including `zen_package` (`missing`), `pak_container` (`missing`), `iostore_container` (`partial`), `sidecar_files` (`available`) and `curve_table` (`available`); `unversioned_properties` is `partial`. Untested paths are not guaranteed. |
| **Output contract is frozen** | `format_version: "4.0"` is emitted under the frozen contract `tests/package_document_v4.schema.json` in the main repository (2026-09-28 v4 amendment); breaking changes bump major. |

### Not limitations, but commonly mistaken for them

- **VarType decoding is implemented.** Blueprint `VarType` is decoded as
  `FEdGraphPinType` and appears as `semantic.variables[].type`
  (`pin_category`, `pin_subcategory`). There is no literal `VarType` key.
- **Kismet decompilation is implemented** and wired into the package-first
  pipeline
  (`parsers/legacy_reader.py` → `kismet/decompile_bridge.py`), reported under
  coverage feature `blueprint.kismet`.
- **There is no view or object-selection output surface.** There is no `view`,
  `sections`, `roles`, `classes`, `fields` or `offset` parameter anywhere;
  `object_ids` and `depth` are inputs of `parse_package_document()` only, and
  the public output is always the full document (`normal` / `debug`).

## Target Constraints

These are design invariants the architecture commits to; some are already
enforced, others are still to be built.

| Constraint | Description |
|---|---|
| **Package-first** | Preserve every export; `bIsAsset` is a role, not a filter |
| **Legacy/Zen split** | Separate binary readers converge on one object model — legacy reader exists, Zen reader does not |
| **Tagged/unversioned split** | Separate property readers converge on one value model — tagged exists, unversioned is mapping-driven only |
| **Bounded reads** | Validate ranges, counts, recursion, allocations and response size |
| **Structured diagnostics** | Library code returns diagnostics and does not configure process-global logging |
| **Cross-platform Python** | Python 3.10+ on Windows, Linux and macOS without fixed local paths |
| **Minimal dependencies** | Standard library first; optional capabilities fail explicitly when unavailable |
| **Read-only first milestone** | Writer support requires a separate approved design |
| **One output envelope** | Domain semantics live under an object, never as a new top-level format |
| **Large payloads referenced** | Payload bytes are referenced and extracted on demand, not embedded by default |

## Repository Rules Enforced By CI

`master` is checked by the `directory-compliance` job in
`.github/workflows/ci.yml` in the main repository, which **fails the build** if
a tracked path matches a forbidden pattern. Allowed on `master`:

- `src/uasset_read/` — core source
- `.github/workflows/` — CI
- `README.md`, `README.zh-CN.md`, `CLAUDE.md`, `LICENSE`
- `pytest.ini`, `tests/`
- `.claude/rules/`

Forbidden (these must not be committed to `master`): `wiki/`, `docs/`,
`scripts/`, `temp/`, `.claude/workflows/`, `.claude/agents/`. (`docs/` is an
independent repository; CI forbids `^docs/` on `master`.)

Note what is **not** in the allowed list any more: there is no `run.py`, and
`docs/plans/` is not permitted on `master`.

## Related

[[01-Getting-Started/Overview|Overview]] · [[01-Getting-Started/Quick-Start|Quick-Start]] · [[07-Dev-Guide/Contributing|Contributing]]
