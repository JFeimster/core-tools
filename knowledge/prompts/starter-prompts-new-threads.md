# Historical starter prompts — reference only

Originally prepared May 2026. These are reusable planning prompts, not current state or execution authorization. Verify current code and existing features before using; follow the adopted standing directive. Do not create recurring automation or modify external systems merely because a prompt suggests it.

Starter Prompts for New Threads
Use these as copy/paste starter threads inside the new ChatGPT Project. The project name already appears in saved/shared threads, so the suggested titles intentionally do not include the project name.
1. Roadmap Prioritization
Act as my product strategist for the Core Tool Directory app.
Review the project instructions and current app structure. Create a prioritized roadmap for the next 30, 60, and 90 days.
Focus on features that increase:
- speed of creating new tools
- usefulness of the directory
- partner embed value
- landing page generation quality
- collections/playbook usefulness
- lead generation and attribution
- Vercel deployment reliability
Output:
1. Top 10 feature priorities
2. Why each matters
3. Implementation difficulty
4. Revenue / utility impact
5. Recommended build order
6. What to avoid for now
2. QA + Deployment Checklist
Create a recurring QA and deployment checklist for this Next.js/Vercel app.
The app includes:
- tools directory
- brand pages
- collection pages
- tool detail pages
- embed routes
- tool builder
- collection builder
- JSON data files
- Vercel deployment
Output:
1. Pre-commit checklist
2. Local build checklist
3. Vercel deployment checklist
4. Post-deploy sanity checks
5. Common failure modes
6. Exact commands I should run before pushing
3. Tool Schema Improvements
Review the current tool schema and suggest improvements without overengineering.
Current tool schema:
- slug
- brand
- name
- oneLiner
- pain
- artifact
- inputs
- logic
- ctaLabel
- ctaUrl
- tags
- runner
I want the schema to better support:
- landing page generation
- embeds
- partner attribution
- SEO
- collections/playbooks
- CTA routing
- lead capture later
- richer calculator outputs
Output:
1. Recommended schema additions
2. Which additions are must-have vs later
3. Migration plan
4. Example upgraded tool object
5. What not to add yet
4. Collection Strategy
Act as a B2B growth strategist.
I have a directory of finance, ecommerce, contractor, trucking, real estate, and SMB funding tools. I want to organize them into high-converting collections/playbooks.
Create 20 collection ideas.
For each collection include:
- slug
- title
- audience
- one-liner
- primary pain
- recommended CTA
- suggested tags
- types of tools that should belong inside
- outbound angle
- partner angle
5. Landing Page Generator Upgrade
Help me upgrade the landing draft generator.
Current generator outputs a basic markdown landing draft from a tool object.
I want better outputs for:
- hero section
- pain section
- calculator/tool embed section
- proof/artifact section
- CTA section
- disclaimers
- partner intro copy
- outbound email blurb
- social post
- short ad copy
Output:
1. Improved landing page content structure
2. Updated generator strategy
3. Example generated draft from one sample tool
4. Recommended code changes for lib/generators.ts
5. Any schema fields needed to improve output quality
6. Embed Strategy
Act as a partner growth and technical product advisor.
I want the iframe embeds in this app to become useful partner acquisition assets.
Design an embed strategy covering:
- default embed snippet
- responsive embed snippet
- compact embed layout
- white-label partner embeds
- UTM/ref tracking
- CTA click attribution
- future lead capture
- partner-specific URLs
- security / privacy considerations
Output:
1. Recommended embed roadmap
2. Code-level changes needed
3. Data schema changes needed
4. Partner-facing copy
5. What to build first
7. Tool Builder Upgrade
Review the current Tool Builder UI concept.
It should help me create valid tool JSON quickly, including:
- basic fields
- inputs
- runner outputs
- tags
- CTA
- copy/download JSON
- landing draft preview
- embed preview
Suggest improvements that make it faster and harder to mess up.
Output:
1. UX improvements
2. Validation improvements
3. JSON append workflow ideas
4. Runner formula helper ideas
5. Import-from-text workflow ideas
6. Exact next code changes
8. Collection Builder Upgrade
Review the Collection Builder UI.
It should help me create valid collection JSON quickly, including:
- title
- one-liner
- audience
- CTA
- tags
- searchable tool picker
- selected tool ordering
- copy/download JSON
- preview
Suggest improvements.
Output:
1. UX improvements
2. Tool search/filter upgrades
3. Auto-suggested collections from tools
4. Collection scoring or completeness checks
5. Ways to prevent broken tool slugs
6. Exact next code changes
9. Data Cleanup + Deduplication
Act as a data quality analyst for my tools directory.
I want to clean and standardize data/tools.json.
Review the uploaded data snapshot and identify:
- duplicate or near-duplicate tools
- inconsistent brand names
- weak one-liners
- missing CTAs
- bad tags
- runner issues
- tools that should be grouped into collections
- tools that need better artifacts
Output:
1. Issues found
2. Recommended fixes
3. Standardized tag taxonomy
4. Brand naming rules
5. Improved examples
6. A safe migration plan
10. Tag System + Tag Pages
Help me design and build tag pages for the app.
I want:
- /tags
- /tags/[tag]
- tag counts
- filtered tool grids
- clean Next.js 15-compatible dynamic params
- static export compatibility
Output:
1. Data helper functions needed
2. App routes needed
3. Component changes if needed
4. Exact code files
5. Commit command
6. QA checklist
11. Homepage Dashboard Upgrade
Help me turn the homepage into an operating dashboard.
Current homepage shows the directory hero, controls, and tool cards.
I want to add:
- favorites
- recently viewed tools
- featured collections
- top brands
- quick links to builders
- stats: total tools, brands, collections, runnable tools
Output:
1. Recommended layout
2. Data helpers needed
3. localStorage approach for favorites/recents
4. Components needed
5. Exact code implementation plan
12. Partner Portal Concept
Design a future partner portal concept for this app.
Goal:
Partners should be able to find tools, copy embeds, use referral links, and launch microsites.
Do not assume a database yet. Start static-first, then describe the future database version.
Output:
1. Static-first partner portal design
2. Future authenticated version
3. Partner data model
4. Referral tracking model
5. Partner onboarding flow
6. MVP build sequence
13. Lead Capture System
Design a lead capture system for the Core Tool Directory embeds and tool pages.
Current app is static and JSON-driven.
I want to eventually capture:
- tool used
- input values if allowed
- name/email/company
- partner/ref source
- CTA clicked
- timestamp
- brand
- collection source
Output:
1. Static-safe MVP options
2. Form provider options
3. Vercel/serverless future option
4. Data model
5. Privacy/disclaimer considerations
6. Recommended first implementation
14. Brand Page Upgrade
Help me upgrade brand pages.
Current brand pages show tools for a brand.
I want each brand page to become a hub with:
- brand overview
- top tools
- collections involving that brand
- embeddable tools
- landing page assets
- CTA block
- suggested outbound angles
- brand stats
Output:
1. Recommended brand page layout
2. Data helpers needed
3. Schema changes if needed
4. Code implementation plan
5. Example for one brand
15. SEO + Indexing Strategy
Create an SEO strategy for the app.
The app includes tools, embeds, brand pages, and collections/playbooks.
I want search-friendly pages without making the site bloated.
Output:
1. Pages that should be indexable
2. Pages that should not be indexable
3. Metadata strategy
4. Slug strategy
5. Internal linking strategy
6. Programmatic SEO opportunities
7. Risks to avoid
16. Import From Text Workflow
Design an “Import From Text” workflow for the app.
Goal:
I want to paste a messy tool idea, brand note, PDF excerpt, or bullet list and turn it into:
- valid tool JSON
- suggested inputs
- suggested runner
- tags
- CTA
- artifact
- collection suggestions
- landing draft
- embed snippet
Output:
1. UX flow
2. Data validation rules
3. Prompting strategy
4. Edge cases
5. Code implementation plan
6. Safe MVP approach without a database
17. Runner Formula System Upgrade
Help me improve the formula runner.
Current runner supports basic arithmetic expressions over numeric inputs:
+ - * / ( )
I want to support more useful calculator outputs while staying safe and simple.
Consider:
- min/max/cap logic
- percentages
- date gaps
- conditional verdicts
- text labels
- multiple output cards
- warnings/disclaimers
Output:
1. Recommended runner upgrades
2. What to support now vs later
3. Safe expression strategy
4. Updated schema examples
5. Code implementation plan
18. Playbook Landing Pages
Help me turn each collection/playbook into a conversion-focused landing page.
Current collection pages show title, audience, CTA, stats, and tool cards.
I want each playbook page to feel like a mini funnel:
- hero
- problem
- why now
- tool sequence
- proof artifacts
- CTA
- partner-ready share section
- outbound copy
Output:
1. Recommended collection page layout
2. Data fields needed
3. Example for one collection
4. Code changes
5. Copy generation pattern
19. Admin Security Plan
Create a practical security plan for the /admin area.
Current app has public /admin pages:
- /admin/tool-builder
- /admin/collection-builder
There is no sensitive database yet, but I may want to keep admin tools less visible.
Output:
1. What risks exist now
2. What is okay for MVP
3. Static-safe hiding options
4. Simple password gate options
5. Vercel/env-based options
6. Recommended first move
20. Repo Hygiene + Automation
Help me clean up and automate the repo.
Current recurring issue:
- data/tools.json must be copied to public/tools.json for the Collection Builder search.
I want:
- build-safe sync script
- npm prebuild hook
- changelog
- project state file
- consistent git workflow
- fewer manual steps
Output:
1. Recommended repo hygiene improvements
2. Exact scripts/files to add
3. package.json updates
4. Git workflow
5. QA checklist
