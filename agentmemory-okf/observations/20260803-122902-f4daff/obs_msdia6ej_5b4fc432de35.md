---
type: CommandRun
title: MCP Router app processes confirmed running (4 processes)
description: ps aux check for local MCP Router installation on macOS
resource: agentmemory://observation/obs_msdia6ej_5b4fc432de35
tags: ["MCP Router", "process inspection with ps aux", "Electron helper processes", "macOS local service debugging", "commandrun"]
timestamp: 2026-08-03T17:31:23.752511+00:00
source: agentmemory
session_id: 20260803_122902_f4daff
importance: 3
confidence: 1
---
# Summary

The agent inspected the process table to verify the local MCP Router desktop app was running. Four Electron processes were found, all started at Sat11AM and owned by user davec, indicating the MCP Router app (with renderer, GPU, and network service helpers) is alive and long-running. This confirms the local MCP routing server/UI is active before further interaction or debugging.

## Facts
- Command: ps aux | grep -i "MCP Router" | grep -v grep, exit code 0
- Main app PID 20287: /Applications/MCP Router.app/Contents/MacOS/MCP Router, started Sat11AM, 2:51.31 CPU time
- Renderer helper PID 36045 (--type=renderer), 3:04.61 CPU time
- Network service helper PID 20639 (--type=utility, network.mojom.NetworkService), 0:09.38 CPU time
- GPU process helper PID 20638 (--type=gpu-process), 3:49.94 CPU time
- All processes owned by user davec; user data dir: /Users/davec/Library/Application Support/MCP Router
- Electron-based app (app.asar resources, --enable-sandbox, Electron feature flags present)

## Concepts
- MCP Router
- process inspection with ps aux
- Electron helper processes
- macOS local service debugging

## Files
- `/Applications/MCP Router.app/Contents/MacOS/MCP Router`
- `/Users/davec/Library/Application Support/MCP Router`

_Importance: 3 · Confidence: 1_
