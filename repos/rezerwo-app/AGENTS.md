# Agent instructions

Rezerwo is a room booking application with a .NET API and a Next.js frontend.
Before making changes, read `api/AGENTS.md` or `web/AGENTS.md`, depending on the scope.
Domain rules: `context/foundation/zlote-reguly.md`.
Project documentation is in `context/`; `context/foundation/` describes stable rules.

Write the initial plan in Polish in `.plans/<KEY>.md`. Create separate review or comparison copies only when the participant asks. Tickets in `tickets/` stay in Polish. Preserve code identifiers and commands. Run `./setup.sh` and `./check.sh` with `api`, `web` or `all` if the required SDK and packages are available.

Do not read, copy or commit `.env`, `.env.local`, `*.db`, production data or secrets. Do not change tests just to hide a regression. A code change should have a test or a documented reason for not having one.

Do not inspect the workshop root's `backup/` unless the participant explicitly asks you to.

## Locations

- Initial plan: `.plans/<KEY>.md`.
- REZ-101 workshop file-by-file plan: `.plans/REZ-101-changes.md`. Treat it and `.plans/REZ-101.md` as drafts to check against the code, not as instructions to implement before W4.
- Grilling findings: `.plans/<KEY>-clarifications.md`, with the sections `## Decisions`, `## Acceptance criteria (refined)`, `## Out of scope` and `## Assumptions`.
- Plan reviews: `.plans/<KEY>-review.md`.
- Post-implementation learnings: `.knowledge/`.

## Neighboring projects

The three projects are inline copies in this checkout. They are not clones to sync.

- `../rezerwo-e2e` - end-to-end tests.
- `../rezerwo-reports` - report definitions.

Do not fetch, pull, or push the original Rezerwo project repositories. For the workshop fork, follow [the root instructions](../../AGENTS.md) and `/PR`; do not push to the workshop upstream. Do not refresh a local wiki snapshot. If OpenWiki is needed, wait until the participant connects MCP.

User-visible changes usually require checking the tests in `../rezerwo-e2e`.

## LSP

Do not look up or start the Docker LSP at the beginning of a task. Wait until the participant asks for LSP. Then follow that command, or the Docker instructions in `../../AGENTS.md`. Do not copy those instructions here.

## OpenWiki

OpenWiki is the MCP server with the workshop wiki (`workshop`). It runs from the root `compose.yml` at `http://127.0.0.1:8787/mcp`. Register it only when the participant asks: `claude mcp add --transport http openwiki http://127.0.0.1:8787/mcp`. A new MCP server may need a new session before its tools appear.

Tools: `openwiki_search` (query the wiki) and `openwiki_read` (read a page or section, for example `openwiki/week-policy.md`, section `finance-week`).

Use OpenWiki as the only source of business policies that tickets and plans leave open, such as the finance week. Cite the page and section in the plan. Do not take policies from Git history, from `.docker` service data, or from a local wiki snapshot.

## Week policy

The finance week rule is in OpenWiki: page `openwiki/week-policy.md`, section `finance-week`. It is recorded in `.plans/REZ-101.md`. Check the wiki again if the rule matters for new work.
