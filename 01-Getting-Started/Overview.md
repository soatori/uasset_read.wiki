# Project Overview

> **uasset_read** is a pure Python parser for Unreal Engine `.uasset` files, enabling AI agents and developers to read blueprints, asset data, and graph structures without launching the UE editor. It focuses on **uncooked/editor-saved** assets.

## Basic Information

| Item | Details |
|------|---------|
| Version | `0.5.5` · Python 3.10+ · Zero runtime dependencies |
| Build System | Direct script (`python run.py`) · src layout |
| Source Files | 188+ Python files across 22+ subpackages |
| Supported Assets | 30 specialized asset types + Blueprint/Map general parsing |
| Containers | Filesystem / PAK / IoStore |

## Core Capabilities

- **Binary Parsing** — Complete FArchive serialization pipeline, byte-order swapping, mmap large file optimization
- **Blueprint Extraction** — Variables, transforms, components, metadata, execution flow, data flow
- **Kismet Decompilation** — Bytecode → AST → C++ code translation, structured control flow with CFG analysis
- **UFunction Script Reader** — Serialized UFunction script decoding with versioned FField layouts (#77)
- **Object Linker** — Two-phase object graph reconstruction, cross-package reference resolution
- **IR Intermediate Representation** — Unified data structure layer (PackageIR/ExportIR/GraphIR/NodeIR/PinIR)
- **Renderer System** — 2 auto-registered renderers (JSON/Markdown), dispatched via RENDERER_REGISTRY
- **Container Support** — PAK (AES decryption, LZ4/Zstd compression), IoStore containers
- **Core API** — `parse_single`, `parse_batch`, `diff_single`, `list_formats` pure function entry points

## Architecture Evolution

| Version | Architecture | Description |
|---------|-------------|-------------|
| ≤ 0.3.8 | ParseResult → Exporter → Output | Exporters access ParseResult directly |
| 0.4.1 | ParseResult → IR Builder → PackageIR → Renderers → Output | IR layer introduced |
| 0.5.0 | Core/Extras layered architecture | Streamlined public API |
| **0.5.5** | Pipeline consolidation + UFunction reader | Pipeline core consolidation (#458), UFunction script reader (#77) |

## Key Constraints

- **Uncooked/editor-saved assets only** — Cooked assets have their graph data stripped
- **Read-only** — Parsing only, no modification or writing
- **Zero runtime dependencies** — No third-party packages in dependencies
- **Must reference UE source code** — Format understanding traced back to UE C++ source

**Related**: [Quick-Start](Quick-Start) · [Constraints](Constraints) · [Pipeline](../02-Architecture/Pipeline)
