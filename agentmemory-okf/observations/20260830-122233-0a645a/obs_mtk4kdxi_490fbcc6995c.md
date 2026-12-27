---
type: CommandRun
title: Check port 8080 and Python processes on pve.local
description: SSH diagnostic via terminal hook
resource: agentmemory://observation/obs_mtk4kdxi_490fbcc6995c
tags: ["port 8080", "Python processes", "SSH diagnostics", "lsof", "fuser", "ss", "OctoPrint", "Hermes MCP agent", "commandrun"]
timestamp: 2026-09-02T13:21:31.010115+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 2
confidence: 1
---
# Summary

Ran an SSH diagnostic on pve.local to identify what is listening on port 8080 and list Python processes. lsof/fuser were unavailable and ss showed nothing on 8080, indicating nothing is bound to that port. Several Python processes were found, including OctoPrint on port 5000 and the Hermes agent/dashboard stack on ports 9119 and 127.0.0.1 dynamic ports.

## Facts
- Executed command on pve.local via SSH with 10s timeout
- lsof and fuser not available on remote host
- No process found listening on port 8080
- OctoPrint running as PID 6509 on port 5000 with config /home/davec/.prusa-XL/config.yaml
- Hermes dashboard running as PID 2254351 on port 9119
- Multiple mcp_stdio_watchdog.py processes spawned under Hermes agent PIDs
- Other Python processes include syncoid-runner, system-config-printer applet, hermes serve, tui_gateway.entry

## Concepts
- port 8080
- Python processes
- SSH diagnostics
- lsof
- fuser
- ss
- OctoPrint
- Hermes MCP agent

_Importance: 2 · Confidence: 1_
