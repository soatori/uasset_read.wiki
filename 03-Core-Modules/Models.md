# Data Models

`models/` contains all data structures used across the parsing pipeline.

## Graph Models

| Model | Description |
|-------|-------------|
| `UEdGraph` | Blueprint graph |
| `UEdGraphNode` | Graph node |
| `UEdGraphPin` | Graph pin |
| `FEdGraphPinType` | Pin type structure |
| `FMemberReference` | Member reference |

## Node Types

| Type | Description |
|------|-------------|
| `K2NodeCallFunction` | Function call node |
| `K2NodeEvent` | Event node |
| `K2NodeKnot` | Knot (reroute) node |
| `EdGraphNodeComment` | Comment node |
| `K2NodeEnhancedInputAction` | Enhanced input action node |
| `K2NodeFunctionEntry` | Function entry node |

## Parse Results

| Model | Description |
|-------|-------------|
| `ParseResult` | Core parse result container |
| `StatusInfo` | Status information |
| `ExportParseStatus` | Export-level parse status enum |
| `FallbackReason` | Reason for fallback parsing |

## Blueprint Models

| Model | Description |
|-------|-------------|
| `BlueprintMetadata` | Blueprint metadata |
| `BlueprintVariable` | Blueprint variable |
| `BlueprintFunction` | Blueprint function |
| `BlueprintEvent` | Blueprint event |
| `FunctionParameter` | Function parameter |
| `MulticastDelegate` | Multicast delegate |

## Property Models

| Model | Description |
|-------|-------------|
| `PropertyTag` | Property tag |
| `PropertyValue` | Property value base class |
| `StructValue` | Struct value |
| `MapValue` | Map value |
| `SetValue` | Set value |
| `EnumValue` | Enum value |
| `TextValue` | Text value |
| `DelegateValue` | Delegate value |
| `SoftObjectPathValue` | Soft object path value |

## Transform Models

| Model | Description |
|-------|-------------|
| `VectorValue` | 3D vector (X, Y, Z) |
| `RotatorValue` | Rotation (Pitch, Yaw, Roll) |
| `ScaleValue` | Scale (X, Y, Z) |

**Related**: [Parsers](Parsers) · [Serializers](Serializers) · [IR](../02-Architecture/IR)
