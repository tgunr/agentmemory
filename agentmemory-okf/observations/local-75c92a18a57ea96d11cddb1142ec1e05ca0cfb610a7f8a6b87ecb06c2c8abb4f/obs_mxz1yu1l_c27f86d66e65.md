---
type: CommandRun
title: MCP server usage statistics across all state.db files
description: Aggregated tool_name counts grouped by MCP server prefix from 4 databases
resource: agentmemory://observation/obs_mxz1yu1l_c27f86d66e65
tags: ["MCP server usage analytics", "SQLite aggregation", "tool_name prefix parsing", "commandrun"]
timestamp: 2026-12-22T18:44:08.217369+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

A Python script aggregated MCP server call counts from the messages table across four Hermes state.db databases. NextCloud and iMCP dominate usage (~170 calls each), while apple_mcp and cloudflare are mid-tier. Several servers show minimal single-digit usage, suggesting candidate candidates for removal or consolidation.

## Facts
- Queried 4 SQLite databases: state.db, profiles/systems/state.db, profiles/ctc/state.db, profiles/default/state.db
- Tool names containing '__' were split to extract MCP server name (parts[1])
- Top servers by call count: NextCloud 171, iMCP 163, apple_mcp 56, cloudflare 38, agentmemory 25
- Lower-usage servers: redmine 6, BTT 5, docmost 4, cloud 3, desktop_commander 1, macos_community 1, ollama_router 1, zen 1
- Timestamps span Unix epoch range ~1787506567 to ~1797865297
- agentmemory has the latest activity (last ~1797865297); desktop_commander only one call

## Concepts
- MCP server usage analytics
- SQLite aggregation
- tool_name prefix parsing

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/systems/state.db`
- `~/.hermes/profiles/ctc/state.db`
- `~/.hermes/profiles/default/state.db`

_Importance: 4 · Confidence: 1_
