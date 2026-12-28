# Changelog

All notable changes to the Xverum MCP server are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/).

Maintained by Erez Bilu (erez.bilu@xverum.com).

## [Unreleased]

## [2.4.3] — 2026-12-28

### Added
- `README.md` Privacy & security: data sources, legal basis (Article 6(1)(f) GDPR) and opt-out
  (privacy@xverum.us) statements, and a closing sentence linking the Privacy Policy

### Changed
- `server.json` version bumped to 2.4.3

### Removed
- `README.md` "Profile data comes from Xverum's licensed professional-profiles dataset" bullet,
  replaced by the data-sources statement
- `README.md` bare "Privacy policy" link bullet, folded into the new closing sentence
- GDPR Compliant and CCPA Compliant badges from `README.md`

## [2.4.2] — 2026-11-30

### Changed
- `server.json` version bumped to 2.4.2
- `server.json` package points to `@xverum/mcp` 1.0.4 (was 1.0.3)
- `package.json` version bumped to 1.0.4 (was 1.0.3). Glama reads it; npm shows it once 1.0.4 is published
- `docs/tools.md` and `README.md` describe every tool as read-only again (2.4.1 said `readOnlyHint: false`), as the server advertises

### Removed
- `classification_degraded` error from `docs/troubleshooting.md`: the server no longer sends it. A query-parser outage is `upstream_unavailable`

## [2.4.1] — 2026-11-03

Published to the MCP Registry and to GitHub directly, not from a tag here. No server change:
prod still reports `serverInfo.version` 2.4.0.

### Added
- `LICENSE` (MIT)
- Privacy policy link in `README.md`
- Docs link (`https://ask.xverum.com/docs/mcp-server`) in `llms.txt`

### Changed
- `server.json` package points to `@xverum/mcp` 1.0.3 (was 1.0.2)
- `package.json` version bumped to 1.0.3 (was 1.0.2)
- `server.json` version bumped to 2.4.1
- `README.md` and `docs/tools.md`: tools no longer described as read-only; annotated `readOnlyHint: false`, `destructiveHint: false`, since calls spend credits
- `docs/quickstart.md`: nine tools (was five); credit costs link to the README
- `llms.txt`: `enrich_company_xverum` parameter is `company_id` (was `id`); Website link is `https://ask.xverum.com` (was `https://xverum.com`)
- `docs/tools.md`: the `predict_job_change_xverum` parameter table lists the type instead of the location; `seniority` dropped from the `enrich_person_xverum` example response (it is never returned)
- `.gitignore` ignores `.DS_Store`, `.claude/` and `key.pem`

### Removed
- `invalid_api_key` row from `docs/troubleshooting.md` (OAuth only, no API keys)
- `package-lock.json`
- Smithery badge from `README.md`

## [2.4.0] — 2026-11-01

### Added
- `get_email_xverum` tool: get the verified business email for one person by id. Cost: 2 credits when found, 0 when not found
- `get_phone_xverum` tool: get the verified phone number for one person by id. Returns up to 3 numbers in E.164 format. Cost: 6 credits when found, 0 when not found
- `find_person_by_email_xverum` tool: find the person behind a work email address. Returns profile summary with id. Cost: 1 credit per match, 0 when no match
- `find_person_by_phone_xverum` tool: find the person behind a phone number. Returns profile summary with id. Cost: 1 credit per match, 0 when no match
- New tool sections added to `docs/tools.md`, `llms.txt` and `README.md`
- `pricing.json` updated with new tool costs
- Examples 6–9 added to README

### Changed
- Server now exposes nine tools (was five)
- `server.json` version bumped to 2.4.0

## [2.3.1] — 2026-09-29

### Changed
- `server.json` package points to `@xverum/mcp` 1.0.2 (was 1.0.1)
- `package.json`: added `publishConfig` (`"access": "public"`) for the scoped npm publish
- `server.json` version bumped to 2.3.1

## [2.3.0] — 2026-09-29

### Added
- `search_company_xverum` tool: search 54M company records with a natural-language query. Returns ranked company summary cards with id, name, headquarters, industry, employee count, website and founding year. Cost: 1 credit per result
- `enrich_company_xverum` tool: get the full record for one company by id — description, specialties, office locations, organisation type and follower count. Cost: 4 credits per company
- Company tool sections added to `docs/tools.md`, `llms.txt` and `README.md`
- "Ask for companies" section in `docs/quickstart.md`
- `glama.json` (Glama maintainers)
- Examples 4 and 5 (company search and company enrichment) added to README

### Changed
- Server now exposes five tools (was three); `docs/quickstart.md` credit costs cover companies
- `package.json` description now "Find and enrich people from 750M professional profiles, with Next Move Signal job-change scores."; keywords add `company-search`, `company-enrichment`, `market-research`, `job-change-prediction` and `next-move-signal`
- `package.json` version bumped to 1.0.2 (was 1.0.1)
- `server.json` version bumped to 2.3.0

## [2.2.7] — 2026-09-17

### Changed
- Registry version bumped to 2.2.7 in server.json to re-align with MCP Registry after intermediate patches (2.2.3–2.2.6) were published without tagged releases

## [2.2.6] — 2026-09-16

### Added
- `CHANGELOG.md` (Keep a Changelog format) covering all releases from 0.1.0 onward
- `docs/versioning.md` — versioning scheme (semver) and 90-day deprecation policy
- Linked versioning doc from README

### Removed
- Stale `publishConfig` block from `package.json`

## [2.2.5] — 2026-09-15

### Added
- No-prediction example in `docs/tools.md` (`credits_used: 0`)
- Example 3 (predict job changes) in README

### Changed
- `docs/tools.md` predict_job_change section rewritten with accurate response schema (`has_prediction`, `score`, `signal_date`, `reasoning`); no-prediction responses and deduped retries are free
- Registry version aligned with repo `server.json`

## [2.2.4] — 2026-09-14

### Changed
- `server.json` package points to `@xverum/mcp` 1.0.1 (was 1.0.0)

## [2.2.3] — 2026-09-14

### Fixed
- `invalid_api_key` error row removed from `docs/authentication.md` (OAuth only, no API keys)

## [2.2.2] — 2026-09-14

### Changed
- npm package consolidated to `@xverum/mcp` (scoped); `xverum-mcp` is deprecated and redirects to `@xverum/mcp`. `server.json` package points to `@xverum/mcp` 1.0.0 (was `xverum-mcp` 1.0.1)
- `package.json` renamed to `@xverum/mcp`, version 1.0.1 (was `xverum-mcp` 1.0.2)
- `package.json` `homepage` is `https://ask.xverum.com/docs/mcp-server` (was `https://ask.xverum.com`)
- `websiteUrl` corrected to `https://ask.xverum.com/docs/mcp-server` (was `ask.xverum.com`)

## [2.2.1] — 2026-09-10

### Changed
- `server.json` version bumped to 2.2.1

## [2.2.0] — 2026-09-09

### Added
- `@xverum/mcp` 1.0.0 published to npm — scoped stdio proxy to the hosted server
- MCP Registry record now declares the npm package

## [2.1.0] — 2026-09-08

### Added
- `xverum-mcp` npm package (stdio proxy wrapper) — first npm publish
- `bin/xverum-mcp.js` CLI entry point using `mcp-remote`
- `package.json` with `mcpName`, bin entry, and SEO keywords

## [2.0.0] — 2026-09-01

### Changed
- **Transport upgrade:** streamable-http protocol
- **Auth overhaul:** migrated from API keys to OAuth — no secrets to manage
- MCP Registry live as `com.xverum/mcp`
- Smithery listing added
- One-click install badges for Cursor and VS Code
- `claude mcp add` snippet moved above the fold
- llms.txt restored to repo

## [1.0.1] — 2026-08-31

### Fixed
- Tool descriptions and credit costs aligned across README and docs
- `insufficient_tokens` error renamed to `out_of_credits`
- `predict_job_change_xverum` documented in tools.md
- Pricing link added to Credits section
- MCP Registry links uncommented (namespace now registered)

## [1.0.0] — 2026-08-30

### Added
- **Initial public release**
- Three tools: `search_people_xverum`, `enrich_person_xverum`, `predict_job_change_xverum`
- 750M professional profiles, licensed dataset (no scraping)
- OAuth authentication
- MIT license
- Full documentation: quickstart, tools reference, authentication, troubleshooting
- llms.txt for agent discoverability
- GDPR/CCPA compliance badges

## [0.1.0] — 2026-08-18

### Added
- Initial commit: server.json, README, docs structure
