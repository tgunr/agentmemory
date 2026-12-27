---
type: CommandRun
title: MCP server invocation inventory from Hermes state databases
description: Python script queried four SQLite state.db files to count assistant tool_calls by MCP server name
resource: agentmemory://observation/obs_mxz2nm1o_1763d5f17b92
tags: ["MCP server inventory", "SQLite state database querying", "tool_calls analysis", "commandrun"]
timestamp: 2026-12-22T19:03:24.252681+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A Python script was run in the terminal to inventory MCP server usage across Hermes profile databases. It parsed assistant tool_call entries from SQLite message tables and aggregated invocation counts by server name and profile, revealing NextCloud and iMCP as the most frequently invoked servers primarily in the root profile.

## Facts
- Command executed in ~/.hermes using python3 heredoc, duration 3377ms, exit code 0
- Queried four databases: root state.db, profiles/default/state.db, profiles/systems/state.db, profiles/ctc/state.db
- Scanned messages table for assistant role with non-null tool_calls, extracting server names via regex mcp__([A-Za-z0-9_]+)__
- Top servers by invocation count: NextCloud (311 root), iMCP (310 root), agentmemory (50 root, 3 systems), apple_mcp (92 root, 12 systems), cloudflare (48 root, 19 systems)
- Command was auto-approved via saved 'always' approval after being flagged for script execution via heredoc

## Concepts
- MCP server inventory
- SQLite state database querying
- tool_calls analysis

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/default/state.db`
- `~/.hermes/profiles/systems/state.db`
- `~/.hermes/profiles/ctc/state.db`

_Importance: 5 · Confidence: 1_
