# C++ Code Generation

The C++ code generation module converts UE blueprint data into C++ skeleton code.

## Core API

```python
from uasset_read.cpp_gen import (
    extract_cpp_class_skeleton,
    format_cpp_header,
    format_cpp_class_json,
    extract_cpp_constructor,
)
```

## Data Models

| Model | Description |
|-------|-------------|
| `CppClassIR` | Complete C++ class skeleton IR |
| `CppProperty` | Single UPROPERTY declaration |
| `CppMethodIR` | Blueprint function → C++ method |
| `CppHeaderMeta` | Header file metadata |

## Key Features

- **Type mapping** — UE type paths → C++ types
- **CPF → UPROPERTY** — Property flags → UPROPERTY specifiers
- **Function body injection** — Kismet decompiled code → method bodies

**Related**: [Kismet](Kismet) · [Blueprint](Blueprint) · [Linker](Linker)
