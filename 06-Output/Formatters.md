# Formatters (Deprecated)

> The `formatters/` directory has been emptied since v0.5.0. All formatting functionality has migrated to the `renderers/` system.

## Deprecation Notice

In the 0.4.1 IR architecture, formatters were called internally by renderers. In the current version, the `formatters/` directory contains no Python files.

**Recommended usage**:

```python
# Via core API
output = parse_single("file.uasset", format="json")
output = parse_single("file.uasset", format="markdown")

# Via renderers directly
from uasset_read.renderers import get_renderer
renderer = get_renderer("json")
output = renderer.render(ir, options)
```

**Related**: [Renderers](Renderers) · [CLI](CLI)
