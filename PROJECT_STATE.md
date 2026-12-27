# Project State — Core Tools / ToolForge OS

Reviewed: 2026-12-27 | Source baseline: `67118cf6b40df9755798710fc394b9a43e8f3ac3` (`main`)

This is a source-reviewed state document, not a live deployment certificate. The ChatGPT project is **EAM Core-Tools | ToolForge OS & Digital Products**. The repository remains [JFeimster/core-tools](https://github.com/JFeimster/core-tools). Its configured public base is https://core-tools.vercel.app. The expanded project coordinates multiple repositories; it does not merge them or change ownership.

## Current implementation

- Next.js 15.3.8 App Router, React 19, TypeScript, Tailwind CSS 3.4, ESM package; `next.config.js` sets `output: "export"` and unoptimized images.
- Static directory, brand and collection pages, per-tool detail and embed routes, browser-side tool and collection builders. No server-side persistence or authenticated admin implementation established by inspected source.
- At the reviewed commit: 181 unique tool slugs, 32 unique collection slugs, 181 unique public-index slugs, 25 per-tool `tool.config.json` artifact paths. Only 16 entries declare formula runners; 165 have no formula runner. These counts describe committed data, not tested production functionality.
- ToolForge is a repository-side library of prompts, playbooks, platform packs and reusable skills under `toolforge/agents/` and `toolforge/skills/`; not evidence of a running multi-agent service.

## Route inventory

| Route | Role |
|---|---|
| `/` | Directory entry |
| `/tools`, `/tools/[slug]` | Catalog and detail |
| `/tools/[slug]/embed` | Embeddable presentation |
| `/brands`, `/brands/[brand]` | Brand discovery |
| `/collections`, `/collections/[slug]` | Curated collections |
| `/admin`, `/admin/tool-builder`, `/admin/collection-builder` | Static builder utilities |
| `/tools.json` | Generated public data |

Admin page explicitly says no auth. Do not use these paths for sensitive input, secrets or private records. Deployment-level access controls and live route behavior were not inspected in this batch. Builder output is draft JSON/copy, not an automatic repository write; Tool Builder uses browser localStorage.

## Data and source ownership

`data/tools.json` and `data/collections.json` are immediate app inputs (`lib/tools.ts`, `lib/collections.ts`); `data/tag-taxonomy.json` controls allowed tags. `data/public-tool-index.json` is a generated projection. `registries/` contains internal planning, routing, artifact and compliance intelligence; internal labels are not an access-control boundary. `tools/<slug>/` holds per-tool static artifact sources, not proof of deployment. Keep internal records out of public data and never commit secrets or applicant records.

`npm run project:registries` is a **mutating legacy projection/scaffolding operation**, not a read-only synchronization. The script contains hard-coded registry seed items, rewrites multiple registry files (including empty starter inventories), merges public tool/collection data and scaffolds artifact folders. Inspect expected changes and protect existing work before running it. Do not invoke merely to refresh documentation, import external resources or update project knowledge. `npm run build` invokes `prebuild`, which copies the app tool catalog to `public/tools.json`; it does not run the registry projection. See [source summary](docs/source-tool-docs-summary.md).

## Commands and verification

Use Node 20 as the existing CI baseline. From the repository root, install locked dependencies when needed (`npm ci` where appropriate); use `npm run dev` for development. `npm run validate:data` checks public records, relationships, supported inputs and formula expressions. Unknown tags and placeholder CTA URLs may generate warnings rather than failures. `npm run validate:registries` parses a fixed list of 16 registry JSON files; not comprehensive semantic schema or privacy validation. `npm run build` produces static output. `npm run scaffold:tool-artifacts` and `npm run project:registries` write files; scope them separately. `npm run start` exists but is not the static-export serving recommendation; serve `out/` with a suitable static server. `lint` is declared; compatibility not tested.

`.github/workflows/validate-build.yml` runs on main pushes, PRs targeting main and manual dispatch; Node 20, npm install, data validation and build. It does not run the separate registry validator. Do not create another CI system for documentation maintenance. This review did not execute CI, build, tests or browser checks. Production health, authentication controls and actual deployment SHA remain unverified.

## Cross-project boundaries

See [EAM cross-project source map](docs/EAM-CROSS-PROJECT-SOURCE-MAP.md). Core Tools owns its app, builders, local registries and ToolForge assets. Capability Lab owns capability assessments and implementation-kit originals; StackLab owns technical architecture workflows; AI Funding Prep Lab owns funding preparation modules; Distilled Funding Tools owns canonical public resource packages and commercial landing pages. ResourceGrid is the designated cross-system indexing/reconciliation layer; live implementation contracts need verification. Notion manages operational views, not duplicate canonical application data.

## Current priorities and unresolved risks

1. G.4: distribution inventory in existing Notion Embedded Tools & Widgets; verify actual host compatibility and use standalone fallback. Not executed by this batch.
2. Batch H: reuse 40 template and eight product records plus existing Drive folders; transfer originals and implement resource packages under separate authorization.
3. Review legacy projection script before any new registry import. No repair authorized here.
4. Existing known-issues document lists tag warnings, label artifacts and CTA review; revalidate before claiming these persist or are resolved. Formula runner is arithmetic-only; no underwriting/eligibility claims.
5. Preserve legacy root `landing.html`, `embed.html`, `landing/index.html` as historical migration surfaces unless an authorized cleanup warrants removal. Burn Rate Runway Extender has a dedicated artifact directory.

Historical note: June 8, 2026 state described the `feature/tool-registry-architecture-overhaul` branch. It is superseded as the working baseline by the pinned main commit above. Historical release history remains in `CHANGELOG.md` and Git.
