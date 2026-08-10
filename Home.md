# uasset_read Wiki

> Python parser for Unreal Engine `.uasset` files — v0.5.5

## Getting Started

- [[Overview]] — Project positioning, core capabilities, version history
- [[Quick-Start]] — Installation, CLI, Python API
- [[Constraints]] — Key limitations and requirements

## Architecture

- [[Pipeline]] — Full parsing pipeline (FArchive → Parsers → Linker → IR → Renderers)
- [[FArchive]] — Binary reader layer
- [[IR]] — Intermediate representation (PackageIR / ExportIR / GraphIR)

## Core Modules

- [[Parsers]] — 40+ property type parsers
- [[Serializers]] — Package summary, import/export maps, PropertyTag
- [[Models]] — Data models (UEdGraph / Node / Pin / ParseResult)
- [[Exceptions]] — Exception hierarchy

## Advanced Features

- [[Blueprint]] — Blueprint variable/transform/component/metadata extraction
- [[Graph]] — Execution/data flow tracing and chain building
- [[Kismet]] — Kismet bytecode decompilation pipeline, UFunction script reader
- [[Linker]] — Package linker (two-phase object graph reconstruction)
- [[CPP-Generator]] — C++ skeleton generation

## Container Systems

- [[PAK]] — .pak file format (FPakInfo / FPakEntry / compression / encryption)
- [[IoStore]] — IoStore container support
- [[Raw-Files]] — JSON/INI/LocRes/Audio raw file parsing

## Output

- [[CLI]] — Complete CLI reference
- [[Renderers]] — Renderer architecture (IRenderer ABC / registry)
- [[Formatters]] — Deprecated formatters (migration guide)

## Developer Guide

- [[Contributing]] — Development standards, Git workflow, CodeGraph usage
- [[Testing]] — Test guide, markers, quantity limits
- [[Public-API]] — Complete public API reference (~400 symbols)
- [[UE-Reference]] — UE source code reference guide
