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

**Related**: [Blueprint](Blueprint) · [CPP-Generator](CPP-Generator)
