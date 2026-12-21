---
type: CommandRun
title: basic-memory MCP process and database state inspection
description: Terminal command run to check MCP processes, watchdog parents, relation count, and launchd status
resource: agentmemory://observation/obs_mtg2sdq2_364cbb39a1b4
tags: ["MCP process management", "basic-memory watchdog", "SQLite database inspection", "commandrun"]
timestamp: 2026-08-30T17:20:40.052668+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command was executed to inspect the basic-memory MCP infrastructure. It confirmed six MCP processes running under python watchdog scripts managed by hermes-agent (not launchd), and verified the memory database at /Users/davec/.basic-memory/memory.db contains 8 relations as expected.

## Facts
- Six basic-memory MCP processes found: PIDs 1677, 1680, 44342, 44369, 46511, 46532
- MCP watchdog parent processes are python scripts at /Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py
- Actual MCP processes run via /Users/davec/.local/share/uv/tools/basic-memory/bin/python3 /Users/davec/.local/bin/basic-memory mcp
- SQLite database at /Users/davec/.basic-memory/memory.db contains exactly 8 relations
- No launchd job exists for basic-memory; watchers are managed by hermes-agent watchdog scripts
- Command exit code was 0 with no errors

## Concepts
- MCP process management
- basic-memory watchdog
- SQLite database inspection

## Files
- `/Users/davec/.basic-memory/memory.db`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/Users/davec/.local/bin/basic-memory`

_Importance: 5 · Confidence: 1_
