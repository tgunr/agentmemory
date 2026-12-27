---
type: CommandRun
title: agentmemory service status check
description: Diagnosing whether agentmemory daemon and tunnel are running
resource: agentmemory://observation/obs_my1dcxbi_a85fa5aad374
tags: ["agentmemory", "launchctl service management", "SSH tunnel", "process diagnostics", "commandrun"]
timestamp: 2026-12-24T09:38:33.774601+00:00
source: agentmemory
session_id: local-a83385db4c0b240be9bf7038e88955c348bb8e294d96632f29ccfa7477665f5b
importance: 5
confidence: 1
---
# Summary

A status check found the agentmemory SSH tunnel (com.davec.agentmemory-tunnel) is running and listening on port 3111, but the agentmemory daemon process (dist/index.mjs) is not running. This means the tunnel is up but the backend service it forwards to may be unavailable.

## Facts
- launchctl shows "com.davec.agentmemory-tunnel" registered with PID 12326
- No "dist/index.mjs" process found via pgrep
- Port 3111 is listening via ssh (PID 12326) on 127.0.0.1:3111
- SSH tunnel is active but the agentmemory daemon itself is not running

## Concepts
- agentmemory
- launchctl service management
- SSH tunnel
- process diagnostics

_Importance: 5 · Confidence: 1_
