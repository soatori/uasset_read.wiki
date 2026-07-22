# Kismet Decompilation

`kismet/` implements Kismet bytecode extraction, AST parsing, and C++ code translation.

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

**Related**: [Blueprint](Blueprint) · [CPP-Generator](CPP-Generator)
