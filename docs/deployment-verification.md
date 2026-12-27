# Connector-Driven Deployment Verification

Reviewed 2026-12-27. This procedure describes evidence to obtain when a release is authorized or current runtime verification is necessary. It is not a claim that a deployment has passed.

## Source and configured URL

Canonical app base in Core Tools source: `https://core-tools.vercel.app`. Preserve existing static export and hardcoded base unless a separate change is authorized. `next.config.js` sets `output: "export"` and unoptimized images. `package.json` defines `prebuild` (copies catalog to public/tools.json), `build` (next build), `validate:data`, `validate:registries` and other commands. `prebuild` runs through the npm lifecycle when `npm run build` is invoked; calling `next build` directly does not invoke npm's lifecycle.

## Verification order

| Evidence | Check |
|---|---|
| GitHub | Correct repo, current intended SHA/branch, scoped source changes and existing required checks |
| Existing CI | `.github/workflows/validate-build.yml` runs on main pushes, PRs targeting main and workflow dispatch; Node 20, npm install, validate:data, build |
| Registry validation | Separate `npm run validate:registries` when affected; not currently included in this workflow |
| Vercel | Actual project, deployment commit, READY state and alias; inspect build logs only when needed |
| Runtime | Target affected route, content and functional behavior; compare exact deployment evidence |

Do not introduce another CI workflow merely to obtain documentation evidence. Do not manually redeploy or poll repeatedly after ordinary Git-backed integration. Follow adopted Directive v1.5 and task boundaries. If required checks cannot be observed, report the limitation; do not mark passed. K.1 documentation review did not run build/CI or verify a live deployment.

## Targeted route checks

When relevant, verify `/`, `/tools`, `/collections`, `/brands`, an affected `/tools/<slug>`, `/tools/<slug>/embed`, `/admin/tool-builder`, `/admin/collection-builder` and `/tools.json` on the intended deployment. The public JSON route must reflect intended safe data; static route checks do not establish browser interactivity, privacy or authentication. `/admin` source explicitly notes no auth; do not assume private access.

For embeds, test the actual host origin and nested framing behavior with the generated snippet. Check responsive sizing, visible controls, navigation and CTA destination. A successful direct fetch is not an iframe compatibility test; do not weaken CSP without specific authorization. Standalone link fallback is appropriate when unsupported.

## Failure triage

| Symptom | Focused check |
|---|---|
| Build failed | Existing CI or Vercel error log; affected source and dependency/TypeScript/static export compatibility |
| `/tools.json` absent | npm build lifecycle and `scripts/sync-public-tools.js` output |
| Builder lacks entries | Browser fetch of public JSON, actual deployed source, client errors |
| Wrong link/metadata | Current `lib/generators.ts`, `app/layout.tsx`, route config and approved canonical destination |
| Registry overwrite | Stop; inspect `scripts/project-registries-to-public-data.js` and scoped diff; preserve unrelated work |
| Embed fails | Host/ancestor restrictions, actual embed URL and target environment; hold unsupported snippets |

## Completion evidence

Record source SHA, mandatory CI result, actual production deployment/alias and only the runtime checks material to the request. Distinguish source verified, built, integrated, deployed and runtime verified. Documentation-only delivery needs no production deployment. Preserve existing branch protections and stop unexpected external write failures without retrying or changing method without authorization.
