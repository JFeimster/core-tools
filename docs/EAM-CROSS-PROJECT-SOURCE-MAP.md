# EAM Cross-Project Source Map

Version 1.0 | 2026-12-27 | EAM Core-Tools | ToolForge OS & Digital Products

Purpose: resolve ownership, retrieve current sources and reuse assets across the EAM ecosystem. This is a routing guide, not an additional resource registry. Core Tools tree had no equivalent cross-project map by filename at the inspected main SHA; the existing Drive guide contains a compact overlapping reference section and should link here after integration. Actual target ChatGPT project attachment inventory is not accessible; reconcile before adding another copy.

## Authority and execution

Explicit task authorization and applicable safety controls govern execution. Use adopted Standing Development & Production Release Directive v1.5 (the accessible file header says proposed; adoption was established by the user; retain original text). Read live owner source before modifying an asset. Pin commit SHA for evidence; use main links for future retrieval. GitHub source is implementation evidence, not a live deployment receipt. Notion is operational metadata; Drive stores supporting files; Vercel verifies deployment and runtime. Treat historical guides and exported snapshots as discovery aids, not current truth.

## Repository ownership

| Owner | Canonical responsibility | Source entry points |
|---|---|---|
| [core-tools](https://github.com/JFeimster/core-tools) | Static tool directory, builders, per-tool artifacts, ToolForge guides | [README](https://github.com/JFeimster/core-tools/blob/main/README.md), `lib/types.ts`, `data/`, `registries/`, `toolforge/`, [state](../PROJECT_STATE.md) |
| [distilled-funding-tools](https://github.com/JFeimster/distilled-funding-tools) | Curated public catalog, resource landing pages, delivery/access policies | [package standard](https://github.com/JFeimster/distilled-funding-tools/blob/main/docs/RESOURCE_PACKAGE_STANDARD.md), [schema](https://github.com/JFeimster/distilled-funding-tools/blob/main/docs/CANONICAL_RESOURCE_SCHEMA.md), [vocabularies](https://github.com/JFeimster/distilled-funding-tools/blob/main/docs/CONTROLLED_VOCABULARIES.md), `resources/<slug>/resource.json`, `data/schema/canonical-resource.schema.json`, `data/controlled-vocabularies.json` |
| [capability-lab](https://github.com/JFeimster/capability-lab) | Capability discovery, value, distribution, business cases, controlled pilots, implementation kits | [registry maintenance](https://github.com/JFeimster/capability-lab/blob/main/docs/REGISTRY-MAINTENANCE.md), [playbooks](https://github.com/JFeimster/capability-lab/blob/main/site/data/playbooks.registry.json), `site/downloads/playbooks/`, `site/data/tools.registry.json`, `site/data/publisher.registry.json`, `site/data/handoff.registry.json` |
| [stacklab](https://github.com/JFeimster/stacklab) | Architecture advisor, workflow and developer tools, portable local-first artifacts | [architecture](https://github.com/JFeimster/stacklab/blob/main/docs/ARCHITECTURE.md), README route inventory, versioned data contracts |
| [ai-funding-prep-lab](https://github.com/JFeimster/ai-funding-prep-lab) | Funding preparation tools, document checklists, cash-gap scenarios, publisher assets | [README](https://github.com/JFeimster/ai-funding-prep-lab/blob/main/README.md), [article integration](https://github.com/JFeimster/ai-funding-prep-lab/blob/main/docs/AI-Funding-Prep-Lab-Wix-Article-Integration.md), `assets/js/config.js` |
| [ResourceGrid](https://github.com/JFeimster/ResourceGrid) | Designated cross-system resource indexing, normalization and reconciliation | Existing project knowledge and actual implementation contracts; README, docs/architecture.md and docs/registry-rules.md were empty at inspected SHA. Do not infer working ingestion or schema from intended role; inspect populated source before integration. |

The Distilled Funding Tools schema document still calls the aggregate a canonical registry, but the package standard explicitly makes each resource package authoritative and aggregate `data/distilled-funding-tools.json` generated. Do not edit the aggregate directly. Do not confuse Core Tools' private registry projection with ResourceGrid or the public resource catalog. Keep separate repos and stable source identities.

## Operational destinations

| Destination | Role |
|---|---|
| [Engineering-as-Marketing Tools](https://app.notion.com/p/31d4bc1bd63c80a5a9c5e5efa03d7bc1) | Existing dashboard/linked views |
| [Eng-as-Marketing](https://app.notion.com/p/1276a979a8ba42d9887412dc72602af8) | Opportunity and concept backlog |
| [Funding Tools & Calculators](https://app.notion.com/p/3154bc1bd63c80cd91e9f5c128eb13e8) | Applications, repositories and deployment references |
| [Embedded Tools & Widgets](https://app.notion.com/p/36b4bc1bd63c80538ecfca77f6b30e16) | Distribution snippets, sharing, compatibility (G.4 planned expansion) |
| [Templates](https://app.notion.com/p/2284bc1bd63c80e1a2d7c9faa2f04f23) | Individual downloadable resource records |
| [Digital Products](https://app.notion.com/p/3234bc1bd63c80338c4adab61adf6b33) | Kit-level commercial products and offers |
| [Content Calendar](https://myfunding.notion.site/content-calendar) | Editorial relationships |
| [EAM knowledge folder](https://drive.google.com/drive/folders/1IzriMvoLQoiV6HoBDGOC_D5w53Ze0myP) | Knowledge guide and supporting documents |
| [Lead Magnets / Templates](https://drive.google.com/drive/folders/12y_2v7KrNBd6HQ07Z4jH3o00y0c5g3tH) | Download library parent |
| [Capability Lab — Capital Stack Operator Series](https://drive.google.com/drive/folders/128a-2Cee7-36EPD5QMvUYj_71bvVjHsm) | Eight existing kit folders; file transfer pending confirmation |

## Handoffs and identity

1. Resolve existing record by stable source ID, canonical slug, repo/path and known aliases; inspect current Notion records before writes. A PDF and DOCX edition of one playbook share a single logical resource identity; keep delivery variants under that record.
2. Distilled Funding Tools public canonical URLs use `https://tools.distilledfunding.com/<slug>`. Application standalone and embed URLs may belong to a different owner. Never substitute a deployment alias for a canonical landing URL without explicit evidence.
3. Preserve source provenance (repo, commit, path, version, existing record IDs, verification date). File hashes apply to actual bytes, not descriptions. Distinguish prepared, verified, reported and held states. Do not mark live merely because a Notion record exists.
4. Use native owner generators and portable import/export contracts. Capability Lab maintenance docs warn that old/manual handoffs are not necessarily native imports; check specific current handoff contracts and test synthetic input before claiming interoperability. StackLab uses browser-local artifacts; no automatic server transfer. No live borrower data in examples or public registries.
5. Distribution: use standalone links for social and communities; validate exact embed route, dimensions and actual host before claiming compatibility. Source-generated iframe is not proof of Wix success. Preserve native CTA buttons and article fidelity; no automatic publication.
6. Content OS coordinates campaign reuse; Blog Content OS owns Wix editorial process; Video Production OS and FAB retain specialized workflows. Do not rebuild content assets in EAM unless a specific gap warrants it.

## Scoped workstreams

**G.4**: existing Embedded Tools & Widgets, related application/template/product/article records and existing dashboard views. Initial inventory includes Stack Advisor, Capability Discovery, Distribution, Value, Business Case, Compare, Productization, Implementation Workspace and AI Funding Prep Lab. Playbook library and developer docs are supporting collections, not necessarily executable embeds. Not executed in K.1.

**Batch H**: existing 40 template records, eight kit product records, 48 source file variants and nine existing Drive folders from prior verified creation. Recheck before writing. Upload only missing source bytes, preserve original free access, use existing landing templates and resource packages, avoid duplicate binaries. General Distilled Funding Tools gated capability does not override the free-access instruction for these existing resources. Funding preparation is not lender eligibility, pricing, underwriting or approval. Tasks: [template delivery](https://app.notion.com/p/4434bc1bd63c8191a430f97a1c598cf1), [productization](https://app.notion.com/p/4434bc1bd63c81c29060dda931702845). No implementation or uploads authorized by K.1.

**Commercial activation**: [existing campaign kit](https://github.com/JFeimster/capability-lab/blob/main/docs/Capability-Lab-StackLab-Commercial-Activation-Kit-v1.0.md) is historical prepared copy and campaign reference; its initial publication status is superseded by actual Wix/task history. Six Wix revisions completed (G-W03 final manual publication user-confirmed); LinkedIn, FAB and partner distribution remain separate workstreams.

## Evidence baseline

See package handoff `SOURCE-EVIDENCE.md` for pinned source revisions and limitations. Refresh only affected evidence for future work. This map is not a deployment audit, live integration test or permission grant.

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
