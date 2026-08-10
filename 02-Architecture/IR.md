# IR (Intermediate Representation)

The IR layer decouples parsing from rendering. Renderers receive `PackageIR` only and never access `ParseResult` directly.

## IR Hierarchy

```
PackageIR
├── PackageHeaderIR          # Summary, version, flags
├── ExportIR[]               # Per-export data
│   ├── ExportRawIR          # Raw binary data
│   ├── GraphIR[]            # Blueprint graphs
│   │   ├── NodeIR[]         # Graph nodes
│   │   │   └── PinIR[]      # Node pins
│   ├── BlueprintIR          # Blueprint metadata
│   │   ├── VariableIR[]     # Variables
│   │   ├── BlueprintFunctionIR[]   # Functions
│   │   └── BlueprintEventIR[]      # Events
│   └── DecompiledFunctionIR[]      # Kismet decompilation
│       └── ExecutionChainIR[]      # Execution chains
├── ImportIR[]               # Import references
├── LinkerSummaryIR          # Linker summary
├── HexViewEntryIR[]         # Hex view entries
└── DebugIR                  # Debug information
```

## Key Design Principles

1. **Presentation model** — `models/ir.py` uses simplified str-typed fields for renderers
2. **Serialization model** — `models/core.py` preserves UE's original types (int, enum)
3. **GUID normalization** — All Node/Pin GUIDs normalized to 32-char lowercase hex
4. **Renderer isolation** — Renderers never access `ParseResult` directly

## IR Builder

`ir_builder.py` transforms `ParseResult` (or `LinkerParseResult`) into `PackageIR`:

- Resolves `FPackageIndex` cross-references
- Builds function-graph structure
- Handles safe fallback on graph construction errors
- UFunction failure contracts (#77) — Preserves failure diagnostics when Kismet scripts fail to decode

## UFunction Failure Contracts (#77)

When UFunction script decoding fails, the IR preserves:

- `parse_status` — Set to appropriate `ExportParseStatus` enum value
- `failure_reason` — Human-readable description of the failure
- `diagnostics` — Bytecode-level diagnostic information

This ensures partial results are always available even when scripts cannot be fully decompiled.

**Related**: [Pipeline](Pipeline) · [Renderers](../06-Output/Renderers) · [Models](../03-Core-Modules/Models)
