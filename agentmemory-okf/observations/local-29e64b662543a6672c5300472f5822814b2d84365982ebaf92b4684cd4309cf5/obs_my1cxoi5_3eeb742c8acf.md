---
type: CommandRun
title: Process inspection of node/iii agents exited with code 2
description: Terminal command listing memory-heavy processes and probing /proc/2060666
resource: agentmemory://observation/obs_my1cxoi5_3eeb742c8acf
tags: ["process monitoring", "/proc filesystem", "agentmemory", "iii agent processes", "node.js process inspection", "commandrun"]
timestamp: 2026-12-24T09:26:42.509589+00:00
source: agentmemory
session_id: local-29e64b662543a6672c5300472f5822814b2d84365982ebaf92b4684cd4309cf5
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command listed top memory consumers matching node or iii and attempted to inspect /proc/2060666, but exited with code 2. The process snapshot revealed long-running agent infrastructure including an agentmemory engine and compose worker, several docmost-mcp and agentmemory standalone node servers, and a KVM VOIP virtual machine. The /proc/2060666 probe yielded no output, indicating that PID was not accessible.

## Facts
- Command listed processes matching node or iii, sorted by RSS, truncated to 20 lines
- Exit code 2 returned, likely from ls /proc/2060666/cwd failing for inaccessible PID
- PID 2020038 runs /usr/bin/node dist/index.mjs with 115% CPU and 1,717,624 KB RSS
- PID 2060138 runs iii:e:agentmemory-3111 engine using compose-state config
- PID 2060078 runs iii:c:agentmemory-3111 compose worker with worker-compose.yaml
- Multiple node processes for docmost-mcp and agentmemory standalone run under PPID 2976847
- KVM VOIP VM (PID 14993) consumes 3,781,560 KB RSS

## Concepts
- process monitoring
- /proc filesystem
- agentmemory
- iii agent processes
- node.js process inspection

## Files
- `/proc/2060666/cmdline`
- `/proc/2060666/cwd`

_Importance: 5 · Confidence: 1_
