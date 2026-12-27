# Source Tool Docs Summary — Core Tools

Reviewed 2026-12-27 at main `67118cf6b40df9755798710fc394b9a43e8f3ac3`. This summarizes the actual source contract, not live behavior. For project-wide ownership see [EAM source map](EAM-CROSS-PROJECT-SOURCE-MAP.md).

## Data sources and projections

| Path | Role |
|---|---|
| `data/tools.json` | Public app tool catalog imported by `lib/tools.ts` |
| `data/collections.json` | Collection catalog imported by `lib/collections.ts` |
| `data/tag-taxonomy.json` | Allowed tags and taxonomy guidance |
| `data/public-tool-index.json` | Generated lightweight discovery projection |
| `public/tools.json` | Generated browser-readable copy of `data/tools.json` |
| `registries/` | Internal planning, compliance, routing, monetization and artifact intelligence |
| `tools/<slug>/` | Per-tool source artifacts; deployment not implied |

Source baseline has 181 unique tool entries, 32 unique collections and 181 public-index entries; 16 formula-enabled entries and 165 without a formula runner. Do not describe all entries as functional calculators. Registry source and public app data are distinct layers; neither is a substitute for Distilled Funding Tools resource packages or ResourceGrid.

## Model contracts

`lib/types.ts`: Tool has `slug`, `brand`, `name`, optional `oneLiner`, `pain`, `artifact`, `inputs`, `logic`, `ctaLabel`, `ctaUrl`, `tags`, optional `runner`. Input types: number, text, select; select includes options. Runner types: none or formula. Formula outputs include `key`, `label`, `expr`, optional `format` (currency, number, text) and `note`.

`lib/collections.ts`: collection uses `slug`, `title`, `oneLiner`, `audience`, `primaryCtaLabel`, `primaryCtaUrl`, `toolSlugs`, `tags`. References resolve against the tool catalog. Keep stable IDs and unique slugs; do not silently rename existing routes.

`lib/runner.ts`: limited arithmetic parser supporting +, -, *, /, parentheses and numeric input identifiers. No arbitrary JavaScript evaluation, functions, property access, strings, conditional decisions or API calls. Do not treat formula output as an underwriting decision. Read actual runner and test relevant edge cases before expanding capability.

## Builders and embedding

`components/tool-builder.tsx` creates draft tool JSON and uses browser localStorage; `components/collection-builder.tsx` creates collection JSON. No authenticated administration established; `/admin` explicitly notes no auth. Never input private borrower data or secrets.

`lib/generators.ts` uses `https://core-tools.vercel.app/tools/<slug>/embed`, width 100%, height 720, lazy loading and generated landing-draft Markdown. This is source-derived configuration only; test actual target host before claiming iframe compatibility. For other applications use their own generators. Do not infer delivery, tracking or funding eligibility from a link.

## Validation and safe editing

1. Identify whether the task is app data, internal registry, per-tool artifact, or public resource packaging. Inspect exact owner source before changing data.
2. `npm run validate:data` parses public arrays, checks required strings, unique tool/collection slugs, collection tool references, inputs, runner fields and numeric expression identifiers. Unknown tags and placeholder CTA URLs are warnings; invalid fields/refs can fail. It reads `allowedTags`, not all taxonomy metadata. Resolve taxonomy coverage deliberately; avoid wholesale renames.
3. `npm run validate:registries` parses 16 named files and checks nonempty parsed values. It is not comprehensive registry-schema, cross-reference or privacy validation.
4. `npm run build` triggers `prebuild` (`scripts/sync-public-tools.js`) and then Next.js static export. Never hand-author `public/tools.json`; it is generated.
5. **Do not run `npm run project:registries` as a routine sync.** `scripts/project-registries-to-public-data.js` includes hardcoded registry seeds; it writes public catalog/index/collections, rewrites multiple internal registries including empty starter inventories, and scaffolds artifacts. Inspect diff and protect existing records before separately authorized execution. `npm run scaffold:tool-artifacts` also writes files.
6. Existing CI uses Node 20 and runs data validation and build on main/PR. Registry validation is separate. Run only necessary checks for an authorized task; documentation preparation does not require a deploy.

## Commercial and safety boundaries

Use approved CTA destinations; verify actual links, provider claims and disclosures before publishing. Preserve existing free-access commitments. Never expose internal routing, commission, underwriting or applicant data through public projections; repository visibility is not guaranteed by folder labels. No automatic partner submission, account connection, funding approval or publication is implied by a tool entry.

Historical source documents (GoKapital, Payability, Onramp Funds, ROKFI, DAC/Bank Breezy, 8fig and other ideas) may support future tool discovery; verify current provider-specific facts from authoritative sources before using them. The current review did not revalidate those historical source documents.
