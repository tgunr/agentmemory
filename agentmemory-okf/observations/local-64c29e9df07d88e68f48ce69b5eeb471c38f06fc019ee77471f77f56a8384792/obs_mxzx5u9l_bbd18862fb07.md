---
type: CommandRun
title: Port 3111 and agentmemory tunnel status check
description: Verified ssh listener on 127.0.0.1:3111 and launchd agent running
resource: agentmemory://observation/obs_mxzx5u9l_bbd18862fb07
tags: ["port forwarding", "launchd agent", "lsof", "tunnel", "commandrun"]
timestamp: 2026-12-23T09:17:23.193409+00:00
source: agentmemory
session_id: local-64c29e9df07d88e68f48ce69b5eeb471c38f06fc019ee77471f77f56a8384792
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to check whether port 3111 was in use and whether the agentmemory-tunnel launchd agent was active. Both checks returned positive results: an ssh process (PID 12326) is listening on 127.0.0.1:3111, and launchctl lists com.davec.agentmemory-tunnel with the same PID. This confirms the local tunnel is operational.

## Facts
- lsof shows ssh process PID 12326 listening on TCP 127.0.0.1:3111
- launchctl shows agent job com.davec.agentmemory-tunnel running with PID 12326
- Command exit code was 0, confirming both port and service are active

## Concepts
- port forwarding
- launchd agent
- lsof
- tunnel

_Importance: 3 · Confidence: 1_
