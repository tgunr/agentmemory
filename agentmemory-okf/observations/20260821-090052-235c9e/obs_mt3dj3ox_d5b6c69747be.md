---
type: CommandRun
title: Checked port 79700; found python3.1 PID 79700 listening on localhost:63630
description: Terminal command ss/lsof to inspect listening sockets
resource: agentmemory://observation/obs_mt3dj3ox_d5b6c69747be
tags: ["port inspection", "lsof", "ss socket statistics", "TCP LISTEN", "process inspection", "commandrun"]
timestamp: 2026-08-21T20:00:22.637687+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 1
---
# Summary

A diagnostic command was run to check for a listener on port 79700. The result shows that 79700 is actually the PID of a python3.1 process owned by davec, which is listening on TCP localhost port 63630, not port 79700 itself.

## Facts
- Command: ss -tlnp 2>/dev/null | grep 79700; lsof -p 79700 2>/dev/null | grep LISTEN | head -5
- Process python3.1 with PID 79700 owned by user davec
- Process holds IPv4 TCP socket on localhost:63630 in LISTEN state
- File descriptor is 30u; exit code 0

## Concepts
- port inspection
- lsof
- ss socket statistics
- TCP LISTEN
- process inspection

_Importance: 3 · Confidence: 1_
