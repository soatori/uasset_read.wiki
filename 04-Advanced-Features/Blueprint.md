# Blueprint Parsing

**Module path**: `blueprint/`

Extracts blueprint variables, transforms, components, and metadata.

## Core API

### extract_blueprint_variables

```python
extract_blueprint_variables(properties: List[PropertyValue]) -> List[BlueprintVariable]
```

### extract_blueprint_metadata

```python
extract_blueprint_metadata(export, archive, import_map, export_map, name_map, summary, linker, graphs) -> Tuple[BlueprintMetadata, str]
```

### parse_component_transform

```python
parse_component_transform(properties: List[PropertyValue]) -> Dict[str, Any]
```

## Variable Extraction

- **Primary path**: Parse `FBPVariableDescription` from `UBlueprint.NewVariables`
- **Fallback path**: Infer types by iterating properties

## Components

```python
extract_components(export_map, import_map) -> List[Dict]
extract_component_transforms(export_properties, component_name) -> Dict
```

**Related**: [Graph](Graph) · [Kismet](Kismet)
