# UE Source Code Reference

Every parsing logic must be traceable to UE C++ source definitions.

## Core Principles

- ❌ Wrong: read binary → guess → implement
- ✅ Correct: look up UE source → understand struct → implement

## UE Class Mapping

| UE Class | Source Location | Module |
|----------|----------------|--------|
| `FArchive` | `Core/Public/Serialization/Archive.h` | `archive.py` |
| `FPackageFileSummary` | `CoreUObject/Public/UObject/PackageFileSummary.h` | `serializers/` |
| `FLinkerLoad` | `CoreUObject/Private/UObject/LinkerLoad.cpp` | `link/linker.py` |
| `FPropertyTag` | `CoreUObject/Public/UObject/PropertyTag.h` | `serializers/` |
| `UBlueprint` | `Engine/Classes/Engine/Blueprint.h` | `blueprint/` |
| `UEdGraph` | `Engine/Classes/EdGraph/EdGraph.h` | `graph/` |
| `Kismet VM` | `Engine/Private/Kismet/ScriptStack.cpp` | `kismet/` |
| `FPakFile` | `PakFile/Public/IPlatformFilePak.h` | `pak/` |

## Version Mapping

### UE5

| Value | UE Version | Feature |
|-------|-----------|---------|
| 1000 | UE 5.0 | LWC baseline |
| 1003 | UE 5.3 | Optional resources |
| 1004 | UE 5.4 | LWC complete |
| 1010 | UE 5.4+ | Script serialization offset |
| 1015 | UE 5.6 | Verse Cells |

### UE4

| Value | UE Version | Feature |
|-------|-----------|---------|
| 516 | UE 4.23 | Localization ID |
| 518 | UE 4.25 | Searchable names |
| 520 | UE 4.27 | Non-outer import |

## Package Flags

| Flag | Value | Description |
|------|-------|-------------|
| `PKG_Cooked` | `0x200` | Cooked (data stripped) |
| `PKG_UnversionedProperties` | `0x2000` | Unversioned properties |
| `PKG_FilterEditorOnly` | `0x80000000` | Filter editor-only |

## Safety Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `MAX_NAME_COUNT` | 10,000,000 | Max name table entries |
| `MAX_IMPORT_COUNT` | 1,000,000 | Max import entries |
| `MAX_EXPORT_COUNT` | 1,000,000 | Max export entries |
| `MAX_PROPERTY_COUNT` | 10,000 | Property iteration limit |
| `MAX_FSTRING_LENGTH` | 10 MB | Max FString length |

**Related**: [Constraints](../01-Getting-Started/Constraints) · [Pipeline](../02-Architecture/Pipeline)
