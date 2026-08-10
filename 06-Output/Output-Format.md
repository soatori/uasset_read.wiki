# Output Format Specification

Both JSON and Markdown renderers receive `PackageIR` and produce output from the same data model. This document describes the output structure.

## Top-Level Fields (JSON)

```jsonc
{
  "$schema": "package.schema.json",           // only with --schema
  "status": { "status": "success", "message": null, "code": null },
  "metadata": {},
  "summary": { ... },                         // PackageHeaderIR
  "exports": [ ... ],                         // export object list
  "import_map": [ ... ],                      // import table entries
  "name_map": [ ... ],                        // name table entries
  "blueprint": { ... },                       // optional — BlueprintIR
  "variables": [ ... ],                       // optional — VariableIR list
  "decompiled_functions": [ ... ],            // optional — DecompiledFunctionIR list
  "execution_chains": [ ... ],                // optional — execution chain list
  "resolved_parent_assets": [ ... ],          // optional — resolved parent assets
  "inherited_blueprint_graphs": [ ... ],      // optional — inherited graphs
  "logic_sources": { ... },                   // optional — logic source metadata
  "errors": [ ... ],                          // optional — error messages
  "warnings": [ ... ],                        // warning messages
  "diagnostics": [ ... ],                     // structured diagnostics
  "statistics": { ... },                      // parse statistics
  "anim_blueprint": { ... },                  // optional — AnimBlueprintIR
  "anim_sequence": { ... },                   // optional — AnimSequenceIR
  "anim_montage": { ... },                    // optional — AnimMontageIR
  "debug": { ... },                           // optional — hex view (debug mode only)
  "function_graphs": [ ... ]                  // optional — with --function-graphs
}
```

## Status

```jsonc
"status": {
  "status": "success",       // "success" | "partial" | "failed"
  "message": null,           // human-readable status message
  "code": null               // error code string
}
```

## Summary (Package Header)

| Field | Type | Description |
|-------|------|-------------|
| `package_name` | string | Asset path (e.g. `"Blueprint'/Game/BP_MyClass.BP_MyClass'"`) |
| `package_class` | string | Package class name |
| `package_flags` | int | Raw package flags bitmask |
| `package_flags_decoded` | string[] | Decoded flag names |
| `total_export_count` | int | Number of exports in file |
| `total_import_count` | int | Number of imports in file |
| `ue_version` | string | Engine version (e.g. `"5.4.4"`) |
| `saved_hash` | string | Saved hash hex (or null) |
| `total_properties` | int | Total property count |
| `total_name_entries` | int | Total name table entries |

## Exports

Each export object:

| Field | Type | Description |
|-------|------|-------------|
| `object_name` | string | Export object name |
| `object_class` | string | Class name (e.g. `"BlueprintGeneratedClass"`) |
| `serial_size` | int | Serialized data size |
| `asset_class` | string | Asset class (debug mode or when non-null) |
| `parent_class` | string | Parent class (debug mode or when non-null) |
| `properties` | array | Property list |
| `graphs` | array | Graph list (blueprint exports only) |
| `parse_status` | string | Non-`"success"` status (omitted when success) |
| `fallback_reason` | string | Fallback reason (if any) |
| `error_message` | string | Error message (if any) |
| `asset_type_data` | object | Asset type metadata (if any) |

### Properties

Each property:

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Property name |
| `type` | string | Property type (e.g. `"ObjectProperty"`, `"StructProperty"`) |
| `value` | any | Property value (type-dependent) |
| `array_index` | int | Array index (omitted when `-1` in standard mode) |
| `guid` | string | Property GUID (if present) |

### Graphs

Each graph:

| Field | Type | Description |
|-------|------|-------------|
| `graph_name` | string | Graph display name |
| `graph_guid` | string | 32-char lowercase hex GUID |
| `execution_chains` | string[][] | Execution chain arrays (node GUID sequences) |
| `graph_type` | string | Graph type (if present) |
| `nodes` | array | Node list |
| `subgraphs` | array | Recursive subgraphs |

### Nodes

Each node:

| Field | Type | Description |
|-------|------|-------------|
| `node_guid` | string | 32-char lowercase hex GUID |
| `node_class` | string | Node class (e.g. `"K2Node_Event"`, `"K2Node_CallFunction"`) |
| `pins` | array | Pin list |
| `node_comment` | string | Comment text (debug mode or non-null) |
| `execution_flow` | string[] | Execution flow pin GUIDs (debug mode or non-empty) |
| `macro_expansion` | string | Macro expansion reference (if present) |
| `input_action_path` | string | Enhanced Input action path (if present) |
| `trigger_events` | array | Enhanced Input trigger events (if present) |
| `event_type` | string | Enhanced Input event type (if present) |

### Pins

Each pin:

| Field | Type | Description |
|-------|------|-------------|
| `pin_name` | string | Pin display name |
| `linked_to` | string[] | Connected pin GUIDs |
| `direction` | string | `"EGPD_Input"` or `"EGPD_Output"` |
| `pin_category` | string | Type category (`"bool"`, `"int"`, `"float"`, `"object"`, `"struct"`, `"exec"`, etc.) |
| `container_type` | string | Container type (`"None"`, `"Array"`, `"Set"`, `"Map"`); omitted when `"None"` in standard mode |
| `default_value` | string | Default value (debug mode or non-empty) |
| `pin_subcategory` | string | Pin subtype (debug mode or non-empty) |
| `pin_subcategory_object` | string | Resolved subcategory object name (if present) |
| `is_reference` | bool | Pass by reference (debug or true) |
| `is_const` | bool | Immutable constant (debug or true) |
| `is_weak_pointer` | bool | Weak pointer (debug or true) |
| `is_uobject_wrapper` | bool | UObject wrapper (debug or true) |
| `is_map_key` | bool | Map key pin (if true) |
| `is_map_value` | bool | Map value pin (if true) |
| `map_key_pin_category` | string | Map key pin category (for Map containers) |
| `map_key_pin_subcategory` | string | Map key pin subcategory (for Map containers) |
| `map_key_pin_subcategory_object` | string | Map key subcategory object (for Map containers) |

## Import Map

| Field | Type | Description |
|-------|------|-------------|
| `index` | int | Import index |
| `class_package` | string | Source package path |
| `class_name` | string | Class name |
| `object_name` | string | Object name |

## Blueprint (Optional)

| Field | Type | Description |
|-------|------|-------------|
| `parent_class` | string | Parent Blueprint class |
| `description` | string | Blueprint description |
| `interfaces` | array | Implemented interfaces |
| `functions` | array | Blueprint function list |
| `events` | array | Blueprint event list |
| `components` | array | Component list |

### Blueprint Functions

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Function name |
| `return_type` | string | Return type |
| `parameters` | array | Parameter list |
| `function_flags` | int | Raw function flags |
| `implementation_status` | string | `"decompiled"` / `"graph_only"` / `"metadata_only"` / `"missing"` |
| `implementation` | object | Implementation association |
| `function_graph` | object | Function graph data |
| `access_specifier` | string | `"Public"` (default, omitted) / `"Protected"` / `"Private"` |
| Boolean flags | bool | `is_pure`, `is_blueprint_callable`, `is_const`, `is_static`, `is_net`, `is_net_reliable`, `is_blueprint_private` (omitted when false) |

### Blueprint Events

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Event name |
| `event_type` | string | Event type |
| `parameters` | array | Parameter list |
| `is_override` | bool | Override flag |
| `override_parent_class` | string | Parent class being overridden |
| `override_parent_event` | string | Parent event being overridden |
| `is_interface_event` | bool | Interface event flag |
| `interface_class` | string | Source interface class |
| Boolean flags | bool | `is_net`, `is_net_multicast`, `is_replicated`, `is_cosmetic`, `is_static` (omitted when false) |

## Variables (Optional)

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Variable name |
| `type` | string | Variable type |
| `kind` | string | Variable kind |
| `default_value` | any | Default value |
| `guid` | string | Variable GUID |
| `category` | string | Category |
| `property_flags` | int | Property flags |
| `replication_condition` | string | Replication condition |
| `rep_notify_func` | string | Replication notify function |
| `friendly_name` | string | Display name |
| `metadata` | object | Variable metadata |
| `flags_labels` | string[] | Decoded flag labels |
| `edit_condition` | string | Edit condition expression |
| Boolean flags | bool | `is_edit_anywhere`, `is_visible_anywhere`, `is_blueprint_read_only`, `is_transient`, `is_replicated`, `is_rep_notify`, `is_expose_on_spawn`, `is_save_game` (omitted when false) |

## Decompiled Functions (Optional)

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Function name |
| `signature` | string | C++ signature |
| `cpp_code` | string | Decompiled C++ body |
| `parameters` | array | Parameter list |
| `return_type` | string | Return type |
| `local_variables` | array | Recovered local variables |
| `bytecode_status` | string | Bytecode parse status |
| `translation_status` | string | Translation status |
| `bytecode_source` | string | Bytecode source identifier |
| `logic_source` | string | Logic source (e.g. `"current_asset"`, `"parent_asset"`) |
| `warnings` | string[] | Translation warnings |
| `fallback_reasons` | string[] | Degradation reasons |
| `bytecode_confidence` | string | Confidence level (omitted when `"verified"`) |
| `error_code` | string | Error code (if any) |
| `error_message` | string | Error message (if any) |
| `error_context` | any | Error context (if any) |
| `script_metrics` | object | Script metrics (if present) |

### Script Metrics

| Field | Type | Description |
|-------|------|-------------|
| `bytecode_buffer_size` | int | Bytecode buffer size |
| `serialized_script_size` | int | Serialized script size |
| `serialized_bytes_consumed` | int | Bytes consumed from serialized data |
| `bytecode_bytes_consumed` | int | Bytes consumed from bytecode |

## Diagnostics

Each diagnostic entry:

| Field | Type | Description |
|-------|------|-------------|
| `severity` | string | `"critical"` / `"error"` / `"warning"` / `"info"` |
| `code` | string | Diagnostic code (structured diagnostics) |
| `stage` | string | Parse stage |
| `fallback` | string | Fallback identifier |
| `message` | string | Human-readable message |
| `count` | int | Aggregated count (when folded) |

### Legacy Diagnostics (Folded)

When multiple diagnostics share the same `(kind, field)` pattern, they are folded:

| Field | Type | Description |
|-------|------|-------------|
| `kind` | string | Diagnostic kind |
| `field` | string | Field path |
| `error` | string | Original error message |
| `error_pattern` | string | Error pattern (numbers replaced with `{n}`) |
| `count` | int | Number of folded entries |
| `pos_range` | object | `{min, max}` byte position range |

## Statistics

| Field | Type | Description |
|-------|------|-------------|
| `total_exports_in_table` | int | Exports declared in file header |
| `exports_parsed` | int | Successfully parsed exports |
| `exports_built` | int | Successfully built IR exports |
| `exports_rendered` | int | Exports in final output |
| `exports_omitted` | int | Total omitted exports |
| `omitted_by_reason` | object | Breakdown: `export_table_parse_failed`, `ir_build_failed`, `editor_filtered`, `corrupted_serial_size` |

## Animation Data (Optional)

### AnimBlueprint

| Field | Type | Description |
|-------|------|-------------|
| `target_skeleton` | string | Target skeleton path |
| `baked_state_machines` | array | State machine list |
| `anim_notifies` | array | Animation notify list |
| `sync_group_names` | string[] | Sync group names |
| `graph_asset_player_info` | object | Graph asset player info |
| `graph_blend_options` | object | Graph blend options |
| `anim_node_data` | array | Anim node data entries |

### AnimSequence

| Field | Type | Description |
|-------|------|-------------|
| `target_skeleton` | string | Target skeleton path |
| `additive_anim_type` | string | Additive animation type |
| `sequence_length` | float | Sequence length in seconds |
| `rate_scale` | float | Playback rate scale |
| `notifies` | array | Animation notify list |
| `float_curve_names` | string[] | Float curve names |
| `has_compressed_data` | bool | Compressed data flag |

### AnimMontage

| Field | Type | Description |
|-------|------|-------------|
| `blend_mode_in` | string | Blend-in mode |
| `blend_mode_out` | string | Blend-out mode |
| `blend_in_option` | string | Blend-in option |
| `blend_out_option` | string | Blend-out option |
| `sync_group` | string | Sync group name |
| `rate_scale` | float | Playback rate scale |
| `composite_sections` | string[] | Composite section list |
| `slot_anim_tracks` | string[] | Slot anim track list |
| `branching_point_markers` | string[] | Branching point markers |
| `notifies` | array | Animation notify list |
| `float_curve_names` | string[] | Float curve names |

## Markdown Output Structure

The Markdown renderer produces a human-readable document with the following sections:

### Section Order

1. **Title** — Asset name from `package_name`
2. **Asset Overview** — Package, Class, Flags, Exports, Imports, UE Version
3. **Status** — Errors/warnings (only when non-success)
4. **Opaque Classes** — Count by class (if any)
5. **Blueprint Details** — Parent class, description, interfaces, variable/component counts
6. **Component Hierarchy** — Mermaid `graph TD` diagram + component table with transforms
7. **Input Action Bindings** — Enhanced Input action table
8. **Exports** — Blueprint export table (name, class, size, property count)
9. **Graph: {name}** — Per-graph: node count, execution chains, subgraphs, Mermaid flowchart
10. **Properties** — Property table per export (name, type, truncated value)
11. **Event Graph** — Per-event: C++ signature/code block, execution chain
12. **Functions** — Per-function: signature, parameter table, local variables, script metrics, C++ code
13. **Variables** — Variable table (name, type, default value)
14. **Asset Registry Data** — Asset tags table
15. **Animation Blueprint** — State machines, notifies, blend options
16. **Animation Sequence** — Length, rate, notifies, curves
17. **Animation Montage** — Blend modes, sections, tracks, notifies
18. **Diagnostics** — Grouped by severity with icons

### Mermaid Diagrams

Graph flowcharts use `graph TD` with:
- Node GUIDs (first 8 chars) as node IDs
- Node comment or class name as labels
- Pin-to-node mapping for edge resolution
- Subgraph nesting for hierarchical graphs

### Provenance Warnings

Functions with non-`"verified"` confidence show a warning block:

```markdown
> [!WARNING]
> Function body provenance: status=..., translation=..., source=..., logic=..., confidence=..., error=..., reasons=...
```

**Related**: [Renderers](Renderers) · [CLI](CLI) · [IR](../02-Architecture/IR)
