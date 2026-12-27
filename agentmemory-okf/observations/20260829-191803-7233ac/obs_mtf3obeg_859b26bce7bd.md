---
type: CommandRun
title: Desktop MCP server process hierarchy investigated
description: Terminal command traced parent chains of npx MCP servers and checked Hermes desktop config files
resource: agentmemory://observation/obs_mtf3obeg_859b26bce7bd
tags: ["MCP server process hierarchy", "Hermes desktop app", "npx MCP servers", "stdio watchdog process", "commandrun"]
timestamp: 2026-08-30T00:57:43.858340+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

A shell command traced the parent chain of four desktop npx MCP server processes, revealing they are child processes of a Hermes CLI instance (hermes_cli.main --profile ai serve), which itself is a child of the Hermes desktop app. The investigation also checked for open MCP config files on the desktop app process and listed MCP-related files in ~/.hermes/, finding schema caches, migration scripts, and no open profile configs.

## Facts
- Four python watchdog processes (PIDs 36433, 36434, 36437, 36439) all share PPID 36422 and launch MCP servers via mcp_stdio_watchdog.py
- Process chain: node standalone.mjs (36440) -> watchdog (36433) -> hermes_cli serve (36422) -> Hermes desktop app (99019, PPID 1)
- Hermes CLI runs with profile "ai" serving on 127.0.0.1 port 0 from /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- lsof on desktop app PID 35959 found no open config/mcp/profiles/json/hermes files
- MCP-related files exist under /Users/davec/.hermes/ including auth.json, cache/mcp_schema_cache.json, hermes-agent/mcp_serve.py, scripts/migrate_mcp.py, scripts/remove_mcp_router.py, and .mcp-discovery.lock

## Concepts
- MCP server process hierarchy
- Hermes desktop app
- npx MCP servers
- stdio watchdog process

## Files
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`
- `/Users/davec/.hermes/cache/mcp_schema_cache.json`
- `/Users/davec/.hermes/scripts/migrate_mcp.py`
- `/Users/davec/.hermes/scripts/remove_mcp_router.py`
- `/Users/davec/.hermes/.mcp-discovery.lock`

_Importance: 5 · Confidence: 1_
