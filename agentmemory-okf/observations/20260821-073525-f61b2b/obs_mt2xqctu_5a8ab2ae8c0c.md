---
type: CommandRun
title: Verify keep-alive script behavior after killing processes
description: Testing process recovery for imcp-server and watchdog
resource: agentmemory://observation/obs_mt2xqctu_5a8ab2ae8c0c
tags: ["process watchdog", "keep-alive script", "process recovery", "commandrun"]
timestamp: 2026-08-21T12:38:07.216398+00:00
source: agentmemory
session_id: 20260821_073525_f61b2b
importance: 5
confidence: 1
---
# Summary

The command tested whether the keep-alive script successfully recovers the iMCP GUI application after the standalone MCP bridge and watchdog processes are killed. The output confirms the script is still active and the GUI app has been restored.

## Facts
- Killed imcp-server (47106) and watchdog (47102).
- The keep-alive script (/Users/davec/.local/bin/keep-imcp-alive.sh) remained running (PID 1288).
- The iMCP GUI app was successfully restarted/detected (PID 1321).

## Concepts
- process watchdog
- keep-alive script
- process recovery

## Files
- `/Users/davec/.local/bin/keep-imcp-alive.sh`
- `/Applications/iMCP.app/Contents/MacOS/iMCP`

_Importance: 5 · Confidence: 1_
