---
type: CommandRun
title: Inspect launchd SSH tunnel service arguments
description: com.davec.agentmemory-tunnel configuration
resource: agentmemory://observation/obs_my1deqom_20cfa3734035
tags: ["SSH tunnel", "launchd service", "port forwarding", "persistent tunnel", "commandrun"]
timestamp: 2026-12-24T09:39:58.486990+00:00
source: agentmemory
session_id: local-a83385db4c0b240be9bf7038e88955c348bb8e294d96632f29ccfa7477665f5b
importance: 4
confidence: 1
---
# Summary

A launchd-managed SSH tunnel service (com.davec.agentmemory-tunnel) was inspected to confirm its forwarding configuration. It maintains persistent tunnels for ports 3111 and 3113 from the local machine to pve.local, with keepalive and batch-mode SSH options, logging to ~/.agentmemory/tunnel.log.

## Facts
- Service runs /usr/bin/ssh -N -T with ExitOnForwardFailure=yes, ServerAliveInterval=15, ServerAliveCountMax=3, BatchMode=yes
- Forwards 127.0.0.1:3111 and 127.0.0.1:3113 to corresponding ports on pve.local
- stdout and stderr both written to /Users/davec/.agentmemory/tunnel.log
- Command exited 0 with no error

## Concepts
- SSH tunnel
- launchd service
- port forwarding
- persistent tunnel

## Files
- `/Users/davec/.agentmemory/tunnel.log`

_Importance: 4 · Confidence: 1_
