---
type: CommandRun
title: Health check endpoints return 200 on both hosts via SSH
description: POST /agentmemory/livez and viewer on 192.168.88.2 and 10.1.2.1
resource: agentmemory://observation/obs_mxu90uab_82e37252ce00
tags: ["SSH health check", "HTTP liveness probe", "agentmemory API", "commandrun"]
timestamp: 2026-12-19T10:02:48.275281+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

A terminal command ran over SSH to mini.local, checking liveness/health endpoints on two network hosts (192.168.88.2 and 10.1.2.1) for both the agentmemory API on port 3111 and viewer on port 3113. All four endpoints returned HTTP 200, confirming the services are healthy and reachable.

## Facts
- SSH command executed on mini.local to curl health endpoints
- 192.168.88.2:3111/agentmemory/livez returned http=200
- 192.168.88.2:3113/ returned http=200
- 10.1.2.1:3111/agentmemory/livez returned http=200
- 10.1.2.1:3113/ returned http=200
- Command completed in 1414ms with exit code 0

## Concepts
- SSH health check
- HTTP liveness probe
- agentmemory API

## Files
- `/dev/null`

_Importance: 4 · Confidence: 1_
