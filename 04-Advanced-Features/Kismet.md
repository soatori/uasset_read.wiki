# Kismet Decompilation

`kismet/` implements Kismet bytecode extraction, AST parsing, and C++ code translation.

## Module Structure

```
kismet/
├── archive.py              # Bytecode archive reader
├── bytecode_extractor.py   # Extract bytecode from exports
├── bpgc_bytecode.py        # BPGC (Blueprint Generated Class) fallback
├── pipeline.py             # Decompile pipeline orchestration
├── tokens.py               # EExprToken definitions
├── translator.py           # AST → C++ code translator
├── structured_flow.py      # Structured control flow reconstruction
├── jump_analyzer.py        # Jump/call target analysis
├── body_builder.py         # Function body construction
├── function_resolver.py    # Function call resolution
├── property_pointer.py     # Property pointer resolution
├── native_fields.py        # FField/UFunction native field reader
├── ufunction_reader.py     # Serialized UFunction script reader (#77)
├── diagnostics.py          # Kismet diagnostics
├── value_types.py          # Value type definitions
├── semantic.py             # Semantic analysis
├── blueprint_node_cleaner.py # Graph node cleanup
├── result.py               # KismetDecompiledResult
├── expressions/            # 16 expression types
│   ├── assignment.py       # Variable assignment
│   ├── control_flow.py     # Jump, Return, Switch
│   ├── function_calls.py   # Final/Global function calls
│   ├── literals.py         # Const/Default/Empty expressions
│   └── ...
└── cfg/                    # Control flow graph
    ├── build.py            # CFG construction
    ├── dom.py              # Dominator tree
    ├── emitter.py          # CFG emitter
    ├── region.py           # Region analysis
    └── stmt.py             # Statement nodes
```

## Core API

```python
decompile_uasset(path: str, tolerant: bool) -> List[KismetDecompiledResult]
extract_bytecode_bytes(archive, export, summary, name_map, import_map, export_map) -> bytes
parse_bytecode_stream(bytecode_bytes, name_map, tolerant) -> List[KismetExpression]
```

## Expression Hierarchy

```
KismetExpression (abstract base)
├── EX_VariableBase → EX_LocalVariable, EX_InstanceVariable
├── EX_LetBase → EX_Let, EX_LetBool, EX_LetDelegate
├── EX_FinalFunction → EX_CallMath, EX_LocalFinalFunction
├── EX_CastBase → EX_Cast, EX_DynamicCast
├── EX_ContextBase → EX_Context, EX_ClassContext
└── Control flow: EX_Jump, EX_JumpIfNot, EX_Return
```

## Key Design

- **Two-phase translation** — binary→AST→C++
- **MathFunctionCleaner** — `Add_IntInt(a,b)` → `a + b`
- **BPGC fallback** — UE5 baked bytecode
- **StructuredControlFlow** — Push/Pop patterns, goto fallback
- **CFG analysis** — Control flow graph construction, dominator tree, region analysis
- **UFunction script reader** — Serialized UFunction script decoding with versioned FField layouts (#77)

## UFunction Reader (#77)

`ufunction_reader.py` handles serialized UFunction scripts from native exports:

- **Serialization-control prefix** — Parses UE5 serialization-control bytes
- **Tagged-property navigation** — Reads FField properties with versioned layouts
- **Export-boundary cross-checking** — Validates script sizes against export metadata
- **Cooked FField skip** — Skips cooked metadata records for editor-saved assets

```python
# Key constants
UE5_SERIALIZATION_CONTROL_VERSION = 1011
FRAMEWORK_GUID = "3f74fccf8044b043df14919373201d17"
CORE_GUID = "3cc15e37fb48e406f08400b57e712a26"
```

**Related**: [Blueprint](Blueprint) · [CPP-Generator](CPP-Generator)
