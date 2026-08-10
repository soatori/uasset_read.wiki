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
| `UFunction` | `CoreUObject/Public/UObject/Function.h` | `kismet/ufunction_reader.py` |
| `FField` | `Core/Public/UObject/Field.h` | `kismet/native_fields.py` |

## Version Mapping

### UE5

| Value | UE Version | Feature |
|-------|-----------|---------|
| 1000 | UE 5.0 | LWC baseline |
| 1003 | UE 5.3 | Optional resources |
| 1004 | UE 5.4 | LWC complete |
| 1010 | UE 5.4+ | Script serialization offset |
| 1011 | UE 5.4+ | Serialization-control byte threshold |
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

## UFunction GUIDs (#77)

| GUID | Purpose |
|------|---------|
| `3f74fccf8044b043df14919373201d17` | Framework custom-version |
| `3cc15e37fb48e406f08400b57e712a26` | Core custom-version |
| `86181d60844f64acded316aad6c7ea0d` | Fortnite custom-version |
| `22d5549cbe4f26a846072194d082b461` | Release custom-version |

**Related**: [Constraints](../01-Getting-Started/Constraints) · [Pipeline](../02-Architecture/Pipeline)
