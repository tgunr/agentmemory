---
type: CommandRun
title: AgentMemory health check against sessions and audit endpoints
description: Executed terminal command via agentmemory tool; both endpoints returned HTTP 200
resource: agentmemory://observation/obs_mxuc54ps_a571a6388dfb
tags: ["HTTP health check", "AgentMemory API", "process memory monitoring", "bearer token authentication", "commandrun"]
timestamp: 2026-12-19T11:30:07.264052+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A health-check command queried the sessions and audit API endpoints of the AgentMemory service running on 10.1.2.1:3111, authenticating with a secret loaded from a local .env file. Both endpoints responded successfully (HTTP 200), with sessions taking roughly 20 seconds and audit about 9 seconds. The command also reported the memory usage of the dist/index.mjs process and overall system free memory, confirming the service is operational.

## Facts
- Command duration was 29746 ms with exit code 0 and no error
- sessions endpoint returned HTTP 200 in 19.848178s
- audit endpoint returned HTTP 200 in 9.198075s
- Authorization used Bearer token from AGENTMEMORY_SECRET in /home/davec/.agentmemory/.env
- Target base URL: http://10.1.2.1:3111/agentmemory/
- Process dist/index.mjs (PID 3120514) had RSS 1808 KB and had run for 01:40
- System memory: 204 GB total, 84 GB used, 85 GB free

## Concepts
- HTTP health check
- AgentMemory API
- process memory monitoring
- bearer token authentication

## Files
- `/home/davec/.agentmemory/.env`
- `dist/index.mjs`

_Importance: 5 · Confidence: 1_
