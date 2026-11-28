# Plan: PowerFlo SEO tool

This product is for PowerFlo Digital / Mitchell Marketing. It starts from the open-source OpenSEO code ([every-app/open-seo](https://github.com/every-app/open-seo)). The only legal requirement we keep is the MIT copyright notice and license text in `LICENSE`, including that notice on substantial copied code. The product does not carry OpenSEO branding, a credits page, or links back to them.

It runs on Mitchell's own hosting. It does not call OpenSEO's GitHub, their website, their analytics, or Every App. We do not merge upstream updates. Detail on the code, costs, the to-do list format, and what phones home today is in [RESEARCH.md](./RESEARCH.md). Nothing is built until the decisions at the end are answered.

## Goal and who it's for

Replace SEMrush for the agency team that runs SEO on client accounts. The team should be able to add a client, see what is wrong and what is missing, get a ranked list of website changes an AI agent can carry out, and get full drafts of new pages and posts in that client's voice.

Clients do not need logins in the first version. The team works in one shared workspace.

## The core loop

1. **Onboard a client quickly.** A short guided flow: site, market, and a starting keyword set. Rankings for those keywords are saved so later checks can show movement.
2. **Run the site audit.** The crawl records what is broken or weak, and keyword gaps show what the site does not cover.
3. **Keep a to-do list.** Website improvements, most important first. Each item is written so an AI agent can make the change: the page, what is true now, the exact change, why, how to check it, and whether a person must approve it first. The list stays current as new audits and rank checks come in.
4. **Write the content.** Alongside that list, the tool creates content for the client: ideas, new website pages, blog posts, and scripts, written in that client's brand voice. Gaps from the audit and the keyword list feed the ideas. A finished draft becomes an item on the to-do list so the agent can put it on the site.

**Content principle.** Everything the tool writes, blog posts most of all, must be genuinely helpful and 100% focused on the person searching. Each piece answers what that searcher needs with the most useful information possible, not filler written for search engines or for the business's own sake. A draft that doesn't meet this bar does not go on the to-do list.

The tool prepares the work. It does not publish to a live client site, and it does not talk to GoHighLevel or any PowerFlo API, until Mitchell decides otherwise.

## Rebuild approach

Keep OpenSEO's data and its existing feature set: keyword research, rank tracking, audits, backlinks, competitors, AI visibility, Search Console, analytics, reports, and the rest. Rebuild the front of the app around the loop above so a non-programmer can run it.

One exception: the local map heatmap. OpenSEO already has one (a grid of Google Map points with a rank at each point). Mitchell has his own heatmap, built with Claude Code, and will send the files later. That screen becomes a placeholder until those files are wired in, in place of OpenSEO's grid. The rest of local SEO stays.

## Main pieces to change

- **Look and feel.** Simple guided flows, plain-language labels, and much less clutter. The home of a client is the loop: onboard, audit, to-do list, content. Advanced tools stay available, not in the way.
- **The to-do list.** OpenSEO does not have one. Audit findings and rank gaps are stored, and an agent can write a human report, but nothing scores a full change list for another agent.
- **Content studio.** New. Ideas, full page drafts, posts, and scripts in the client's voice, tied to the list. OpenSEO only stores a notes field called writing preferences. It does not learn a voice from the site or write the content.
- **Heatmap slot.** Placeholder for Mitchell's tool, replacing OpenSEO's map grid.
- **Standalone hosting.** Our own server build. Remove the heartbeat and other calls to OpenSEO's vendors. Drop in-product links to their docs and GitHub.

## What done looks like for v1

- A teammate can add a client site in a short guided flow and get an initial keyword and ranking snapshot.
- A site audit finishes and feeds the to-do list.
- The list is ordered most important to least, and can be handed to an AI agent as a file it can follow.
- The tool can propose content ideas from audit and keyword gaps, and fully write a page, a post, or a script in the client's voice. The draft shows up on the to-do list.
- Existing OpenSEO features still open from the client.
- The local heatmap is a labeled placeholder, ready for Mitchell's files.
- The app runs on Mitchell's host and does not contact OpenSEO or Every App.
- Someone who is not a programmer can finish the loop without hunting through settings.

## Verification

- `pnpm build` and `pnpm test` pass.
- Run the app on a site the team controls (not a live client, and not GoHighLevel or a PowerFlo API). Walk the loop: add the site, run the audit, read the list, generate one draft in a saved voice.
- Tests for list order and for "this draft is tied to this gap" use saved fixtures, not live paid APIs.

## Decided

- **Hosting (decision 1), November 28, 2026.** Cloudflare in Mitchell's own account. Not Docker on a server he controls, not OpenSEO's cloud, and not Every App.
- **SEO data account (decision 2), November 28, 2026.** DataForSEO direct as the backend data source, using Mitchell's existing DataForSEO connector and API key from earlier report pulls that worked. No new account setup. Not OpenSEO's hosted data and not treg.to. The key lives in the app's environment settings, never in the repo.
- **Brand voice (decision 3), November 28, 2026.** Combine both options. The tool crawls sample pages from the client's site into a stored voice profile the team can read and edit, and it also takes notes the team types in. The content studio writes from both. The owner intake questions for the typed-notes half are in [CONTENT-STYLE-QUESTIONS.md](./CONTENT-STYLE-QUESTIONS.md).
- **Draft writer provider (decision 4, part one), November 28, 2026.** Claude is the preferred LLM provider for writing content drafts. The API key goes in the app's environment settings, never in the repo.
- **Draft writing cost (decision 4, part two), November 28, 2026.** Claude spend for content writing stays under $8 per client per month. The app tracks Claude usage per client so the team can see it against that target.
- **Publish approval (decision 4, part three), November 28, 2026.** Approval is an on/off toggle per client or per workflow, not a hard requirement. Auto mode: the AI agent uploads and publishes drafts on its own. Approval mode: a person on the team must approve each draft before the agent publishes it. Default confirmed by Mitchell: new clients start in approval mode until the team switches them to auto.
- **Risky edit approver (decision 5), November 28, 2026.** Taz (operations/COO) is the named approver for risky edits: changes that could drop a ranking, such as redirects, deleting a page, or rewriting a page that already ranks well. These items stay flagged on the to-do list until Taz approves them, whatever the client's publish toggle is set to.
- **GitHub (decision 6), November 28, 2026.** Stop syncing with upstream, and move this fork to a standalone, private repository under mcmitch100 that is not a GitHub fork of every-app/open-seo. The move happens as its own step before the build starts, keeping the code history, this plan, and the MIT `LICENSE` with its copyright notice.

## Decisions needed before any build

1. **Hosting.** Decided November 28, 2026; see "Decided" above.
2. **SEO data account.** Decided November 28, 2026; see "Decided" above.
3. **Brand voice.** Decided November 28, 2026; see "Decided" above.
4. **Who writes the drafts.** Decided November 28, 2026; see "Decided" above.
5. **Who may approve risky edits.** Decided November 28, 2026; see "Decided" above.
6. **GitHub.** Decided November 28, 2026; see "Decided" above.
7. **Several sites per client.** Version 1 can be one site per client record. Say if a real account needs several sites grouped on day one.
