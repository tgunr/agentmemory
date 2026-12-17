---
type: file_write
title: Create python process snapshot script
description: Writing snapshot.py to python-examine skill
resource: agentmemory://observation/obs_mtbe6dmv_12e5f129609a
tags: ["process monitoring", "RSS memory", "macOS ps command", "process classification", "file_write"]
timestamp: 2026-08-27T10:40:37.845750+00:00
source: agentmemory
session_id: 20260826_073709_cfde20
importance: 5
confidence: 1
---
# Summary

Created a specialized diagnostic script to monitor and classify Python processes based on memory consumption. This enables the 'python-examine' skill to provide visibility into Hermes fanout and identify high-memory model servers versus critical agent runtimes.

## Facts
- Script uses `ps -A -o pid,rss,args` to identify Python processes on macOS.
- Includes classification logic for specific components: turboquant, hermes_desktop, hermes_cli_serve, tui_gateway, slash_worker, mcp_watchdog, uvicorn, webui, and hermes_cli.
- Reports top N processes by Resident Set Size (RSS) and provides aggregated memory usage by category.
- Includes safety warnings distinguishing the TurboQuant-MLX model server from critical agent processes like tui_gateway.

## Concepts
- process monitoring
- RSS memory
- macOS ps command
- process classification

## Files
- `/Users/davec/.hermes/skills/macos/python-examine/scripts/snapshot.py`

_Importance: 5 · Confidence: 1_
