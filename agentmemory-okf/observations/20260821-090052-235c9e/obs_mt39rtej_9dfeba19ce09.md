---
type: FileRead
title: Read /reload-mcp implementation in methods_tools.py
description: Lines 130-169 of 2588 in tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mt39rtej_9dfeba19ce09
tags: ["MCP server reload", "tool registry refresh", "session agent tool snapshot", "compute host supervisor", "fileread"]
timestamp: 2026-08-21T18:15:10.743347+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

Read the /reload-mcp method implementation showing how MCP server reloads are handled: prompt cache invalidation warning, compute host delegation with error code 5019, and local session agent tool snapshot refresh via refresh_agent_mcp_tools under _mcp_reload_lock for concurrency safety.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py (2588 lines, 101056 bytes)
- Shown lines 130-169 covering the /reload-mcp handler body
- Handler warns that /reload-mcp invalidates the prompt cache and next message re-sends full input tokens
- If session uses compute host, calls _get_compute_host_supervisor().reload_mcp() and returns status reloaded with turn_isolation True
- Compute-host reload failure returns error code 5019
- Otherwise calls shutdown_mcp_servers, discover_mcp_tools, and defines _refresh_session_agent inner function
- _refresh_session_agent calls refresh_agent_mcp_tools with enabled_override from _load_enabled_toolsets() and quiet_mode=True
- Registry refresh runs under _mcp_reload_lock to prevent concurrent teardown during refresh
- Truncated output; hint suggests offset=170 to continue reading

## Concepts
- MCP server reload
- tool registry refresh
- session agent tool snapshot
- compute host supervisor

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
