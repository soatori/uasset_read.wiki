# Property Parsers

`parsers/` contains 40+ property type parsers, a dispatcher, a custom property registry, and class-level serialization strategy.

## Architecture

```
parsers/
├── __init__.py                    # Module exports
├── property_parser.py             # Core property parse dispatch
├── property_types.py              # Property type definitions
├── custom_properties.py           # Custom property handler registry
├── class_registry.py              # Per-class handler registry
├── class_serialization_strategy.py # Class-level serialization strategy
├── class_specific_skip.py         # Class-specific skip logic
├── asset_registry_parser.py       # AssetRegistry tag parser
├── binary_or_native_handlers.py   # Binary/native property serialization
├── utils.py                       # Shared utilities
└── asset_types/                   # 30+ specialized asset type parsers
    ├── niagara_node.py            # Niagara node pin decoding (#521 #525)
    └── ...
```

## Basic Type Parsers

| Parser | Type |
|--------|------|
| `parse_bool_property` | Boolean |
| `parse_int_property` | Integer (int8/int16/int32/int64) |
| `parse_uint16_property` | UInt16 |
| `parse_uint32_property` | UInt32 |
| `parse_uint64_property` | UInt64 |
| `parse_float_property` | Float |
| `parse_double_property` | Double |
| `parse_str_property` | FString |
| `parse_name_property` | FName |
| `parse_utf8_str_property` | UTF-8 string |
| `parse_ansi_str_property` | ANSI string |
| `parse_guid_property` | GUID |

## Object Reference Parsers

| Parser | Type |
|--------|------|
| `parse_object_property` | UObject reference |
| `parse_soft_object_property` | SoftObjectPath |
| `parse_weak_object_property` | TWeakObjectPtr |
| `parse_lazy_object_property` | TLazyObjectPtr |
| `parse_class_property` | TSubclassOf |
| `parse_soft_class_property` | TSoftClassPtr |
| `parse_asset_object_property` | FAssetObject |
| `parse_interface_property` | TScriptInterface |
| `parse_field_path_property` | FFieldPath |

## Compound Type Parsers

| Parser | Type |
|--------|------|
| `parse_array_property` | TArray |
| `parse_struct_property` | UScriptStruct |
| `parse_map_property` | TMap |
| `parse_set_property` | TSet |
| `parse_enum_property` | Enum |

## Special Type Parsers

| Parser | Type |
|--------|------|
| `parse_text_property` | FText |
| `parse_delegate_property` | Delegate |
| `parse_multicast_delegate_property` | Multicast delegate |
| `parse_multicast_inline_delegate_property` | Inline multicast |
| `parse_multicast_sparse_delegate_property` | Sparse multicast |
| `parse_optional_property` | TOptional |

## Verse Type Parsers

| Parser | Type |
|--------|------|
| `parse_verse_string_property` | Verse string |
| `parse_verse_class_property` | Verse class |
| `parse_verse_function_property` | Verse function |
| `parse_verse_dynamic_property` | Verse dynamic |
| `parse_verse_cell_property` | Verse cell |
| `parse_verse_value_property` | Verse value |

## Custom Property Registry

```python
from uasset_read.parsers import register_custom_property, handle_custom_property

# Register a custom handler
register_custom_property("MyCustomType", my_handler)

# Handle via registry
result = handle_custom_property(context)
```

**Related**: [Serializers](Serializers) · [Models](Models)
