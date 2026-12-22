---
type: CommandRun
title: AgentMemory service health check failed on search endpoint timeout
description: SSH to 192.168.88.128 curling agentmemory API at 10.1.2.1:3111
resource: agentmemory://observation/obs_mxubxvxl_253a813d3275
tags: ["SSH remote command execution", "HTTP health check and API timeout", "Bearer token authentication", "agentmemory service", "commandrun"]
timestamp: 2026-12-19T11:24:29.289346+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

An SSH-based health check of the agentmemory service succeeded on /health but the /search endpoint timed out after 10 seconds, causing the overall command to fail with exit code 28. The search latency degradation or hang is the key issue; health remains reachable.

## Facts
- Health endpoint returned HTTP 200 in 7.718s
- Search endpoint timed out at 10s with HTTP 000
- Command exited with code 28 (operation timed out) after 22.171s
- Authentication used Bearer token from AGENTMEMORY_SECRET in /home/davec/.agentmemory/.env
- Tool: terminal, status: error, is_error: true

## Concepts
- SSH remote command execution
- HTTP health check and API timeout
- Bearer token authentication
- agentmemory service

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
