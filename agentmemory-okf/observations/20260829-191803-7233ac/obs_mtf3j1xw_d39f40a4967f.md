---
type: FileRead
title: reload.mcp handler with confirmation gate and compute-host routing
description: Lines 107-178 of methods_tools.py
resource: agentmemory://observation/obs_mtf3j1xw_d39f40a4967f
tags: ["MCP reload", "confirmation gate", "compute host routing", "agent tool snapshot refresh", "reload lock", "fileread"]
timestamp: 2026-08-30T00:53:38.320001+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

Read the reload.mcp handler in methods_tools.py. It implements a confirmation-gated MCP reload that invalidates prompt caches, routing compute-host sessions to a supervisor call while local sessions rebuild their agent tool snapshot from the live registry under a reload lock.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Method `reload.mcp` defined at line 107, takes rid and params dict
- Reads session from `_sessions` using params.session_id
- Confirmation gate checks `approvals.mcp_reload_confirm` config toggle (default true); without confirm=true returns status "confirm_required" with a warning message
- If session uses compute host (`_session_uses_compute_host`), calls `_get_compute_host_supervisor().reload_mcp()` and returns {"status": "reloaded", "turn_isolation": True, "host_ack": ack}
- Compute-host reload failures return error code 5019
- Otherwise imports shutdown_mcp_servers/discover_mcp_tools and calls refresh_agent_mcp_tools to rebuild the session's cached tool snapshot from the live registry
- Snapshot refresh runs under `_mcp_reload_lock` to prevent concurrent registry teardown

## Concepts
- MCP reload
- confirmation gate
- compute host routing
- agent tool snapshot refresh
- reload lock

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
