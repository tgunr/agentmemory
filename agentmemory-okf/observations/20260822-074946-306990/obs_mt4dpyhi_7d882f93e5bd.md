---
type: CommandRun
title: Diagnosed agentmemory standalone processes, basic-memory install, and Qdrant config
description: Terminal diagnostics on port 3111, MCP processes, and Qdrant config search; MCP connection test timed out
resource: agentmemory://observation/obs_mt4dpyhi_7d882f93e5bd
tags: ["agentmemory MCP server", "standalone mode", "basic-memory", "Qdrant vector DB", "MCP connection test", "commandrun"]
timestamp: 2026-08-22T12:53:28.659577+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 3
confidence: 1
---
# Summary

A diagnostic check was run to determine whether the agentmemory standalone MCP server was up and whether basic-memory or Qdrant were configured. The node processes are alive but no listener exists on port 3111, and the MCP connectivity test never completed within 30 seconds, suggesting the connection probe is hanging.

## Facts
- agentmemory standalone runs as node /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs with PIDs 82370, 28154, and 95977; a watchdog at PID 28153 spawns it via /Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py.
- Nothing is listening on port 3111 (lsof returned no matching listener; only localhost:wsynch was shown).
- basic-memory is a uv-managed Python tool: /Users/davec/.local/bin/basic-memory symlinks to /Users/davec/.local/share/uv/tools/basic-memory/bin/basic-memory.
- grep found "qdrant" only in .hermes/state.db.bak backups and the mlops/qdrant skill docs, not in active ~/.hermes or ~/.config/kilo config.
- "hermes mcp test agentmemory" hung and the 30s timeout killed it, exiting with code 124.

## Concepts
- agentmemory MCP server
- standalone mode
- basic-memory
- Qdrant vector DB
- MCP connection test

## Files
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`
- `/Users/davec/.local/bin/basic-memory`

_Importance: 3 · Confidence: 1_
