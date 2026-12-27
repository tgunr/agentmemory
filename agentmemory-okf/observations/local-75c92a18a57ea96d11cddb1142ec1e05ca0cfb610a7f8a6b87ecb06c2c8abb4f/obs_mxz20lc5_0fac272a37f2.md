---
type: CommandRun
title: MCP server tool usage analysis across Hermes state databases
description: Python script queried four SQLite DBs under ~/.hermes and aggregated tool call counts by server
resource: agentmemory://observation/obs_mxz20lc5_0fac272a37f2
tags: ["SQLite database analysis", "MCP server usage tracking", "tool call monitoring", "Hermes state DB", "commandrun"]
timestamp: 2026-12-22T18:45:30.245114+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

A diagnostic Python script was run against four Hermes SQLite state databases to count and date tool invocations grouped by MCP server name. The results show NextCloud and iMCP dominate usage in the root database, while default and systems databases contain minimal activity for apple_mcp and cloudflare. The ctc profile database is empty. This provides visibility into which MCP servers are actively being used and when they were last called.

## Facts
- Command executed: python3 heredoc script in ~/.hermes, duration 1671ms, exit code 0
- Databases queried: state.db, profiles/default/state.db, profiles/systems/state.db, profiles/ctc/state.db
- Query filters messages where tool_name LIKE '%__%' and extracts server name from parts[1] of split by '__'
- Top server by calls: NextCloud with 171 calls (all in root DB), last call 2026-11-26
- Second: iMCP with 163 calls (all in root DB), last call 2026-12-17
- apple_mcp: 48 root + 8 default = 56 total; cloudflare: 32 root + 6 systems = 38 total
- Only root and default and systems DBs have non-zero counts; ctc DB has zero across all servers
- Date range of observed calls: 2026-09-16 (macos_community) to 2026-12-21 (agentmemory)
- Command was auto-approved via saved 'always' approval after being flagged for script execution via heredoc

## Concepts
- SQLite database analysis
- MCP server usage tracking
- tool call monitoring
- Hermes state DB

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/default/state.db`
- `~/.hermes/profiles/systems/state.db`
- `~/.hermes/profiles/ctc/state.db`

_Importance: 4 · Confidence: 1_
