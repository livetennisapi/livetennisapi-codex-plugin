<div align="center">

<img src="https://raw.githubusercontent.com/livetennisapi/.github/main/profile/banner.jpg" alt="Live Tennis API" width="640">

# Live Tennis API — Codex plugin

**Codex plugin for the [Live Tennis API](https://livetennisapi.com).**

Live tennis scores, fixtures, players, results, rankings, odds and model analysis for
[OpenAI Codex](https://developers.openai.com/codex/), via the hosted
[Live Tennis API](https://livetennisapi.com/) MCP server. It covers ATP, WTA,
Challenger, ITF and juniors.

[![ci](https://github.com/livetennisapi/livetennisapi-codex-plugin/actions/workflows/ci.yml/badge.svg)](https://github.com/livetennisapi/livetennisapi-codex-plugin/actions/workflows/ci.yml)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[**Documentation**](https://docs.livetennisapi.com) · [**Pricing**](https://livetennisapi.com/pricing) · [**Get a free API key**](https://livetennisapi.com/subscribe/free)

</div>

---

Nothing to install. The server is hosted at `https://mcp.livetennisapi.com/mcp`
and Codex talks to it over streamable HTTP. The same server runs locally over
stdio as the [`livetennisapi-mcp`](https://github.com/livetennisapi/livetennisapi-mcp)
npm package.

## Requirements

- Codex CLI **v0.117.0 or newer** (plugins landed in 0.117.0). Verified against
  `codex-cli 0.130.0`.
- A Live Tennis API key — [get a free one](https://livetennisapi.com/subscribe/free).

## Get your key into the environment

Both install routes read the key from the `LIVETENNISAPI_KEY` environment
variable. The key is never written into a config file.

```bash
export LIVETENNISAPI_KEY="twjp_your_key_here"   # add to ~/.bashrc or ~/.zshrc
```

`tools/list` works without a key; individual tool calls need one.

## Install — route 1: marketplace

Add this repo as a plugin marketplace:

```bash
codex plugin marketplace add livetennisapi/livetennisapi-codex-plugin
```

Then open Codex and install **Live Tennis API** from the plugin picker.

> On Codex 0.130.0 the `codex plugin` CLI only manages *marketplaces*
> (`add` / `upgrade` / `remove`) — there is no `codex plugin install`
> subcommand. Adding the marketplace registers it; installing the plugin from
> it is done inside Codex. If you would rather not use the picker, use route 2,
> which is a single command and does not depend on the plugin system at all.

To remove the marketplace again:

```bash
codex plugin marketplace remove livetennisapi
```

## Install — route 2: plain MCP server (one command)

This skips the plugin system and registers the endpoint directly. It is the
fastest path and works on any Codex with remote MCP support:

```bash
codex mcp add livetennisapi \
  --url https://mcp.livetennisapi.com/mcp \
  --bearer-token-env-var LIVETENNISAPI_KEY
```

That writes the following into `~/.codex/config.toml`:

```toml
[mcp_servers.livetennisapi]
url = "https://mcp.livetennisapi.com/mcp"
bearer_token_env_var = "LIVETENNISAPI_KEY"
```

You can also add that block by hand. Use `bearer_token_env_var`, not
`bearer_token` — the latter would put your key in a plaintext config file.

Verify it registered:

```bash
codex mcp list
# Name           Url                                Bearer Token Env Var  Status   Auth
# livetennisapi  https://mcp.livetennisapi.com/mcp  LIVETENNISAPI_KEY     enabled  Bearer token
```

Remove with `codex mcp remove livetennisapi`.

## Tools

<!-- livetennisapi-mcp:table begin (written by scripts/sync-tools.mjs from tools.manifest.json, do not edit) -->
All 25 tools are read-only. A tool above your plan is not an error. It answers with a plain-English note naming the plan it needs.

| Tool | Title | Plan |
|------|-------|------|
| `get_live_matches` | Live matches | Free |
| `get_upcoming_matches` | Upcoming matches | Free |
| `get_match` | Match detail | Free |
| `get_match_score` | Match score | Free |
| `search_players` | Search players | Free |
| `get_player` | Player profile | Free |
| `get_fixtures` | Fixture schedule | Free |
| `search_tournaments` | Tournament catalogue | Free |
| `get_tournament` | Tournament detail | Free |
| `get_recent_results` | Recent results | Basic or any History plan |
| `search_archive_matches` | Results archive (1968–2022) | Basic or any History plan |
| `get_archive_match` | Archive result detail | Basic or any History plan |
| `search_archive_players` | Archive player bios | Basic or any History plan |
| `get_archive_career` | Archive career aggregates | Basic or any History plan |
| `get_h2h` | Head-to-head | Basic or any History plan |
| `get_match_events` | Match timeline | Ultra |
| `get_match_odds` | Match market prices | Ultra |
| `get_rankings` | Rankings listing | Ultra |
| `player_stats` | Player record and splits | Ultra |
| `get_match_analysis` | Model analysis | Ultra |
| `get_player_rankings` | Player rankings as of a date | Ultra |
| `get_match_statistics` | Match statistics | Ultra |
| `get_charting_player` | Charting: player career profile | Ultra |
| `get_charting_match` | Charting: one match, every stat family | Ultra |
| `check_api_status` | API status and plan | No key needed |

Generated from the tool list of `livetennisapi-mcp` 1.7.4.
<!-- livetennisapi-mcp:table end -->

Any History plan also covers the Basic history tools, on top of a free key.

## Plans and quotas

`check_api_status` reports the plan attached to your key.

| Plan | Adds | Per minute | Per day | Price |
|---|---|---:|---:|---|
| FREE | Live and upcoming matches, scores, players, fixtures, tournaments | 30 | 100 | $0 |
| BASIC | + recent results, the 1968 to 2022 archive and head-to-heads (also via any History plan) | 60 | 1,000 | $9.99/mo |
| PRO | BASIC's data, with more requests | 300 | 10,000 | $29.99/mo |
| ULTRA | + match timelines, market prices, ranking tables, player records, in-play statistics, charting, rankings as of a date and model analysis | 600 | 500,000 | $99.99/mo |

Match timelines, market prices, ranking tables and player records were on PRO
until 30 December 2026. A Pro subscription that was active when the change
took effect keeps these while it runs.

On a free key (100 requests/day), poll no faster than every 15 minutes.

## Try it

```
Which tennis matches are live right now?
Show me today's upcoming ATP fixtures.
What are the odds on the Alcaraz match?
```

## Links

- [Live Tennis API](https://livetennisapi.com/)
- [Docs](https://docs.livetennisapi.com)
- [Free key](https://livetennisapi.com/subscribe/free)
- [Discord](https://discord.gg/f8WUZHgDm6)
- [GitHub org](https://github.com/livetennisapi)
- [MCP server source](https://github.com/livetennisapi/livetennisapi-mcp)

## License

MIT — see [LICENSE](./LICENSE).

## Affiliate program

Know developers who need tennis data? The [affiliate program](https://affiliates.livetennisapi.com/program) pays 51% recurring commission for the life of every referred subscription — 30-day cookie, and the people you refer get 10% off.
