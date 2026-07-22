# PAK File Reading

The PAK module provides complete parsing for UE `.pak` containers (v1–v12).

**Source**: `src/uasset_read/pak/`

## Core API

```python
with PakFileReader("game.pak", aes_key=None) as reader:
    info = reader.info
    files = reader.list_files()
    data = reader.extract("path/to/file.uasset")
```

## Key Structures

- **FPakInfo** — PAK trailer info (version, index offset, encryption GUID)
- **FPakEntry** — File entry (offset, size, compression, encryption, hash)
- **FPakDirectoryEntry** — Directory entry
- **FPakCompressedBlock** — Compression block

## Versions

| Version | Name | Key Feature |
|---------|------|-------------|
| v1 | Initial | Initial version |
| v7 | EncryptionKeyGuid | Encryption support |
| v8 | FNameBasedCompressionMethod | Compression methods table |
| v10 | PathHashIndex | O(1) lookup, bitfield entries |
| v12 | Utf8PakDirectory | UTF-8 directory names |

## Compression

| Method | Index | Dependency |
|--------|-------|------------|
| None | 0 | — |
| Zlib | 1 | stdlib |
| Gzip | 2 | stdlib |
| LZ4 | 4 | `lz4` (optional) |
| Zstd | 5 | `zstandard` (optional) |
| Oodle | 3 | Not supported (proprietary) |

**Related**: [IoStore](IoStore) · [Raw-Files](Raw-Files)
