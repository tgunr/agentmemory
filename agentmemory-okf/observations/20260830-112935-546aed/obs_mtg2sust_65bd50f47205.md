---
type: CommandRun
title: Clean check of basic-memory mcp processes after watchdog kills
description: Verified remaining basic-memory mcp processes and parent process status
resource: agentmemory://observation/obs_mtg2sust_65bd50f47205
tags: ["process management", "basic-memory mcp", "hermes gateway", "watchdog process", "commandrun"]
timestamp: 2026-08-30T17:21:02.183962+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 4
confidence: 1
---
# Summary

A cleanup/diagnostic command verified that three suspected watchdog PIDs were already terminated, inspected parent hermes gateway and isolated serve processes, and confirmed that one basic-memory mcp process still remains after the cleanup attempt. This indicates a single residual process may need further investigation or termination.

## Facts
- Initial clean check showed no real basic-memory mcp processes matching the filter (excluding ssh -o)
- Parent processes identified: PID 1657 (hermes gateway run --replace --external-supervisor), PID 42998 and 44943 (hermes serve --isolated instances)
- Watchdog PIDs 1677, 44342, 46511 were already gone (no kill needed)
- After 2-second wait, recheck found 1 remaining basic-memory mcp process
- Exit code 0, no errors reported

## Concepts
- process management
- basic-memory mcp
- hermes gateway
- watchdog process

_Importance: 4 · Confidence: 1_
