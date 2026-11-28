# Research: what this repository already does

Read this with [PLAN.md](./PLAN.md). It describes the code in Mitchell Benson's fork of [every-app/open-seo](https://github.com/every-app/open-seo) (MIT, Copyright 2026 Ben Senescu). The product keeps the copyright notice and the MIT text, and does not need a credits page or a link back. The phone-home list, the to-do schema, and cost figures are at the bottom of this file.

## README, in short

`README.md` calls the project an open-source alternative to Semrush and Ahrefs: keyword research, rank tracking, competitor insights, backlinks, site audits, and AI visibility, plus an MCP server and agent skills. Paid SEO data is bring-your-own DataForSEO (or a treg.to token that resells DataForSEO). Hosted OpenSEO at openseo.so is $10 a month and adds 28% on DataForSEO spend (`src/shared/billing.ts`, `SEO_DATA_COST_MARKUP = 1.28`). Self-hosting paths in the README are Every App on Cloudflare, Docker, and Cloudflare without Every App. Those hosted and Every App paths are upstream products. PLAN.md does not use them.

## Repository structure

| Path                         | What it is                                                                                                         |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `src/`                       | The app: TanStack Start UI, server functions, Drizzle schema, workflows, MCP tools                                 |
| `src/client/features/`       | Screens: keywords, rank-tracking, audit, backlinks, projects, reports, gsc, local-seo, ai-visibility, billing, sam |
| `src/server/features/`       | Services and repositories for the same areas                                                                       |
| `src/server/lib/dataforseo/` | Paid data client                                                                                                   |
| `src/server/lib/audit/`      | The site crawler                                                                                                   |
| `src/server/workflows/`      | Rank checks, site audits, AI visibility, local rank                                                                |
| `src/server/mcp/tools/`      | Tools an agent calls                                                                                               |
| `src/db/`                    | SQLite table definitions, with a Postgres twin in `src/db/pg/`                                                     |
| `drizzle/`                   | Migrations for both dialects                                                                                       |
| `.agents/skills/`            | Agent workflows (seo-audit, seo-report, keyword-research, and others)                                              |
| `plugins/openseo/`           | Cursor, Claude, and Codex plugin. Its MCP URL is the hosted app                                                    |
| `web/`                       | The openseo.so marketing site. Not the product                                                                     |
| `deploy/standalone/`         | Docker Compose, including a build-from-source overlay                                                              |
| `deploy/alchemy/`            | Deploys that adopt app.openseo.so                                                                                  |
| `docs/`                      | Self-host and maintainer notes                                                                                     |

There is no GoHighLevel or PowerFlo client anywhere in the tree.

## Tech stack

- UI and server: TanStack Start, React 19, TanStack Query and Router (`package.json`).
- Language: TypeScript. Untrusted input is checked with Zod.
- Database: Drizzle, one schema for SQLite and one for Postgres (`src/db/schema.ts`). `src/db/schema-parity.test.ts` fails if they drift.
- App runtime: Cloudflare Workers in upstream deploys. Docker runs that same Workers code on [celld](https://github.com/denoland/celld), with RustFS on the same Compose stack for state (`docs/SELF_HOSTING_DOCKER.md`, `deploy/standalone/compose.yaml`). celld is not an OpenSEO service.
- Auth: Better Auth organizations, members, invitations (`src/db/better-auth-schema.ts`). `src/lib/auth-mode.ts` lists `hosted` (OpenSEO Cloud), `password` (Docker accounts), `everyapp`, `cloudflare_access`, and `local_noauth`.
- Tests: Vitest (`pnpm test`). Typecheck: `pnpm types:check`.

## Main features

The README's list matches the code:

- Keyword research: `src/server/features/keywords/`, tables `saved_keywords` and `keyword_metrics` in `src/db/app.schema.ts`.
- Rank tracking: `src/server/features/rank-tracking/`, `src/server/workflows/RankCheckWorkflow.ts`, tables `rank_tracking_configs`, `rank_tracking_keywords`, `rank_check_runs`, `rank_snapshots`.
- Site audits: `src/server/workflows/SiteAuditWorkflow.ts`, `src/server/features/audit/`, tables in `src/db/audit.schema.ts`.
- Backlinks: `src/server/lib/dataforseo/backlinks.ts`, `src/server/features/backlinks/`.
- Domain and competitor views: `src/server/features/domain/`, MCP tools `get_domain_overview` and `find_serp_competitors` in `src/server/mcp/tools/`.
- AI visibility: `src/server/features/ai-visibility/`, `src/server/workflows/AiVisibilityWorkflow.ts`.
- Local map ranks: `src/server/features/local-seo/`.
- Google Search Console and GA4: `src/server/features/gsc/`, `src/server/features/ga4/`.
- Saved HTML reports: `src/server/features/reports/`.
- In-app chat (SAM): `src/server/features/sam/`, model via OpenRouter (`src/server/lib/openrouter.ts`).

## How it collects SEO data

**Rankings.** `RankCheckWorkflow` posts Google Organic tasks to DataForSEO's standard queue (`src/server/lib/dataforseo/serp.ts`, prices in `src/shared/rank-tracking.ts`). One row per keyword, per device, per run lands in `rank_snapshots` (`src/db/app.schema.ts`). A null position means the domain was not in the results that came back. History starts at the first check. Nothing imports a SEMrush export. The agent tool `create_rank_tracker` defaults depth to 40 (`src/server/mcp/tools/create-rank-tracker.ts`).

**Keywords.** DataForSEO Labs for ideas, ranked keywords, difficulty, and intent (`src/server/lib/dataforseo/labs.ts`). Countries Labs does not cover use the Google Ads live endpoints (`src/server/lib/dataforseo/google-ads.ts`, `src/server/features/keywords/services/research/local-volume.ts`). The routing decision is `docs/maintainers/specs/0004-keyword-data-source-routing.md`. Latest numbers are cached on `keyword_metrics`. There is no call to Google's own Keyword Planner API.

**Site audits.** OpenSEO's crawler fetches the site itself. `src/server/workflows/siteAuditWorkflowCrawl.ts` leases URLs and calls `crawlPage`. The user agent is `OpenSEO-Audit/1.0` (`src/server/lib/audit/web-bot-auth.ts`). Findings are rows in `audit_issues`, typed by `src/shared/audit-issues.ts` (severity, title, explanation, `howToFix`). That crawl does not bill DataForSEO. Optional extras do: Lighthouse through DataForSEO (`src/server/lib/dataforseo/lighthouse.ts`, about $0.005 a call in `pricing.ts`) and JavaScript rendering through Context.dev when `CONTEXT_API_KEY` is set (`src/server/lib/audit/rendered-page.ts` calls `https://api.context.dev/v1/web/scrape/html`).

**Backlinks, domain stats, AI answers, local listings.** All DataForSEO, under `src/server/lib/dataforseo/` (`backlinks.ts`, `labs.ts`, `ai.ts`, `business.ts`). Raw price ceilings are in `src/server/lib/dataforseo/pricing.ts`.

**First-party Google data.** Search Console and GA4 use the site's own OAuth tokens (`src/db/gsc.schema.ts`, `src/db/ga4.schema.ts`). No DataForSEO charge. Setup docs in the repo point at `github.com/every-app/open-seo` (`src/shared/gsc.ts`, `src/shared/ga4.ts`).

**Cost shape.** A weekly rank check of 10 sites, 150 keywords, both devices, depth 40, one read is about $31 a month of raw DataForSEO. The price table is in "Data providers and cost" below. Labs and a backlink summary on intake are cents to a few dollars per site. AI visibility stays in the product and is the expensive outlier (about $0.10 and up per call).

## How reports are generated

The app does not write the report from a template engine. An agent does.

1. A skill such as `.agents/skills/seo-audit/SKILL.md` tells the agent which MCP tools to call (audit, rankings, keywords, backlinks, Search Console if connected).
2. The agent writes HTML: a verdict, one to three moves, and a data section. The shape is `.agents/skills/seo-report/SKILL.md`.
3. The agent calls `save_report` (`src/server/mcp/tools/report-tools.ts`). `ReportService` (`src/server/features/reports/services/ReportService.ts`) stores one HTML document plus a short summary on `reports` (`src/db/reports.schema.ts`). Saving again with the same id replaces the document. There is no version history.
4. A share token can publish `/s/<token>`. Map widgets in the HTML get a short-lived grant (`src/server/features/reports/reportMapGrant.ts`).

Report templates (`src/db/report-templates.schema.ts`, `list_report_templates`) are instructions for the agent, not a scoring program.

## What exists for recommendations

There is no recommendation table, no impact or effort score, and no JSON handoff for a coding agent.

What exists instead:

- Each audit issue has a human `howToFix` string (`src/shared/audit-issues.ts`). Issues are grouped by severity (`critical`, `warning`, `info`) in `ISSUE_SEVERITY_ORDER`. That order is not "most important change for this client."
- The seo-audit skill asks the agent to pick one to three prose moves and to explain why the runner-up lost. That judgment is in the skill text, not in tested code. The output is HTML for a person.
- Project memory (`src/db/project-context.schema.ts`) stores a business overview, competitors, key pages (`hub`, `spoke`, `money`, `other`), and a research log so the next run can reuse notes.

A person can hand the HTML report to an agent and hope it infers the edits. The fields the to-do list needs (priority rank, scores, exact change, acceptance check, dependencies, risk, human-approval flag) are not stored anywhere. The proposed schema is under "To-do list data model" below.

## Content writing: what exists

Nothing in the app writes a client page, a blog post, or a script.

What is nearby, and worth reusing as input, not as the writer:

- `writing_preferences` on project memory (`src/db/project-context.schema.ts`, edited in `src/client/features/projects/project-context/ProjectContextPage.tsx`). The hint in the UI is "Voice, words to avoid, topics that are off-limits." It is a free-text note a person or an agent types. The setup skill tells the agent to ask for voice and banned words and save them there (`.agents/skills/seo-project-setup/SKILL.md`). Report skills are told to respect that note. It is not a profile learned from sample pages.
- SAM, the in-app chat, can read up to about 10 pages of a new site and save a business overview and positioning (`src/server/features/sam/samSystemPrompt.ts`). That is intake, not a voice model, and it does not draft client content.
- The seo-audit skill can say "rewrite this page" or "add a page" inside a human HTML report. It does not write the page.
- `competitive-landscape` mentions a content brief as a next step. There is no brief generator.
- An old design note (`docs/maintainers/specs/0005-onboarding-agent.md`) lists "content briefs per theme" as a paid follow-up that was never built as a module.
- SAM's model is OpenRouter (`src/server/lib/openrouter.ts`). That is the only LLM client in the app. It is a candidate for the content studio, on Mitchell's own key, not through Every App. Which provider to use is still an open decision in PLAN.md.
- `.agents/skills/openseo-review-web-content/SKILL.md` reviews OpenSEO's own marketing site. It is not a client content tool.

A stored voice profile built from crawled samples, and a writer that fills pages, posts, and scripts from it, are new. Drafts should be rows the to-do list can point at. Brand voice capture (crawl samples versus notes the team edits, or both) is the open design question in PLAN.md.

## Component by component

Disposition is against Mitchell's goals: a SEMrush-style tool for this agency, initial reporting and rankings, a prioritized change list, an agent handoff, and a standalone self-host with only the MIT notice required.

| Component                                      | Where                                                                                                                                               | Disposition | Why                                                                                                                                                                                                                                             |
| ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Projects (one site each)                       | `projects` in `src/db/app.schema.ts`, `src/server/features/projects/`                                                                               | Reuse as-is | A project already has name, domain, country, and language. Version 1 is one project per client site.                                                                                                                                            |
| Teams                                          | `organization`, `member`, `invitation` in `src/db/better-auth-schema.ts`                                                                            | Reuse as-is | The agency workspace and invites already exist.                                                                                                                                                                                                 |
| Password accounts                              | `password` in `src/lib/auth-mode.ts`, Docker sign-in                                                                                                | Reuse as-is | This is the self-host login. First visitor creates the admin. Invites are links, not upstream email.                                                                                                                                            |
| Hosted accounts, billing, Every App login      | `hosted` and `everyapp` in `src/lib/auth-mode.ts`, `src/server/everyapp/`, `everyapp.config.ts`                                                     | Replace     | Those modes call OpenSEO Cloud or an Every App gateway. The shipped deploy uses `password` only.                                                                                                                                                |
| Keyword research                               | `src/server/features/keywords/`, `src/server/lib/dataforseo/labs.ts`, `google-ads.ts`                                                               | Reuse as-is | This is the initial keyword list and the metrics on it.                                                                                                                                                                                         |
| Rank tracking                                  | `src/server/features/rank-tracking/`, `RankCheckWorkflow.ts`, `rank_snapshots`                                                                      | Reuse as-is | This is the ranking snapshot and the history after the first check.                                                                                                                                                                             |
| DataForSEO client                              | `src/server/lib/dataforseo/`                                                                                                                        | Reuse as-is | The data vendor is DataForSEO on Mitchell's key, not OpenSEO's account.                                                                                                                                                                         |
| Site crawler                                   | `siteAuditWorkflowCrawl.ts`, `src/server/lib/audit/`                                                                                                | Modify      | The crawl stays. The user agent `OpenSEO-Audit/1.0` is sent to every client site, and `howToFix` links to openseo.so. Rename the agent string and drop those links so the product does not point at upstream.                                   |
| Audit issue catalog                            | `src/shared/audit-issues.ts`, `audit_issues`                                                                                                        | Modify      | Keep the issue types. Add the score and the handoff fields. The catalog is not a priority list.                                                                                                                                                 |
| Backlinks                                      | `src/server/lib/dataforseo/backlinks.ts`, `src/server/features/backlinks/`                                                                          | Reuse as-is | The backlink tools stay. Nothing new is required for the first version of the loop.                                                                                                                                                             |
| Domain and competitor overview                 | `src/server/features/domain/`, `get_domain_overview`                                                                                                | Reuse as-is | Useful context for the first report. Counts are DataForSEO estimates, not SEMrush's index.                                                                                                                                                      |
| Search Console and GA4                         | `src/server/features/gsc/`, `ga4/`                                                                                                                  | Modify      | Keep the integrations. They are optional and free. Replace the setup links that point at `github.com/every-app/open-seo` (`src/shared/gsc.ts`, `src/shared/ga4.ts`) with local notes.                                                           |
| HTML reports                                   | `src/server/features/reports/`, `seo-report` skill                                                                                                  | Modify      | Keep them for a person on the team. They are not the agent handoff. Remove the skill's link to openseo.so.                                                                                                                                      |
| seo-audit skill                                | `.agents/skills/seo-audit/SKILL.md`                                                                                                                 | Modify      | It already picks one to three human moves. It does not emit the scored JSON. Leave the prose report. Do not treat the skill as the prioritizer.                                                                                                 |
| MCP server                                     | `src/server/mcp/tools/`                                                                                                                             | Modify      | Keep the data tools. Add one read tool for the recommendation export. The published plugin points at `https://app.openseo.so/mcp` (`plugins/openseo/.mcp.json`). Point agents at this install's `/mcp`.                                         |
| Project memory                                 | `src/db/project-context.schema.ts`                                                                                                                  | Reuse as-is | Business overview, competitors, and money-page roles feed the scorer.                                                                                                                                                                           |
| AI visibility                                  | `src/server/features/ai-visibility/`                                                                                                                | Reuse as-is | Stays in the product. It is costly (about $0.10 and up per call in `pricing.ts`), so the plain-language UI should show that before a run.                                                                                                       |
| Local SEO except the heatmap                   | `src/server/features/local-seo/` business profile, reviews, questions                                                                               | Reuse as-is | Listings, reviews, and questions stay.                                                                                                                                                                                                          |
| Local map heatmap                              | `LocalRankGrid.tsx`, `LocalRankMap.tsx`, `src/server/workflows/LocalRankWorkflow.ts`, `get_local_rank_grid`, tables in `src/db/local-seo.schema.ts` | Replace     | OpenSEO's heatmap is a grid of map points with a Google rank at each point, fed by DataForSEO Maps and drawn on Google Maps tiles. Mitchell's own heatmap replaces this screen when he sends the files. Until then the screen is a placeholder. |
| Writing preferences                            | `writing_preferences` in `src/db/project-context.schema.ts`                                                                                         | Modify      | Keep the editable note. It is not a voice profile learned from the site. The content studio needs that richer profile. The design of it is open.                                                                                                |
| Content writer                                 | none                                                                                                                                                | Add         | There is no module to reuse. New: ideas, full pages, posts, and scripts in the client's voice, with drafts landing on the to-do list.                                                                                                           |
| SAM chat                                       | `src/server/features/sam/`, `src/server/lib/openrouter.ts`                                                                                          | Reuse as-is | The chat stays. It reads a site and saves notes. It does not write client pages. Any LLM for the content studio uses Mitchell's key, not the Every App gateway.                                                                                 |
| Self-host telemetry                            | `src/server/lib/self-host-telemetry.ts`, called from `src/server.ts`                                                                                | Replace     | Production Docker posts a daily heartbeat to PostHog with a key compiled into the file, unless an opt-out env is set. Delete it. An opt-out flag is not the design.                                                                             |
| Hosted PostHog, Loops, Dub, Trustpilot, Autumn | `src/server/lib/posthog.ts`, `src/server/email/loops.ts`, `src/server/referrals/dub.ts`, `src/server/trustpilot/`, `src/server/billing/autumn.ts`   | Replace     | Each calls a vendor OpenSEO uses for the hosted product. Password mode already skips most of them when the keys are absent. Remove the call sites so a stray key cannot turn them back on. The list is below.                                   |
| Marketing site                                 | `web/`                                                                                                                                              | Replace     | This is openseo.so, including a script tag for `analytics.everyapp.team` (`web/src/routes/__root.tsx`). Do not deploy it.                                                                                                                       |
| Upstream container image                       | `deploy/standalone/compose.yaml` default `ghcr.io/every-app/open-seo-standalone:latest`                                                             | Modify      | Build from this checkout with `deploy/standalone/compose.build.yaml`. Do not pull `:latest` from every-app. That pull is the update channel. There is no version-check HTTP call in `src/`.                                                     |
| Production workflows and Stripe app            | `.github/workflows/deploy-production.yml`, `deploy/alchemy/`, `deploy/stripe-app/stripe-app.json`                                                   | Replace     | They deploy or call `app.openseo.so`. Do not run them.                                                                                                                                                                                          |
| In-app "powered by" and docs links             | `src/routes/_app/support.tsx`, `src/client/features/every-app/MoveToEveryAppSettings.tsx`, `src/client/components/AuthErrorCard.tsx`                | Replace     | MIT does not require a credits page or these links. Remove them from the product.                                                                                                                                                               |
| Database layer                                 | `src/db/schema.ts`, Docker's celld and RustFS                                                                                                       | Reuse as-is | State stays on the machine that runs Compose. Do not add a third database.                                                                                                                                                                      |
| LICENSE                                        | `LICENSE`                                                                                                                                           | Reuse as-is | Copyright 2026 Ben Senescu and the MIT text stay. That is the legal minimum, together with the notice on substantial copied portions.                                                                                                           |

## What OpenSEO does not have

1. Tables `recommendation_runs` and `recommendations` (both dialects) for the ongoing to-do list. Schema below.
2. A deterministic scorer. Same fixture, same order. Scoring rules are below. Content drafts are a separate source of items, flagged for a person.
3. A mapper from every audit issue type, plus rank gaps and keyword gaps, into that list.
4. JSON and Markdown of the same items, for an agent. The HTML report stays for people.
5. A content studio: ideas, full pages, blog posts, and scripts in a stored brand voice, with the draft attached to a to-do item. Voice capture itself is an open design (PLAN.md).
6. A simpler shell around the loop, and a placeholder where the local heatmap is.
7. A deploy that builds the Docker image here and does not phone home. The Compose files exist. The "do not pull upstream" steps do not.

## To-do list data model

Existing rows stay the source of truth. A to-do item points at them. It does not copy the whole crawl.

`recommendation_runs`

| Field           | Type                                 | Notes                       |
| --------------- | ------------------------------------ | --------------------------- |
| id              | text, primary key                    |                             |
| projectId       | text, FK → projects                  | cascade on delete           |
| auditId         | text, FK → audits, nullable          | the crawl this list used    |
| rankCheckRunId  | text, FK → rank_check_runs, nullable | the snapshot this list used |
| createdByUserId | text                                 |                             |
| status          | `draft` \| `ready` \| `failed`       |                             |
| createdAt       | text, ISO timestamp                  |                             |

`recommendations`

| Field              | Type                                                                                         | Notes                                                                |
| ------------------ | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| id                 | text, primary key                                                                            | stable id for dependencies and the agent                             |
| runId              | text, FK → recommendation_runs                                                               |                                                                      |
| priorityRank       | integer                                                                                      | 1 is the first change to make                                        |
| impactScore        | integer 1–5                                                                                  |                                                                      |
| effortScore        | integer 1–5                                                                                  | 1 is a small text edit, 5 is server or WAF work                      |
| category           | `technical` \| `on-page` \| `content` \| `internal-linking` \| `indexation` \| `performance` |                                                                      |
| targetUrl          | text                                                                                         | the URL to edit. A new page uses the proposed path.                  |
| currentState       | text                                                                                         | what is true now, including "no title" or "ranks #14 on desktop"     |
| changeText         | text                                                                                         | the exact change, one action. For content, this points at the draft. |
| rationale          | text                                                                                         | why this rank, in a sentence                                         |
| evidenceJson       | text                                                                                         | parsed with the Zod object below                                     |
| acceptanceCheck    | text                                                                                         | how to know the change landed                                        |
| dependsOnJson      | text                                                                                         | JSON array of recommendation ids. Empty array if none.               |
| riskLevel          | `low` \| `medium` \| `high`                                                                  |                                                                      |
| needsHumanApproval | integer boolean                                                                              | true means an agent must not apply it until a person says yes        |
| sourceKind         | `audit_issue` \| `rank_gap` \| `keyword_gap` \| `content_draft`                              |                                                                      |
| sourceId           | text, nullable                                                                               | audit issue id, or content draft id                                  |

Content drafts need their own rows (client, kind of piece, voice profile id, body, status). The exact columns wait on the brand-voice decision. A draft that is ready for the site is a `content_draft` item on the list, with `needsHumanApproval` true until Mitchell says a person does not have to review it.

`evidenceJson`:

```ts
{
  auditIssueType?: string;
  auditIssueId?: string;
  keyword?: string;
  searchVolume?: number | null;
  position?: number | null; // null = not found in the check depth
  device?: "desktop" | "mobile";
  locationCode?: number;
  languageCode?: string;
  checkedAt?: string;
  pageRole?: "hub" | "spoke" | "money" | "other" | null;
  contentDraftId?: string;
}
```

### How rank is chosen

`priorityScore = impactScore * 10 - effortScore * 2 - riskPenalty`, with `riskPenalty` of 0 / 1 / 3 for low / medium / high. Sort by that score descending. Ties break by target URL, then id. `priorityRank` is that order, starting at 1.

Impact, in short:

- 5: a crawl or index blocker (`server-error`, `missing-title`, `blocked-page`, `redirect-loop`), or a money-page keyword with volume at least 500 sitting at position 11–20 or missing from the check.
- 4: `broken-internal-link` or `canonical-conflict`, or a money/hub keyword with volume at least 100 at position 4–10.
- 3: duplicate title, missing H1, thin content, or missing meta description on a key page. Also a keyword with volume at least 100 and no page.
- 2: those same on-page issues on other pages, orphan pages, missing alt on a key page.
- 1: title or meta length, heading skips, slow HTML, deep pages.

Effort: 1 for title, meta, H1, or alt. 2 for an internal link or a canonical that only needs to match. 3 for a body rewrite or placing a finished draft. 4 for a new URL. 5 for server, DNS, or WAF (`blocked-page`, `server-error`, rate limits).

Risk is high for redirects, canonical changes, noindex changes, deleting a URL, and any edit to a URL whose latest snapshot is position 1–3. Risk is medium for a body rewrite, a new page, or a title change on a URL at position 4–10. Everything else in the list is low.

`needsHumanApproval` is true when effort is 3 or more, risk is high, the item is a content draft, or the issue type is `noindex-page`, `canonicalized-page`, `canonical-conflict`, `redirect-chain`, or `redirect-loop`.

A blocker on a URL (impact 5) is a dependency of every other recommendation on that same URL.

The acceptance check for an audit issue is "a later audit of this URL does not raise `{issueType}`." A rank change is evidence, not proof the edit worked, so version 1 does not use a better position as the acceptance check. For a draft, the check is that the published URL contains the approved copy.

### Agent handoff

One run writes two files with the same items:

- `recommendations.json`: `{ "runId", "projectId", "domain", "generatedAt", "items": [ ... ] }`
- `recommendations.md`: a numbered list a person can paste into an agent chat

JSON item:

```json
{
  "id": "rec_title_home",
  "priorityRank": 1,
  "impactScore": 5,
  "effortScore": 1,
  "category": "on-page",
  "targetUrl": "https://example-hvac.example/",
  "currentState": "The homepage HTML has no <title>. Desktop rank check on 2026-11-28 did not find the site in the top 40 for \"furnace repair austin\" (volume 720).",
  "change": "Add a single <title> of about 50–60 characters that states the service and city. Use the H1 text when an H1 exists.",
  "rationale": "A missing title is a critical on-page issue in the audit catalog, and the page is marked money.",
  "evidence": {
    "auditIssueType": "missing-title",
    "auditIssueId": "iss_1",
    "keyword": "furnace repair austin",
    "searchVolume": 720,
    "position": null,
    "device": "desktop",
    "locationCode": 2840,
    "languageCode": "en",
    "checkedAt": "2026-11-28",
    "pageRole": "money"
  },
  "acceptanceCheck": "A later audit of https://example-hvac.example/ does not raise missing-title.",
  "dependencies": [],
  "riskLevel": "low",
  "needsHumanApproval": false
}
```

Markdown for that item:

```markdown
1. rec_title_home — on-page — impact 5 / effort 1 — risk low — approval not required
   URL: https://example-hvac.example/
   Now: The homepage HTML has no <title>.
   Change: Add a single <title> of about 50–60 characters that states the service and city.
   Because: Missing title on a money page. "furnace repair austin" volume 720, not in the top 40 on desktop, 2026-11-28.
   Done when: A later audit of this URL does not raise missing-title.
   Depends on: none
```

A content item, ranked on its own score, carries the draft id, `needsHumanApproval: true`, and a change line that says to publish the approved draft at the target URL. The agent stops on that flag until someone on the team approves the copy.

## Data providers and cost

Paid SEO data comes from DataForSEO. Self-hosting pays DataForSEO directly (or treg.to, which resells the same calls). Prices below are the raw USD upper bounds in `src/server/lib/dataforseo/pricing.ts` and `src/shared/rank-tracking.ts`.

| Data                                            | What the code calls                               | Rough raw cost                                                                                                                                                                                                                                                                            |
| ----------------------------------------------- | ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Keyword ideas, ranked keywords, domain overview | DataForSEO Labs                                   | $0.012 per task + $0.00012 per row. A few hundred rows is a few cents.                                                                                                                                                                                                                    |
| Search volume via Google Ads live               | `src/server/lib/dataforseo/google-ads.ts`         | $0.09 per task. Use this sparingly on intake.                                                                                                                                                                                                                                             |
| Rank check                                      | SERP Google Organic, standard queue               | At depth 40 (the default in `src/server/mcp/tools/create-rank-tracker.ts`): about $0.00255 per keyword per device per read. Both devices, one read: about $0.0051 per keyword. A second read can run when the first comes back empty (`MAX_READS_PER_CHECK` is 2), so budget double that. |
| Backlinks                                       | Backlinks API                                     | $0.024 per task + $0.000036 per row. A summary is a few cents. Pulling tens of thousands of rows is the way this gets expensive.                                                                                                                                                          |
| Lighthouse                                      | On-page Lighthouse, optional                      | About $0.005 per URL per strategy. The audit skill leaves it off unless someone asks.                                                                                                                                                                                                     |
| Site crawl                                      | The app's own crawler                             | No DataForSEO charge. JavaScript rendering needs a separate Context.dev key (`CONTEXT_API_KEY`). This repo does not record Context.dev's price.                                                                                                                                           |
| Google Search Console, GA4                      | The client's own Google account                   | No DataForSEO charge. Setup is a Google OAuth client.                                                                                                                                                                                                                                     |
| AI answer tracking                              | DataForSEO LLM mentions and live LLM responses    | About $0.10 plus $0.001 per row, and about $0.04–$0.18 per live answer. The feature stays. It is easy to spend real money if many prompts are tracked.                                                                                                                                    |
| In-app chat (SAM) and, later, content drafts    | OpenRouter today (`src/server/lib/openrouter.ts`) | Token priced. SAM already uses it. The content studio's provider is not chosen. Budget it separately from DataForSEO.                                                                                                                                                                     |
| Map tiles for the current heatmap               | Google Maps                                       | Used by OpenSEO's grid (`docs/GOOGLE_MAPS_SETUP.md`). Mitchell's replacement may not need this key.                                                                                                                                                                                       |

Worked example, raw DataForSEO, depth 40, both devices, one read, weekly: 10 sites × 150 keywords × $0.0051 × 4 checks is about $31 a month for rank tracking. An intake (Labs calls, one backlink summary, one audit with Lighthouse off) is typically under a few dollars per site. A DataForSEO account's minimum top-up is $50, and a new account includes $1 of test credit (`docs/DATAFORSEO_API_KEY.md`).

We do not use hosted openseo.so. `src/shared/billing.ts` marks that product's provider cost up by 28%. The pricing page in this repo lists SEMrush SEO at $139 a month for one user, 5 websites, and 500 tracked keywords, with extra users at $45 a month (`web/content/marketing/semrush-pricing.mdx`, written against semrush.com/pricing). Confirm those figures before cancelling a subscription.

What this does not buy, compared with SEMrush: a matching keyword and backlink index (counts will differ), years of rank history before the first check, or SEMrush's ads and traffic toolkits. Rank history starts the day tracking starts.

treg.to charges DataForSEO's rates without the $50 minimum. The DataForSEO notes in this repo say large trackers (thousands of keywords) are sized for your own DataForSEO account and are untested through treg.

## What calls upstream, and what we do about it

No request in the shipped app may contact OpenSEO, Every App, or their analytics. Third parties we choose (DataForSEO, Google if connected, and whichever LLM writes drafts) stay. They are not upstream.

There is no version-check request in `src/`. The update channel today is `docker compose pull` of `ghcr.io/every-app/open-seo-standalone:latest` (`deploy/standalone/compose.yaml`). We build our own image from `deploy/standalone/compose.build.yaml` and we do not pull that tag.

| What calls out           | Where                                                                                                                                                                       | When it fires today                                                                                                                                                                                                | What we do                                                                                                               |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| Self-host heartbeat      | `src/server/lib/self-host-telemetry.ts`, started from `src/server.ts` on every request except `/api/health`. MCP counts in `src/server/mcp/instrumentation.ts`              | Production Docker and Cloudflare self-host. Posts `self_host.heartbeat` to `https://us.i.posthog.com` with a PostHog key compiled into the file. Off only if `OPENSEO_TELEMETRY_DISABLED` or `DO_NOT_TRACK` is set | Delete the module and the call. Do not keep an opt-out switch as the design                                              |
| Hosted product analytics | `src/server/lib/posthog.ts`, `src/client/lib/posthog.ts`                                                                                                                    | `AUTH_MODE=hosted` and `POSTHOG_*` set                                                                                                                                                                             | Do not ship hosted mode. Remove the capture calls so the keys cannot be turned on later                                  |
| Autumn billing           | `src/server/billing/autumn.ts`. Metering returns early unless hosted (`src/server/billing/researchSpend.ts`)                                                                | Hosted credit checks, including the 28% markup                                                                                                                                                                     | Pay DataForSEO directly. Remove the Autumn client from the shipped path                                                  |
| Loops email              | `src/server/email/loops.ts`, `loops-client.ts`. First-audit mail returns if `LOOPS_API_KEY` is missing (`src/server/features/audit/services/firstAuditEmails.ts`)           | Hosted mail, and any deploy that has the key                                                                                                                                                                       | No key. Docker already copies an invite link instead of sending mail (`docs/SELF_HOSTING_DOCKER.md`). Delete the senders |
| Dub referrals            | `src/server/referrals/dub.ts` (`https://api.dub.co`)                                                                                                                        | Hosted signups                                                                                                                                                                                                     | Remove with hosted mode                                                                                                  |
| Trustpilot invites       | `src/server/trustpilot/`, called from `src/server/features/activation/mcpActivation.ts`                                                                                     | First MCP use when Trustpilot env vars exist                                                                                                                                                                       | No credentials. Remove the invite call                                                                                   |
| Every App gateway        | `AUTH_MODE=everyapp`, `@every-app/sdk`, `everyapp.config.ts`, `src/server/everyapp/`. OpenRouter can be aimed at the gateway (`src/server/lib/openrouter.ts`)               | An Every App install                                                                                                                                                                                               | Never set this mode. Do not run `everyapp install`. Content drafts, if they use an LLM, use Mitchell's own key           |
| Marketing site analytics | `web/src/routes/__root.tsx` loads `https://analytics.everyapp.team`                                                                                                         | Only if `web/` is deployed                                                                                                                                                                                         | Do not deploy `web/`                                                                                                     |
| Hosted deploys           | `deploy/alchemy/` (adopts app.openseo.so), `.github/workflows/deploy-production.yml` and `deploy-website.yml` (gated to `every-app/private-open-seo`)                       | Only if someone runs them                                                                                                                                                                                          | Do not run them                                                                                                          |
| Plugin MCP URL           | `plugins/openseo/.mcp.json` is `https://app.openseo.so/mcp`                                                                                                                 | If someone installs the upstream plugin                                                                                                                                                                            | Agents use this install's `/mcp`. Do not install the published plugin as-is                                              |
| Stripe marketplace app   | `deploy/stripe-app/stripe-app.json` base URL `https://app.openseo.so`                                                                                                       | If uploaded to Stripe                                                                                                                                                                                              | Do not upload it                                                                                                         |
| Docs and support links   | `src/routes/_app/support.tsx`, `src/shared/gsc.ts`, `src/shared/ga4.ts`, `src/shared/audit-issues.ts` (`howToFix` links to openseo.so), `.agents/skills/seo-audit/SKILL.md` | A person or an agent follows the link. The server does not call those URLs by itself                                                                                                                               | Delete the links. MIT does not require them                                                                              |
| Cloudflare Turnstile     | `src/client/features/auth/TurnstileWidget.tsx` loads `challenges.cloudflare.com`                                                                                            | Hosted signup and guest MCP connect                                                                                                                                                                                | Password-mode Docker does not use it. Do not ship hosted or guest signup                                                 |

DataForSEO (`https://api.dataforseo.com`, client in `src/server/lib/dataforseo/core.ts`) and optional Context.dev (`src/server/lib/audit/rendered-page.ts`) are calls we choose. Google is optional. The crawler fetches the site being audited. That is the audit, not a phone home.

We do not merge `every-app/open-seo` back in. A security fix upstream gets a deliberate review if Mitchell asks for it. It is not an automatic sync.
