# IoStore Container

A new container format introduced in UE5.3+, using dual-file structure of `.utoc` + `.ucas`.

## Core API

```python
with IoStoreReader("game.utoc", "game.ucas") as reader:
    data = reader.extract_path("/Game/Maps/Level1.uasset")
    files = reader.list_files()
```

## Key Structures

- **FIoChunkId** (12 bytes) — Chunk identifier
- **FIoOffsetAndSize** (10 bytes) — 40-bit offset + length

## EIoChunkType

| Value | Name | Description |
|-------|------|-------------|
| 1 | ExportBundleData | Export bundle data |
| 2 | BulkData | Bulk data |
| 6 | ContainerHeader | Container header |
| 10 | PackageStoreEntry | Package store entry |

## Comparison with PAK

| Feature | PAK | IoStore |
|---------|-----|---------|
| File Structure | Single file | Dual file (.utoc + .ucas) |
| Lookup | Dictionary/Linear | Perfect Hash O(1) |
| Multi-Partition | No | Yes |
| UE Version | UE4/UE5 | UE5.0+ |

**Related**: [PAK](PAK) · [Raw-Files](Raw-Files)
