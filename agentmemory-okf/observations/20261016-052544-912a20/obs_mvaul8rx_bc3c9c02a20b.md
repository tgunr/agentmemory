---
type: Search
title: SSH tunnel log search for setup, success, and failures
description: Search of /Users/davec/.boomerang/tunnel.log returned 80 matches on tunnel lifecycle events
resource: agentmemory://observation/obs_mvaul8rx_bc3c9c02a20b
tags: ["SSH tunnel", "log analysis", "port forwarding localhost:22222 to davec@pve.local:22223", "tunnel PID management", "search"]
timestamp: 2026-10-16T10:51:43.913496+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 4
confidence: 1
---
# Summary

A search of the Boomerang tunnel log extracted all SSH tunnel setup, success, PID-save, and failure events. Most tunnel setups succeeded, but the 2026-02-22 window shows repeated failed attempts and rapid retries, indicating connectivity instability during that period.

## Facts
- Search pattern: "Setting up SSH tunnel|saved to|established|Error|ERROR|Failed|Warning: Tunnel" with limit 80.
- Tunnel target is localhost:22222 forwarding to davec@pve.local:22223.
- Successful tunnels recorded with PIDs including 37988, 81687, 84964, 58125, 89793, and 4443; PIDs saved to /Users/davec/.boomerang/tunnel.pid.
- Multiple "Failed to establish SSH tunnel" errors occurred, notably in bursts around 2026-02-22 04:19:32-04:19:43, with several setup attempts and mixed success/failure.
- Log entries span 2025-09-02 through 2026-02-22.

## Concepts
- SSH tunnel
- log analysis
- port forwarding localhost:22222 to davec@pve.local:22223
- tunnel PID management

## Files
- `/Users/davec/.boomerang/tunnel.log`

_Importance: 4 · Confidence: 1_
