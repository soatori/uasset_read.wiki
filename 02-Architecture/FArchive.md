# FArchive Binary Reader

`archive.py` implements UE's `FArchive`, the foundation for all binary reading.

## Core API

```python
FArchive(path: str, tolerant: bool = False) -> FArchive
```

## Key Methods

| Method | Return Type | Description |
|--------|-------------|-------------|
| `read(size)` | `bytes` | Read specified number of bytes |
| `seek(pos)` | `None` | Move file pointer |
| `tell()` | `int` | Get current position |
| `total_size()` | `int` | Get total file size |
| `read_u8() / read_i16() / read_u16()` | `int` | 8/16-bit integers |
| `read_i32() / read_u32()` | `int` | 32-bit integers |
| `read_i64() / read_u64()` | `int` | 64-bit integers |
| `peek_i32()` | `int` | Peek ahead (no position change) |
| `read_f32() / read_f64()` | `float` | 32/64-bit floating point |
| `read_freal(use_double=False)` | `float` | LWC double-precision coordinates |
| `read_bool()` | `bool` | 4-byte boolean (UE standard) |
| `read_bool_1byte()` | `bool` | 1-byte boolean (UE5) |
| `read_fstring()` | `str` | UTF-8/UTF-16 string |
| `read_name(name_map)` | `str` | FName index lookup |
| `read_array(count, reader)` | `list` | Read an array |
| `set_byte_swapping(bool)` | `None` | Toggle byte order swapping |
| `validate_offset(offset, context="")` | `None` | Boundary validation |
| `validate_size(size)` | `None` | Size validation |

## Key Design

- **Large file mmap** — Automatically switches when exceeding 50MB, with graceful fallback
- **Byte-order transparent** — Controlled via `set_byte_swapping()`
- **Tolerant mode** — The `tolerant` flag controls validation strictness
- **FString boundary protection** — Automatically seeks back to entry point on failure

## Dependencies

```
archive.py → exceptions.py (ParseError), constants.py (MMAP_THRESHOLD, MAX_FSTRING_LENGTH)
```

> FArchive corresponds to `Core/Public/Serialization/Archive.h` in UE source code.

**Related**: [Pipeline](Pipeline) · [Exceptions](../03-Core-Modules/Exceptions)
