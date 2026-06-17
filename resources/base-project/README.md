# Base Project Templates

Reusable scaffolding for generated Storybook design systems. Copy these files into `projects/<designSystem>/` and replace placeholders.

## Placeholders

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{{DESIGN_SYSTEM}}` | Federation name and folder slug | `acme-ui` |
| `{{PROJECT_NAME}}` | Display name in `main.tsx` | `Acme UI` |
| `{{REPO_NAME}}` | Base path segment for Vite `base` | `component-platform` |
| `{{COMPONENT_EXPOSES}}` | Federation `exposes` object (indented JSON) | see below |
| `{{REMOTE_COMPONENT_MANIFEST}}` | Full manifest JSON body | see below |
| `{{FEDERATION_ENTRY_NAME}}` | Component name in federation entry template | `Button` |

## Federation exposes example

For components `Button` and `Input`:

```json
{
  "./Button": "./src/federation/Button.ts",
  "./Input": "./src/federation/Input.ts"
}
```

## Remote component manifest example

```json
{
  "schemaVersion": 1,
  "components": [
    {
      "componentKey": "Button",
      "remoteModule": "./Button",
      "contractVersion": 1
    }
  ]
}
```

Build manifest entries from the proxyds contract for every generated component.

## Files

| Template | Output path |
|----------|-------------|
| `package.json.template` | `package.json` |
| `index.html` | `index.html` |
| `src/main.tsx.template` | `src/main.tsx` |
| `src/index.css` | `src/index.css` |
| `vite.config.ts.template` | `vite.config.ts` |
| `.storybook/main.ts` | `.storybook/main.ts` |
| `.storybook/preview.ts` | `.storybook/preview.ts` |
| `public/remote-component-manifest.json.template` | `public/remote-component-manifest.json` |
| `src/federation/Component.ts.template` | `src/federation/<Name>.ts` (one per component) |
