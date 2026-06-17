# Component Generation

Generate React + TypeScript + Tailwind components from extracted Figma design specs, matching the proxyds component contract exactly.

**Contract:** `https://proxyds.netlify.app/remote-component-requirements.json`

Only generate components listed in the contract. Visual styling comes from Figma; the public API comes from the contract.

## Input

```json
{
  "componentName": "Button",
  "designSpec": {
    "componentName": "Button",
    "type": "COMPONENT_SET",
    "variants": []
  },
  "componentRequirements": {
    "componentKey": "Button",
    "props": []
  }
}
```

Extract `componentRequirements` from the contract entry where `componentKey === componentName`.

## Output

Return **strict JSON only**. No markdown, no code fences.

```json
{
  "componentName": "Button",
  "files": [
    { "path": "src/components/Button/Button.tsx", "content": "..." },
    { "path": "src/components/Button/Button.stories.tsx", "content": "..." },
    { "path": "src/components/Button/index.ts", "content": "..." }
  ]
}
```

If the model wraps output in markdown fences, strip them before parsing:

```javascript
if (raw.startsWith("```")) {
  raw = raw.replace(/^```json/, "").replace(/^```/, "").replace(/```$/, "").trim();
}
```

## Required files

Every component generates exactly three files:

```
src/components/<Component>/<Component>.tsx
src/components/<Component>/<Component>.stories.tsx
src/components/<Component>/index.ts
```

## Technology

Use: React, TypeScript, Tailwind CSS.

Do **not** use Material UI, Chakra, Ant Design, Radix, Shadcn, or any external UI library.

## Contract rules

The generated props type **must** match the contract exactly:

- Use every prop listed in the contract
- Do not invent props not in the contract
- Enum props use exactly the contract values
- Required contract props are required in TypeScript
- Optional contract props are optional in TypeScript
- Function props are typed as functions
- Boolean props are typed as boolean
- String props are typed as string
- Apply contract default values inside the component when useful

## Special mapping rules

| Contract prop | Implementation |
|---------------|----------------|
| `onPress` | Public callback prop; wire to native `onClick` internally for buttons |
| `onClick` | Only expose if explicitly in the contract |
| `label` | Render as visible text |
| `disabled` | Pass to native `disabled` attribute |
| `autoFocus` | Pass to native `autoFocus` attribute |
| `loading` | Show loading state; prevent activation when `true` |

## Styling rules

- Derive visual styling from the Figma `designSpec`
- Prefer Tailwind classes
- Use inline `style` only for arbitrary Figma values that Tailwind cannot express (e.g. `borderRadius: 67px`)
- Match colors, typography, spacing, border radius, borders, and sizing from variants

## State handling

Do **not** use `useState` to simulate hover, focus, or pressed states.

Use CSS pseudo-classes: `hover:`, `focus:`, `active:`, `disabled:`.

```tsx
// Bad
const [hovered, setHovered] = useState(false);

// Good
className="bg-primary hover:bg-primary-hover active:opacity-80"
```

## Storybook rules

Generate stories for:

- **Default**
- Every detected Figma variant (e.g. `State=Default`, `State=Hovered`, `State=Pressed`)

Storybook `args` must **only** use props from the contract. Include `argTypes` for contract props.

Example story names: `Default`, `Hovered`, `Pressed`, `Disabled`, `Loading`.

## Export rules

`index.ts` must re-export:

```typescript
export { default } from "./Button";
export type { ButtonProps } from "./Button";
```

## Accessibility

- Buttons use `<button>` elements
- Inputs use `<input>` elements
- Disabled states use native attributes
- Keyboard interaction works by default

## Federation compatibility

Components must be self-contained and importable through Module Federation. Do not assume application state.

## Error handling

If the design spec is incomplete:

- Use reasonable defaults for visuals
- Preserve the required component API from the contract
- Never omit required files

Generation should always succeed for contract-matched components.

## Example

See [examples/generated-button.json](../examples/generated-button.json) for a complete Button output aligned with the contract.
