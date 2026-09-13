# UE Source Code Reference

> **Status: current as a format-reference page.** Every parsing decision must be
> traceable to UE C++ source. The engine paths below are relative to your own
> Unreal Engine source root — they are deliberately not absolute, because no
> committed documentation should hardcode a developer's checkout. Verify them
> against the engine version you are targeting before relying on them.

## Core Principles

- ❌ Wrong: read binary → guess → implement
- ✅ Correct: look up UE source → understand struct → implement
- External parsers and third-party reports are corroboration, never proof.
  Where a behaviour is only corroborated, say so in the code comment.

## UE Class → local module mapping

The local column names modules that exist in this build. The v1 `link/`,
`blueprint/`, `graph/`, `pak/` and `iostore/` modules this page once pointed at
**were removed with the v1 pipeline and never had container readers**.

| UE Class | UE source location | Local module (verified) |
|----------|--------------------|-------------------------|
| `FArchive` | `Runtime/Core/Public/Serialization/Archive.h` | `src/uasset_read/archive.py` |
| `FPackageFileSummary` | `Runtime/CoreUObject/Public/UObject/PackageFileSummary.h` | `src/uasset_read/serializers/package_summary.py` |
| `FPropertyTag` | `Runtime/CoreUObject/Public/UObject/PropertyTag.h` | `src/uasset_read/serializers/property_tags.py` |
| linker / export-import load path | `Runtime/CoreUObject/Private/UObject/LinkerLoad.cpp` | `src/uasset_read/parsers/legacy_reader.py` (no `link/` module) |
| `UBlueprint` | `Runtime/Engine/Classes/Engine/Blueprint.h` | `src/uasset_read/parsers/asset_types/handlers_impl.py` (`BlueprintFamilyHandler`) |
| `UEdGraph` | `Runtime/Engine/Classes/EdGraph/EdGraph.h` | `src/uasset_read/serializers/blueprint_graph.py`, `src/uasset_read/serializers/graph*.py` |
| Kismet VM / bytecode | `Runtime/CoreUObject` script serialization | `src/uasset_read/kismet/` |
| `UFunction` script | `Runtime/CoreUObject/Public/UObject/Script.h` | `src/uasset_read/kismet/ufunction_reader.py` |
| `FField` | `Runtime/Core/Public/UObject/Field.h` | `src/uasset_read/kismet/native_fields.py` |
| `FPakFile` | `Runtime/PakFile/Public/IPlatformFilePak.h` | **not implemented** — no `.pak` reader exists |
| IoStore TOC | `Runtime/CoreUObject/Public/IO/IoStoreOnDemand*` / `IIoContainerHeader` | partial — `src/uasset_read/iostore.py` parses `.utoc` directory indexes; `.ucas` chunk extract is not implemented |

## Version mapping

Values verified against `src/uasset_read/constants.py`; the constant name is the
authoritative label, so this table lists both.

### UE5

| Value | Constant | Note |
|-------|----------|------|
| 1000 | `UE5_VERSION_MIN` | UE5 baseline (`ObjectVersion.h` INITIAL_VERSION) — **not** the LWC gate |
| 1001 | `UE5_NAMES_REFERENCED_FROM_EXPORT_DATA` | |
| 1002 | `UE5_PAYLOAD_TOC` | |
| 1003 | `UE5_OPTIONAL_RESOURCES` | Optional resources |
| 1004 | `UE5_LARGE_WORLD_COORDINATES` | LWC |
| 1005 | `UE5_REMOVE_OBJECT_EXPORT_PACKAGE_GUID` | |
| 1006 | `UE5_TRACK_OBJECT_EXPORT_IS_INHERITED` | |
| 1007 | `UE5_FSOFTOBJECTPATH_REMOVE_ASSET_PATH_FNAMES` | `FTopLevelAssetPath` replaces FName asset path |
| 1008 | `UE5_ADD_SOFTOBJECTPATH_LIST` | |
| 1009 | `UE5_DATA_RESOURCES` | |
| 1010 | `UE5_SCRIPT_SERIALIZATION_OFFSET` | Script serialization offset |
| 1011 | `UE5_PROPERTY_TAG_EXTENSION` | Also the gate used as `UE5_SERIALIZATION_CONTROL_VERSION` in `kismet/ufunction_reader.py` |
| 1014 | `UE5_METADATA_SERIALIZATION_OFFSET` | |
| 1015 | `UE5_VERSE_CELLS` | Verse Cells |
| 1016 | `UE5_PACKAGE_SAVED_HASH` | |
| 1018 | `UE5_IMPORT_TYPE_HIERARCHIES` | |

### UE4

| Value | Constant | Note |
|-------|----------|------|
| 384 | `UE4_ADD_STRING_ASSET_REFERENCES_MAP` | |
| 516 | `UE4_ADDED_PACKAGE_SUMMARY_LOCALIZATION_ID` | Localization id |
| 518 | `UE4_ADDED_PACKAGE_OWNER` | Package owner (this page previously mislabelled 518 as searchable names) |
| 520 | `UE4_NON_OUTER_PACKAGE_IMPORT` | Non-outer package import |

### Legacy file-version gates

`UE4_LEGACY_VERSIONS = {-3, -4, -5}`,
`UE5_LEGACY_VERSIONS = {-6, -7, -8, -9}` with `UE5_LEGACY_VERSION = -9` for
UE5.6+ files; the supported set is their union (see `constants.py`). A Zen /
`.uasset` package is detected by a **non-negative** version int at offset 4,
which the legacy reader path does not implement.

## Package flags

Verified in `src/uasset_read/constants.py`:

| Flag | Value | Description |
|------|-------|-------------|
| `PKG_Cooked` | `0x00000200` | Package is cooked |
| `PKG_UnversionedProperties` | `0x00002000` | Uses unversioned property serialization |
| `PKG_FilterEditorOnly` | `0x80000000` | Editor-only data filtered out |

Unversioned properties are **not** fully supported: there is no
`SchemaProvider` in `src/` at all — not even an interface — and the only
current path is the partial mapping-driven `.usmap` decode in
`src/uasset_read/parsers/property_parser.py`.

## Safety constants

Verified in `src/uasset_read/constants.py` — these bound every count read from
an untrusted header:

| Constant | Value | Description |
|----------|-------|-------------|
| `MAX_NAME_COUNT` | `10_000_000` | Max name table entries |
| `MAX_IMPORT_COUNT` | `1_000_000` | Max import entries |
| `MAX_EXPORT_COUNT` | `1_000_000` | Max export entries |
| `MAX_PROPERTY_COUNT` | `10_000` | Property loop limit |
| `MAX_FSTRING_LENGTH` | `10_000_000` | Max FString length (UTF-8/UTF-16) |

## Custom-version GUIDs

Defined in `src/uasset_read/versioning.py` (not in the Kismet reader, which
imports them):

| Constant | GUID | Purpose |
|----------|------|---------|
| `FRAMEWORK_GUID` | `3f74fccf8044b043df14919373201d17` | Framework custom-version |
| `CORE_GUID` | `3cc15e37fb48e406f08400b57e712a26` | Core custom-version |
| `FORTNITE_GUID` | `86181d60844f64acded316aad6c7ea0d` | Fortnite main-branch custom-version; also matched in `parsers/legacy_reader.py` for the StringTable dev-notes gate (`_FORTNITE_ADD_DEV_NOTES = 260`) |
| `RELEASE_GUID` | `22d5549cbe4f26a846072194d082b461` | Release custom-version |

Related Kismet gates in `kismet/ufunction_reader.py`:
`UE5_SERIALIZATION_CONTROL_VERSION = 1011`,
`FRAMEWORK_REMOVE_UFIELD_NEXT_VERSION = 29`, `CORE_FPROPERTIES_VERSION = 4`.

**Related**: [[01-Getting-Started/Constraints|Constraints]] · [[02-Architecture/Pipeline|Pipeline]] ·
[[02-Architecture/FArchive|FArchive]]
