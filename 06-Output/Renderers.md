# Renderer System

Renderers receive `PackageIR` (Intermediate Representation) without directly accessing `ParseResult`, achieving complete decoupling between parsing and output.

## Architecture

```
ParseResult → build_package_ir() → PackageIR → Renderer → Output String
                                          ↓
                                  RENDERER_REGISTRY
                                  ├── json
                                  └── markdown
```

## Core Classes

### IRenderer

```python
class IRenderer(ABC):
    @abstractmethod
    def render(self, ir: PackageIR, options: RenderOptions) -> str:
        """Render PackageIR to a string."""

    @property
    @abstractmethod
    def format_name(self) -> str:
        """The format name handled by this renderer."""
```

### RenderOptions

```python
@dataclass
class RenderOptions:
    verbose: bool = False
    include_schema: bool = False
    include_function_graphs: bool = False
    linker_result: LinkerParseResult | None = None
```

### Registry

```python
RENDERER_REGISTRY: dict[str, type[IRenderer]] = {}

def register_renderer(format_name: str, renderer_class: type[IRenderer]) -> None:
    """Register a renderer."""

def get_renderer(format_name: str) -> IRenderer:
    """Get a renderer instance."""

def list_formats() -> list[str]:
    """Return all registered format names."""
```

## Registered Renderers

| Format | Class | File | Description |
|--------|-------|------|-------------|
| `json` | `JSONRenderer` | `json_renderer.py` | Structured JSON output |
| `markdown` | `MarkdownRenderer` | `markdown_renderer.py` | Markdown + Mermaid |

## Usage

### Via Core API (Recommended)

```python
from uasset_read import parse_single, list_formats

output = parse_single("MyBlueprint.uasset", format="json")
print(list_formats())  # ['json', 'markdown']
```

### Direct Renderer Usage

```python
from uasset_read.renderers import get_renderer, list_formats
from uasset_read.renderers.base import RenderOptions
from uasset_read.ir_builder import build_package_ir
from uasset_read import parse_uasset

result = parse_uasset("MyBlueprint.uasset")
ir = build_package_ir(result)
renderer = get_renderer("markdown")
options = RenderOptions(verbose=True)
output = renderer.render(ir, options)
```

## Auto-Registration

Renderers are automatically registered on import:

```python
# src/uasset_read/renderers/__init__.py
from . import json_renderer        # Auto-registers "json"
from . import markdown_renderer    # Auto-registers "markdown"
```

**Related**: [IR](../02-Architecture/IR) · [CLI](CLI)
