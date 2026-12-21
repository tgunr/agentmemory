---
type: CommandRun
title: Diagnosed memory-pressure suspects: 82 node processes, no python/electron/chromium
description: Terminal diagnostic listing heavy CPU-time node PIDs to identify swap-heavy processes
resource: agentmemory://observation/obs_mta5ewij_6f3f425c2a3f
tags: ["process inspection", "memory pressure / swap usage", "node.js processes", "ps command", "commandrun"]
timestamp: 2026-08-26T13:47:33.016816+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 2
confidence: 1
---
# Summary

A terminal diagnostic was run to identify which applications are likely causing memory pressure or swap heavy behavior. The output shows a large number of node.js processes with the highest CPU-time usage, while python and Electron/Chromium processes are absent. This points to the node workload as the key suspect worth investigating next.

## Facts
- Command ran a ps-based diagnostic: listed processes matching node/python/ollama/Electron/Chrome/Safari/Firefox/Xcode/WeChat/Teams/Slack/Discord with PID, comm, and CPU time, then counted node, python, and electron/chromium processes.
- Result: 82 processes named 'node' (e.g. PIDs 4113, 4122, 4638, 5320, 26969, 31719 with CPU times 0:02.98, 0:02.83, 0:02.92, 0:02.19, 0:01.02); 0 python processes; 0 electron/Chromium processes.
- Exit code 0; no error output.
- Node processes dominate the suspect list, making them the primary candidates for memory pressure or swap usage on this machine.

## Concepts
- process inspection
- memory pressure / swap usage
- node.js processes
- ps command

_Importance: 2 · Confidence: 1_
