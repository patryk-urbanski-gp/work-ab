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

Do not fetch, pull, or push the original Rezerwo project repositories. For the workshop fork, follow [the root instructions](../../AGENTS.md) and `/PR`; do not push to the workshop upstream. Do not refresh a local wiki snapshot. If OpenWiki is needed and its tools are not available, ask the participant to connect MCP (see [OpenWiki](#openwiki)).

User-visible changes usually require checking the tests in `../rezerwo-e2e`.

## LSP

Do not look up or start the Docker LSP at the beginning of a task. Wait until the participant asks for LSP. Then follow that command, or the Docker instructions in `../../AGENTS.md`. Do not copy those instructions here.

## OpenWiki

OpenWiki is the workshop wiki, served as an MCP server by the `openwiki` service from `../../compose.yml` at `http://127.0.0.1:8787/mcp` (health check: `GET /health`). Start it from the workshop root with `docker compose up -d --wait`.

- Registration is per participant and is not stored in the repository. Do not add `.mcp.json`. The participant registers it with `claude mcp add --transport http --scope local openwiki http://127.0.0.1:8787/mcp`; MCP tools appear in Claude Code sessions started after registration (check with `/mcp`).
- Tools:
  - `openwiki_search` - `{ "query": "...", "wiki": "workshop" }`, returns matching page and section IDs.
  - `openwiki_read` - `{ "wiki": "workshop", "page": "openwiki/week-policy.md", "sections": ["finance-week"] }`, returns the section text.
- Known page: `openwiki/week-policy.md`, section `finance-week` - the office (finance) week used by REZ-101. The rule and its use with `Rezerwo.Finance.Weeks.FinanceWeek` are recorded in `.plans/REZ-101.md` ("Tydzień finansowy", "API `FinanceWeek`").
- When a plan uses a rule from OpenWiki, cite the wiki, page and section.

## Week policy

Do not answer week-policy questions from Git history, from `.docker` service data, or from a local wiki snapshot. The policy source is only the OpenWiki MCP connection. The REZ-101 open question is answered in `.plans/REZ-101.md` from OpenWiki `workshop` / `openwiki/week-policy.md` / `finance-week`.
