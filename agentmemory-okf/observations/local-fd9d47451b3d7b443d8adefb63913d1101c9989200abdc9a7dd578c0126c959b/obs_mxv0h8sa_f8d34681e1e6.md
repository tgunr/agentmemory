---
type: CommandRun
title: AgentMemory service health check on host pve
description: Terminal command queried mcp-agentmemory service metrics before/after 60s interval
resource: agentmemory://observation/obs_mxv0h8sa_f8d34681e1e6
tags: ["AgentMemory health API", "systemd user service", "mem::compress", "mem::summarize", "commandrun"]
timestamp: 2026-12-19T22:51:23.194779+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command verified host networking, confirmed the mcp-agentmemory user service is active, and polled the AgentMemory health endpoint twice 60 seconds apart to capture functionMetrics for mem::compress and mem::summarize, showing minimal activity during the interval.

## Facts
- Hostname: pve; IPs: 192.168.88.2 and 10.1.2.1 (eno2: 10.1.2.1)
- User systemd service mcp-agentmemory is active
- AgentMemory health API at 127.0.0.1:3111/agentmemory/health returned function metrics
- At t0: mem::compress (46059 success, 69246 failure), mem::summarize (10222 success, 45198 failure)
- At t60: mem::compress (46064 success, 69246 failure), mem::summarize (10223 success, 45198 failure)
- Over 60 seconds only 5 compress and 1 summarize successes occurred; failure counts unchanged
- Command duration 60526 ms, exit code 0, no error

## Concepts
- AgentMemory health API
- systemd user service
- mem::compress
- mem::summarize

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
