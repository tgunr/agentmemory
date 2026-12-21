---
type: Search
title: TERMINAL_CWD and terminal.cwd references across codebase
description: search_files for bridge/terminal patterns in *.py under hermes-agent
resource: agentmemory://observation/obs_mtk317m0_37a56d7fc4db
tags: ["TERMINAL_CWD environment variable", "terminal.cwd configuration", "cwd lock snapshot/restore pattern", "search"]
timestamp: 2026-09-02T12:38:36.741764+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 5
confidence: 1
---
# Summary

A code search for TERMINAL_CWD / terminal.cwd patterns found 218 matches across Python files in the hermes-agent project. Key locations include cron/scheduler.py which implements a snapshot/restore pattern for the TERMINAL_CWD environment variable around a cwd lock, tui_gateway/server.py which resolves and persists the working directory via both config and environment, and slash_commands.py with a partial match. The results were truncated, indicating more matches exist beyond the first 40.

## Facts
- Total match count: 218; output truncated at 40 results
- cron/scheduler.py snapshots TERMINAL_CWD before acquiring cwd lock (line 5815) and restores it in finally block (lines 6758-6765)
- tui_gateway/server.py resolves cwd via _launch_configured_cwd() or TERMINAL_CWD env or os.getcwd() (line 2475)
- tui_gateway/server.py writes terminal.cwd config key and sets os.environ["TERMINAL_CWD"] = cwd (lines 14419-14420)
- slash_commands.py has a truncated match near line 3434
- Search used output_mode content, limit 40, path /Users/davec/.hermes/hermes-agent

## Concepts
- TERMINAL_CWD environment variable
- terminal.cwd configuration
- cwd lock snapshot/restore pattern

## Files
- `/Users/davec/.hermes/hermes-agent/cron/scheduler.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/gateway/slash_commands.py`

_Importance: 5 · Confidence: 1_
