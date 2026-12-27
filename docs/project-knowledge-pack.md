# Project Knowledge Pack — EAM Core-Tools

Reviewed 2026-12-27 | Project: **EAM Core-Tools | ToolForge OS & Digital Products**

Use the smallest stable knowledge set that allows future threads to resolve their task without duplicating live repositories. This replaces the historical fixed 25-file upload plan; the actual account attachment allowance and existing attachment inventory must be checked in the target project.

## Core knowledge

| File | Treatment | Purpose |
|---|---|---|
| `PROJECT_STATE.md` | Replace old copy | Verified source architecture and limitations |
| `docs/EAM-CROSS-PROJECT-SOURCE-MAP.md` | Add once, or reconcile equivalent | Ownership and operational routing |
| `docs/project-knowledge-pack.md` | Replace old copy | Knowledge selection and retrieval policy |
| `docs/source-tool-docs-summary.md` | Replace old copy | Core Tools data, runner and projection contracts |
| Adopted Standing Development & Release Directive v1.5 | Reuse exact existing authoritative file | Execution conventions; no duplicate or rewrite |
| Project instructions | Compare proposed replacement with actual settings | Concise behavior and boundaries |

`project-data-snapshot.json` is an optional descriptive source snapshot, not a full catalog or runtime report. Retrieve current data from the repository when the task needs exact records. Refresh only when meaningful source changes warrant it; do not maintain two independent inventories.

## Live references by task

- Core Tools feature work: read current `README.md`, `package.json`, `next.config.js`, relevant `app/`, `components/`, `lib/`, `data/` and registry contracts. Inspect applicable repository instructions. Use `toolforge/README.md` and the relevant agent/skill pack rather than upload all ToolForge files. Source links: https://github.com/JFeimster/core-tools.
- Resource productization: [Resource Package Standard](https://github.com/JFeimster/distilled-funding-tools/blob/main/docs/RESOURCE_PACKAGE_STANDARD.md), [Canonical Resource Schema](https://github.com/JFeimster/distilled-funding-tools/blob/main/docs/CANONICAL_RESOURCE_SCHEMA.md), [Controlled Vocabularies](https://github.com/JFeimster/distilled-funding-tools/blob/main/docs/CONTROLLED_VOCABULARIES.md), actual `resources/<slug>/resource.json` and machine contracts under `data/`. Package standard supersedes historical aggregate ownership terminology.
- Capability Lab: [implementation kit registry](https://github.com/JFeimster/capability-lab/blob/main/site/data/playbooks.registry.json), [registry maintenance](https://github.com/JFeimster/capability-lab/blob/main/docs/REGISTRY-MAINTENANCE.md), tool/publisher/handoff registries and [activation kit](https://github.com/JFeimster/capability-lab/blob/main/docs/Capability-Lab-StackLab-Commercial-Activation-Kit-v1.0.md). Reuse original downloads; historical campaign status is not current.
- StackLab: [README](https://github.com/JFeimster/stacklab/blob/main/README.md), [architecture](https://github.com/JFeimster/stacklab/blob/main/docs/ARCHITECTURE.md), current tool/portable artifact contracts and generator routes.
- AI Funding Prep Lab: [README](https://github.com/JFeimster/ai-funding-prep-lab/blob/main/README.md), actual tools and publisher assets, shared config and relevant article integration documentation.
- ResourceGrid: [repo](https://github.com/JFeimster/ResourceGrid) and existing project knowledge. Three inspected entry-point documents are empty at the reviewed commit; verify populated contracts before acting on ingestion assumptions.
- Notion and Drive: use the [cross-project source map](EAM-CROSS-PROJECT-SOURCE-MAP.md) for existing application, distribution, template, digital product, task and editorial destinations. Use live records and exact IDs before mutations.

## Optional targeted packs

| Work | Retrieve when needed |
|---|---|
| Data/registry validation | `docs/data-quality-rules.md`, `docs/registry-architecture.md`, `registries/registry-index.json`, relevant registry/schema, `scripts/validate-data.js`, `scripts/validate-registries.js` |
| Builder / artifact generation | `docs/tool-generation-workflow.md`, `docs/tool-artifact-workflow.md`, `docs/schema-notes.md`, `lib/generators.ts`, `lib/runner.ts`, `scripts/scaffold-tool-artifacts.js` |
| Release verification | `docs/deployment-verification.md`, `docs/repo-maintenance-sop.md`, `docs/live-site-smoke-test.md`, `.github/workflows/validate-build.yml`, live Vercel evidence |
| History and roadmap | `CHANGELOG.md`, `docs/roadmap.md`, `docs/known-issues.md`, legacy artifact documentation; distinguish historical claims from current evidence |
| ToolForge | Relevant platform pack under `toolforge/agents/` and cross-platform skill under `toolforge/skills/`; do not import unrelated packs |

## Do not upload or duplicate by default

Full repository snapshots, generated `public/tools.json`, generated public indexes, `node_modules/`, `.next/`, `out/`, logs, screenshots, repeated PDF/DOCX versions, old prompts, credentials, applicant data or private provider notes. Read actual source files live when required. If offline access is essential, capture pinned source revision and date with the smallest relevant subset. Do not presume a private label makes public GitHub data confidential.

## Refresh and execution

At the beginning of a substantive task resolve the canonical owner, read current instructions and exact contracts, and reconcile existing records. Preserve working infrastructure. Update documentation when architecture, route, schema, build, access or cross-project ownership materially changes. Do not regenerate every document after a minor edit. The legacy `project:registries` command rewrites registries and is not a knowledge-refresh command.

Use the adopted directive for authorized execution; drafting/research is read-only externally. Consolidate authorized changes; do not create a deployment for knowledge preparation alone. Keep G.4 and Batch H separately scoped. The existing Drive [knowledge guide](https://docs.google.com/document/d/1Z5ppr2SL2Fy3McupWAn4YE_N9un6JdIBNntEuySeZoA/edit) should point to this pack instead of prescribing bulk uploads. Verify target ChatGPT attachment inventory manually where unsupported; retain other useful user-authored instructions and files.

## EAM Interactive Tool Library — v1.1 Storage

G.4A stored the v1.1 portable distribution snapshot on GitHub main.

- Current stored snapshot: [eam-interactive-tool-library.v1.1.json](../registries/eam-interactive-tool-library.v1.1.json)
- Previous snapshot: [eam-interactive-tool-library.v1.0.json](../registries/eam-interactive-tool-library.v1.0.json)
- Verified v1.1 Git blob: `02825c122073a93f5a84186479768078a318d9d5`
- Artifact type: portable distribution snapshot, not a replacement canonical registry.

### Source ownership

- Notion distribution inventory remains authoritative for interactive resource distribution records.
- Notion application inventory remains authoritative for application inventory records.
- Individual application repositories retain ownership of implementation, supported routes, embed contracts and promotional asset manifests.
- ResourceGrid retains cross-system resource indexing responsibility.
- Core-Tools stores portable snapshots and project coordination references without replacing upstream ownership.

Retrieve the latest stored snapshot from GitHub and reconcile against live authoritative sources before publication or commercial use. Standalone URLs and linked artwork remain the default distribution method. Embed compatibility requires destination-specific verification.

GitHub storage does not establish runtime integration, host verification, commercial readiness or synchronization to Google Drive, ChatGPT knowledge or a local checkout.

G.4A/G.4B own snapshot storage and resource corrections. Batch H owns commercial resource productization. Batch K.3 is limited to documentation and knowledge alignment.
