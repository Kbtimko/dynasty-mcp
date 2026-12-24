---
name: verify
description: Use when verifying a change to dynasty-mcp end to end, before claiming it works or opening a PR.
---
# Verify dynasty-mcp
Python 3.12 FastMCP server (Sleeper + FantasyCalc, read-only tools). Maintenance mode: active work is in dynasty-app.

## Setup
- `python3.12 -m venv .venv && .venv/bin/pip install -e ".[dev]"` (in a worktree, a venv outside the repo works too).
- Env names: `SLEEPER_USERNAME`, `SLEEPER_LEAGUE_ID` (both can instead come from `~/.config/dynasty-mcp/config.toml`; dynasty-app's `.env.local` has the same two). The league id is REQUIRED if the user is in several leagues, otherwise startup exits with "Ambiguous league". No API keys or other secrets are used.
- Without them: unit tests only (all HTTP is mocked with respx).

## Start
Isolate state so you don't touch the user's real config or cache DB (`~/Library/Application Support/dynasty-mcp/cache.db`):
```
mkdir -p /tmp/dmcp-home
HOME=/tmp/dmcp-home DYNASTY_TRANSPORT=http DYNASTY_HOST=127.0.0.1 DYNASTY_PORT=<port> \
  .venv/bin/python -m dynasty_mcp > /tmp/dmcp.log 2>&1 &
```
(with `SLEEPER_USERNAME` / `SLEEPER_LEAGUE_ID` exported). Ready: log shows `Uvicorn running on http://127.0.0.1:<port>`; endpoint is `/mcp`. Startup and first calls fetch the Sleeper players dataset (large, ~seconds). Stop with `kill $(lsof -ti tcp:<port> -sTCP:LISTEN)` and confirm the port is free; `rm -rf /tmp/dmcp-home`. Omit `DYNASTY_TRANSPORT` for stdio (how Claude Code launches it).

## Exercise
Call tools with the fastmcp client (installed with the package), run with `.venv/bin/python -I script.py`:
```python
async with Client("http://127.0.0.1:<port>/mcp") as c:
    print(sorted(t.name for t in await c.list_tools()))
    r = await c.call_tool("get_league_context", {}); print(r.structured_content)
```
1. `list_tools` → 13 tools: get_draft, get_free_agents, get_league_context, get_matchup, get_player_values, get_roster, get_team_value_breakdown, get_transactions, get_trending, list_rosters, refresh_cache, reset_optimizer, reset_trades.
2. `get_league_context` → dict with your `league_id`, `num_teams` 14, `your_roster_id`, `roster_slots`.
3. `get_roster`, `get_player_values`, `list_rosters`, `get_trending` → `is_error` False, non-empty data (list results come back in `.content` text, dict results in `.structured_content`).
4. `reset_optimizer` with `{"top_n": 1}` → `options[0]` with `protected` slots and `total_roster_value`.
5. Anything you changed: call that tool and compare with the logic in `src/dynasty_mcp/tools/`. `reset_trades` is slow with `min_edge=0`; pass `top_n`/`partner` to narrow.

## Data safety
Every tool only reads Sleeper and FantasyCalc (public GETs). The only writes are the local SQLite cache (`refresh_cache` rewrites it), which is why HOME is isolated. Never run `fly deploy` / `fly apps destroy`, and never point at `dynasty-mcp.fly.dev` expecting your change; it runs the deployed version. Don't edit the user's `~/.config` or MCP registration.

## Cloud
No secrets are needed for `.venv/bin/pytest`. Live checks need the Sleeper username and league id; without them say "live not verified".

## Done means
Report: pytest summary and exit code (run `pytest -q`; `tests/test_reset_trades.py` was very slow, over 4 minutes with no result when last tried, so run it separately with a generous limit and say what happened); the `list_tools` output; the raw (truncated) response for each tool you called; server log free of tracebacks; port freed. `tests/test_contract.py` (`DYNASTY_LIVE=1`) hung over 4 minutes when tried, so prefer the live tool calls above.
