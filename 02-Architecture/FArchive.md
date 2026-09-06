# FArchive Binary Reader

> **Status: current.** `archive.py` implements the binary reader that every parse path in v2 builds on. `FArchive` is one of only five public names: `uasset_read.__all__` == `['__version__', 'LogConfig', 'parse_package_document', 'ParseError', 'FArchive']`.

The module docstring describes it as a "binary reader mirroring UE's FArchive mode", supporting byte-order detection and swapping, mmap for large files, and boundary validation.

## Constructors

```python
FArchive(path: str, tolerant: bool = False, hex_view: bool = False)   # archive.py:85
ByteArchive(data: bytes | memoryview, tolerant: bool = False, name: str = "")  # :971
```

`ByteArchive` is a subclass of `FArchive` reading from an in-memory buffer; v2 uses it for sliced payload reads. Context-manager protocol is supported (`__enter__`/`__exit__`, plus `close()` and a `__del__` that tolerates a partially-constructed instance).

`ArchiveLike` (`archive.py:29`) is the `Protocol` that all archive implementations satisfy: `read`, `seek`, `tell`, `close`, `total_size`, `set_byte_swapping`.

## Methods

All scalar readers accept an optional `key: str = ""` used to tag the read for hex-view output.

| Method | Return | Notes |
|--------|--------|-------|
| `read(size)` | `bytes` | raw read, range-enforced |
| `seek(pos)` / `tell()` | `None` / `int` | position control |
| `close()` | `None` | releases file handle / mmap |
| `total_size()` | `int` | archive size |
| `read_u8()` / `read_i8()` | `int` | 8-bit |
| `read_i16()` / `read_u16()` | `int` | 16-bit |
| `read_i32()` / `read_u32()` | `int` | 32-bit |
| `read_i64()` / `read_u64()` | `int` | 64-bit |
| `read_f32()` / `read_f64()` | `float` | floating point |
| `read_bool()` | `bool` | **4 bytes** — serialized as `uint32` in both UE4 and UE5 |
| `read_bytes(n)` | `bytes` | fixed-length blob |
| `read_cstring()` | `str` | null-terminated C string |
| `read_fstring()` | `str` | length-prefixed, null-terminated; UTF-8 / UTF-16 |
| `set_name_map(name_map)` | `None` | install the FName table |
| `read_name(name_map=None, key="")` | `str` | FName index lookup |
| `set_byte_swapping(enabled)` | `None` | toggle byte order |
| `is_byte_swapping()` | `bool` | current mode |
| `set_read_range(read_range)` | **`tuple[int, int] \| None`** | bound reads to `(offset, end)`; returns the **previous** range so a caller can restore it |
| `check_remaining(expected_bytes, context="")` | **`bool`** | whether enough bytes remain; records an `OffsetRangeDiagnostic` instead of raising |
| `validate_offset(offset, context="")` | `None` | offset validity before seeking |
| `validate_size(size, context="", tolerant=None, property_type=None)` | **`bool`** | `PropertyTag.Size` validation with tolerance mode |
| `get_mmap_info()` | — | mmap state for diagnostics |
| `get_diagnostics()` / `get_structured_diagnostics()` | `list` | recorded read diagnostics |
| `diagnostics_dropped_count()` | `int` | diagnostics dropped under the bounded buffer |
| `enable_hex_view(enabled=True)` / `is_hex_view_enabled()` | — | hex-view capture control |
| `set_hex_view_context(context)` | — | tag subsequent captures |
| `get_hex_view_entries()` / `hex_view_dropped_count()` | `list` / `int` | captured entries (see `debug.HexViewEntry`) |

### Not available

These names appear in older notes about this project and have **zero `def` matches in `src/`** — they were never part of this reader:

- `peek_i32()` — there is no peek API
- `read_array(count, reader)` — arrays are read by looping over element readers in the serializer that owns them
- `read_freal(use_double)` — use `read_f64()` / `read_f32()`; LWC handling lives with the call site
- `read_bool_1byte()` — there is no 1-byte boolean reader; `read_bool()` is always the 4-byte `uint32` form

## Key design

- **Large-file mmap** — switches to mmap above `MMAP_THRESHOLD`, which is **10 MB** (`constants.py:54`), not the 50 MB this page previously claimed. The threshold was lowered to reduce memory peak. If mapping fails, the reader records `_mmap_warning` and continues on the plain file handle (`archive.py:94-97`) — graceful fallback, and `get_mmap_info()` exposes the state.
- **Byte-order transparent** — scalar reads funnel through `_read_swapped()` and honour `set_byte_swapping()`.
- **Tolerant mode** — `tolerant` governs validation strictness; failures are recorded as structured diagnostics (`OffsetRangeDiagnostic`, `StructuredDiagnostic`) into a `BoundedEventBuffer` rather than aborting the parse.
- **FString boundary protection** — `read_fstring()` captures `pos_before = self.tell()` and seeks back to the entry position on failure, so a bad string cannot cascade offset misalignment into subsequent fields. `MAX_FSTRING_LENGTH` is 10,000,000 (`constants.py:63`), with `get_max_reasonable()` supplying context-specific caps.
- **FName recovery** — `_try_recover_fname()` (`archive.py:897`) attempts recovery from a shifted FName read, and `_contains_binary_data()` (`:951`) is the heuristic that rejects undecodable strings.
- **Alignment padding** — `_is_likely_alignment_padding()` (`:530`) supports the padding-detection behaviour from issue #369.
- **Region bounding** — `set_read_range()` is what the v2 reader uses to bound each export's serial region; see [[02-Architecture/Pipeline|Pipeline]].

## Dependencies

```
archive.py
  → exceptions.py          ParseError, ExportBoundsExceeded
  → constants.py           MMAP_THRESHOLD, MAX_FSTRING_LENGTH, get_max_reasonable
  → models/diagnostics.py  OffsetRangeDiagnostic, StructuredDiagnostic
  → bounded_events.py      BoundedEventBuffer
```

**Related**: [[02-Architecture/Pipeline|Pipeline]] · [[03-Core-Modules/Exceptions|Exceptions]] · [[02-Architecture/IR|IR]]
