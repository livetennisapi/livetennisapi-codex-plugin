# Changelog

All notable changes to this plugin are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.1.2] - 2026-12-30

### Changed
- `get_match_events`, `get_match_odds`, `get_rankings` and `player_stats` need
  Ultra. The Live Tennis API moved match events, market prices, the rankings
  listing and player records from Pro to Ultra on 30 December 2026. A Pro
  subscription that was active when the change took effect keeps these while
  it runs.
  The tool table and the plans table say so. PRO now reads BASIC's data with
  more requests.
- `tools.manifest.json` is the file the hosted server serves from
  `livetennisapi-mcp` 1.7.4. The tool count stays 25.
- The README no longer names a plan for an always-on dashboard.

## [1.1.1] - 2026-12-28

### Changed
- The tool table and the tool count are written from `tools.manifest.json` by
  `scripts/sync-tools.mjs`. CI fails when they are stale or when a count is
  typed by hand. The table lists the 25 tools the hosted endpoint serves.
- The hosted endpoint serves the same tools as the npm package. The note under
  1.1.0 that it serves 12 is out of date. The plans table and the plugin
  manifest now name the archive, rankings, player records, in-play statistics
  and charting, and carry no tool count.
- `tools.manifest.json` is the file the hosted server serves at
  `https://mcp.livetennisapi.com/tools.json`. `node scripts/sync-tools.mjs --fetch`
  refreshes it from there.

## [1.1.0] - 2026-08-07

### Added
- Plan column in the tool table and a combined plans + quotas table reflecting
  the quota grid of 2026-08-06: FREE 100/day, BASIC 1,000/day, PRO 10,000/day,
  ULTRA 500,000/day — with free-key polling guidance.
- Pointer to the `livetennisapi-mcp` npm package (local stdio) for the wider
  tool surface: results archive, rankings, in-play statistics, charting.
- CI and license badges; docs/Discord/org links.
- `scripts/truthcheck.sh` ground-truth guard, wired into CI.

### Changed
- Tour phrasing: ATP, WTA, Challenger, ITF and juniors (README and plugin
  manifest); keywords extended to match.
- ULTRA row no longer claims a "live feed" — the hosted MCP endpoint exposes
  tools only.
- Key placeholder in the quickstart now uses the real `twjp_…` prefix.

### Notes
- The tool table intentionally stays at the 12 tools the hosted endpoint at
  `mcp.livetennisapi.com` actually serves.

## [1.0.0] - 2026-07-22

### Added
- Initial release: Codex plugin + self-hosted marketplace registering the
  hosted Live Tennis API MCP endpoint (streamable HTTP), 12 read-only tools.
