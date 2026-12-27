# Core Tool Directory / ToolForge OS

Static-first Next.js App Router directory for business finance tools, collections, embeds and per-tool artifact folders. This repository remains `JFeimster/core-tools`; the broader ChatGPT project is **EAM Core-Tools | ToolForge OS & Digital Products**. It coordinates other applications without merging their implementations.

Configured public base: https://core-tools.vercel.app. For source-reviewed state and evidence limits see [PROJECT_STATE.md](PROJECT_STATE.md).

## Development

Use Node 20 (existing CI baseline) and the lockfile. From the repo root:

```bash
npm ci
npm run dev
```

For scoped validation/build:

```bash
npm run validate:data
npm run validate:registries
npm run build
```

The build uses static export (`out/`) and prebuild generates `public/tools.json`. Serve the static output with an appropriate static server. The existing GitHub workflow runs data validation and build on main pushes and PRs; registry validation is separate. Actual release or deployment requires task-specific authorization.

## Routes

- `/`, `/tools`, `/tools/[slug]`, `/tools/[slug]/embed`
- `/brands`, `/brands/[brand]`
- `/collections`, `/collections/[slug]`
- `/admin`, `/admin/tool-builder`, `/admin/collection-builder`
- `/tools.json` (generated public data)

Admin utilities are not authenticated in the inspected source. Do not use them for private data. Source route existence does not prove deployment health. Formula-enabled tools use a limited arithmetic runner; many catalog records are descriptive rather than executable calculators.

## Data layout

- `data/`: app-consumed public-safe catalog, collections and taxonomy; public index is generated.
- `registries/`: internal planning, routing, compliance and artifact intelligence. Keep sensitive records out of source control and public projections.
- `tools/<slug>/`: individual static tool artifacts.
- `toolforge/`: reusable agent guides, prompts, playbooks and skills.
- `public/tools.json`: generated from `data/tools.json`; do not edit directly.

**Caution:** `npm run project:registries` is a legacy mutating projection/scaffolding script, not a routine refresh. It rewrites multiple registry files, including starter inventories, and modifies public data. Inspect its exact behavior and protect existing records before authorized execution. `npm run scaffold:tool-artifacts` also writes files. Neither is required for reading or refreshing project documentation.

Public tags use canonical kebab-case guidance; unknown tags currently warn. Review CTA destinations and internal-to-public field separation. Legacy root HTML remains a migration surface; avoid unrelated removal.

## Knowledge and integration

- [Project state](PROJECT_STATE.md)
- [Knowledge pack](docs/project-knowledge-pack.md)
- [Source tool docs](docs/source-tool-docs-summary.md)
- [Cross-project source map](docs/EAM-CROSS-PROJECT-SOURCE-MAP.md)
- [ToolForge library](toolforge/README.md)
- [Deployment verification](docs/deployment-verification.md)

Use Distilled Funding Tools for canonical public resource packages and landing pages, Capability Lab for capability assessments and implementation-kit originals, StackLab for architecture workflows, AI Funding Prep Lab for funding preparation and ResourceGrid for cross-system discovery/reconciliation (verify actual contracts). Existing Notion and Drive destinations are in the source map. Preserve separate owners and avoid duplicate registries.
