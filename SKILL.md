---
name: figma-to-storybook
description: >-
  Generates a local React + TypeScript + Tailwind Storybook design system from a
  Figma file, matching the proxyds component contract. Use when converting Figma
  components to Storybook, scaffolding a Module Federation design system, or
  when the user mentions figma-to-storybook, Figma file keys, or remote component
  requirements.
user-invocable: true
allowed-tools:
  - read_file
  - write_file
  - list_dir
  - shell
---

# Figma to Storybook

Generate a local React + TypeScript + Tailwind design system with Storybook and Module Federation from a Figma file.

## Inputs

| Input | Description |
|-------|-------------|
| `projectName` | Human-readable name (e.g. `Acme UI`) |
| `designSystem` | Slug for output folder and federation name (e.g. `acme-ui`) |
| `figmaFileKey` | Figma file key from the file URL |

## Environment

Read `FIGMA_ACCESS_TOKEN` from the environment. Never hardcode tokens or commit them.

```bash
export FIGMA_ACCESS_TOKEN="figd_..."
```

See [`.env.example`](.env.example). Copy to `.env` locally; `.env` is gitignored.

## Output location

Write the generated project to:

```
<outputDir>/projects/<designSystem>/
```

Default `outputDir` is the current working directory unless the user specifies otherwise.

## Workflow

Copy this checklist and track progress:

```
- [ ] 1. Load component contract
- [ ] 2. Validate FIGMA_ACCESS_TOKEN
- [ ] 3. Fetch Figma file
- [ ] 4. Match components
- [ ] 5. Extract design specs
- [ ] 6. Generate components
- [ ] 7. Apply base project resources
- [ ] 8. Configure federation
- [ ] 9. Write files locally
- [ ] 10. Validate output
```

### 1. Load component contract

Fetch: `https://proxyds.netlify.app/remote-component-requirements.json`

Only generate components whose `componentKey` appears in this contract.

### 2. Validate token

Stop with a clear error if `FIGMA_ACCESS_TOKEN` is missing.

### 3. Fetch Figma file

```bash
curl -s -H "X-Figma-Token: $FIGMA_ACCESS_TOKEN" \
  "https://api.figma.com/v1/files/<figmaFileKey>"
```

For each matched component, fetch node details:

```bash
curl -s -H "X-Figma-Token: $FIGMA_ACCESS_TOKEN" \
  "https://api.figma.com/v1/files/<figmaFileKey>/nodes?ids=<figmaNodeId>"
```

See [docs/figma-extraction.md](docs/figma-extraction.md) for matching and spec extraction rules.

### 4–5. Match and extract

Follow [docs/figma-extraction.md](docs/figma-extraction.md). Produce one `designSpec` per matched component.

### 6. Generate components

For each matched component, generate strict JSON output per [docs/component-generation.md](docs/component-generation.md).

Input per component:

```json
{
  "componentName": "Button",
  "designSpec": { "...": "..." },
  "componentRequirements": { "...": "contract entry for this componentKey..." }
}
```

Parse AI output: strip markdown fences if present, `JSON.parse`, extract `files[]`.

Reference example: [examples/generated-button.json](examples/generated-button.json).

### 7. Apply base project resources

Copy templates from [resources/base-project/](resources/base-project/) and substitute placeholders:

| Placeholder | Value |
|-------------|-------|
| `{{DESIGN_SYSTEM}}` | `designSystem` input |
| `{{PROJECT_NAME}}` | `projectName` input |
| `{{REPO_NAME}}` | `component-platform` (default base path segment) |
| `{{COMPONENT_EXPOSES}}` | JSON object of federation exposes |
| `{{REMOTE_COMPONENT_MANIFEST}}` | Generated manifest JSON |
| `{{FEDERATION_ENTRY_NAME}}` | Per-component name in federation templates |

See [resources/base-project/README.md](resources/base-project/README.md).

### 8. Configure federation

For each generated component `Name`:

- Create `src/federation/Name.ts` from [resources/base-project/src/federation/Component.ts.template](resources/base-project/src/federation/Component.ts.template)
- Add expose entry: `"./Name": "./src/federation/Name.ts"`
- Include matching entry in `public/remote-component-manifest.json`

### 9. Write files locally

Write all base project files and generated component files under `projects/<designSystem>/`.

Do not commit to GitHub or trigger deploy workflows — that is out of scope for this skill.

### 10. Validate output

After writing, verify:

- [ ] Every contract-matched component has `.tsx`, `.stories.tsx`, and `index.ts`
- [ ] Props types match the contract exactly
- [ ] `package.json`, `vite.config.ts`, Storybook config, and federation entries exist
- [ ] No secrets in written files

Optionally run:

```bash
cd projects/<designSystem> && npm install && npm run storybook
```

## Rules

- Match remote component requirements exactly — API from contract, visuals from Figma
- React + TypeScript + Tailwind only; no external UI libraries
- Module Federation via `@originjs/vite-plugin-federation`
- Generate Storybook stories for Default and all detected Figma variants
- Never invent props not listed in the contract

## Additional resources

- [docs/figma-extraction.md](docs/figma-extraction.md) — Figma API, matching, design spec extraction
- [docs/component-generation.md](docs/component-generation.md) — component and Storybook generation rules
- [resources/base-project/](resources/base-project/) — reusable project scaffolding templates
- [examples/button-design-spec.json](examples/button-design-spec.json) — sample extracted spec
- [examples/generated-button.json](examples/generated-button.json) — sample generated output
