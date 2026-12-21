---
type: CommandRun
title: SSH tunnel log shows repeated establishment and stale PID warnings
description: grep of ~/.boomerang/tunnel.log for Oct 15-16 activity
resource: agentmemory://observation/obs_mvauv2q6_f9daaa3876c6
tags: ["SSH tunnel", "tunnel log", "process ID (PID)", "commandrun"]
timestamp: 2026-10-16T10:59:22.634425+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 5
confidence: 1
---
# Summary

A terminal command searched the Boomerang tunnel log for SSH tunnel activity on Oct 15-16. The log shows multiple successful tunnel establishments on Oct 15 and one on Oct 16 at 05:24:58 (PID 61989), followed by repeated "Tunnel is already running" warnings starting at 05:31:49 all referencing PID 75074, indicating a stale or duplicated tunnel state.

## Facts
- SSH tunnel route: localhost:22222 -> davec@pve.local:22223
- Tunnels established 2026-10-15 with PIDs 46743, 56060, 79153
- Tunnel established 2026-10-16 05:24:58 with PID 61989
- Repeated "Tunnel is already running" warnings from 05:31:49 onward referencing PID 75074
- Tunnel PID saved to /Users/davec/.boomerang/tunnel.pid
- Log file: ~/.boomerang/tunnel.log

## Concepts
- SSH tunnel
- tunnel log
- process ID (PID)

## Files
- `~/.boomerang/tunnel.log`

_Importance: 5 · Confidence: 1_
