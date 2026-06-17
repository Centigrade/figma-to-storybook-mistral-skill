# Figma Extraction

How to fetch a Figma file, match components against the proxyds contract, and extract design specs for generation.

## Prerequisites

- `FIGMA_ACCESS_TOKEN` environment variable
- `figmaFileKey` from the Figma file URL: `https://www.figma.com/file/<figmaFileKey>/...`
- Loaded component contract from `https://proxyds.netlify.app/remote-component-requirements.json`

## Step 1: Fetch file

```bash
curl -s -H "X-Figma-Token: $FIGMA_ACCESS_TOKEN" \
  "https://api.figma.com/v1/files/<figmaFileKey>"
```

The response root node is `document`. Walk its tree recursively.

## Step 2: Match components

Only process Figma nodes of type `COMPONENT` or `COMPONENT_SET` whose name matches a `componentKey` from the contract.

### Name normalization

```javascript
function normalizeName(name) {
  return String(name ?? "")
    .toLowerCase()
    .replace(/[^a-z0-9]/g, "");
}
```

### Matching rule

For each Figma node name, check if the normalized name **includes** the normalized `componentKey`:

```javascript
function matchComponent(name, allowedKeys) {
  const normalized = normalizeName(name);
  for (const componentKey of allowedKeys) {
    if (normalized.includes(normalizeName(componentKey))) {
      return componentKey;
    }
  }
  return null;
}
```

Example: Figma node `"Primary Button"` matches contract key `"Button"`.

### Deduplication

When multiple nodes match the same `componentKey`, prefer `COMPONENT_SET` over `COMPONENT`:

```javascript
const deduped = Object.values(
  matched.reduce((acc, item) => {
    if (!acc[item.componentName] || item.figmaType === "COMPONENT_SET") {
      acc[item.componentName] = item;
    }
    return acc;
  }, {})
);
```

### Match output shape

```json
{
  "figmaNodeId": "123:456",
  "figmaName": "Button",
  "figmaType": "COMPONENT_SET",
  "componentName": "Button",
  "variants": { "...componentPropertyDefinitions..." }
}
```

## Step 3: Fetch node details

For each matched `figmaNodeId`:

```bash
curl -s -H "X-Figma-Token: $FIGMA_ACCESS_TOKEN" \
  "https://api.figma.com/v1/files/<figmaFileKey>/nodes?ids=<figmaNodeId>"
```

## Step 4: Extract design spec

For each node in the response, build a `designSpec` from the document tree.

### Variant extraction

Collect child nodes with `type === "COMPONENT"` as variants. For each variant:

| Field | Source |
|-------|--------|
| `name` | `variantNode.name` (e.g. `State=Default`) |
| `label` | First nested `TEXT` node characters, fallback to component name |
| `width`, `height` | `absoluteBoundingBox` |
| `padding` | `paddingLeft/Right/Top/Bottom` |
| `borderRadius` | `cornerRadius` |
| `backgroundColor` | First fill, converted to CSS rgba |
| `borderColor` | First stroke, converted to CSS rgba |
| `borderWidth` | `strokeWeight` if strokes exist, else `0` |
| `textColor` | First fill of the text node |
| `fontSize` | Text node `style.fontSize` |
| `fontWeight` | Text node `style.fontWeight` |
| `lineHeight` | Text node `style.lineHeightPx` |

### Color conversion

```javascript
function rgbaToCss(fill) {
  const color = fill?.color;
  if (!color) return null;
  const r = Math.round(color.r * 255);
  const g = Math.round(color.g * 255);
  const b = Math.round(color.b * 255);
  const a = fill.opacity ?? color.a ?? 1;
  return `rgba(${r}, ${g}, ${b}, ${a})`;
}
```

### Finding text nodes

Recursively search children for the first `type === "TEXT"` node.

### Design spec output shape

```json
{
  "componentName": "Button",
  "figmaNodeId": "123:456",
  "designSpec": {
    "componentName": "Button",
    "type": "COMPONENT_SET",
    "properties": {},
    "variants": [
      {
        "name": "State=Default",
        "label": "Button",
        "width": 107,
        "height": 46,
        "padding": { "left": 10, "right": 10, "top": 10, "bottom": 10 },
        "borderRadius": 67,
        "backgroundColor": "rgba(37, 18, 157, 1)",
        "textColor": "rgba(255, 255, 255, 1)",
        "fontSize": 18,
        "fontWeight": 300,
        "lineHeight": 26
      }
    ]
  }
}
```

See [examples/button-design-spec.json](../examples/button-design-spec.json).

## Limitations

- Only top-level visual properties are extracted (no auto-layout gap, shadows, or nested component overrides).
- Single text node per variant; complex multi-label components may need manual refinement.
- Matching is name-based; Figma components must include the contract `componentKey` in their name.

## Next step

Pass each `{ componentName, designSpec }` pair plus the matching contract entry to [component-generation.md](component-generation.md).
