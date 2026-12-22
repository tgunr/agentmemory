---
type: CommandRun
title: agentmemory service health and search verification on 10.1.2.1:3111
description: Post-tool-call output from terminal execution (task_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b)
resource: agentmemory://observation/obs_mxuc4dtn_407446adcc10
tags: ["agentmemory health check", "semantic search API", "Bearer token authentication", "port listening verification", "commandrun"]
timestamp: 2026-12-19T11:29:32.411585+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command verified the agentmemory service is operational on host 10.1.2.1:3111. After a 20-second delay, it confirmed ports 3111 and 49134 are listening, the liveness endpoint returned HTTP 200 with status ok, and a semantic search request completed successfully in approximately 0.71 seconds using Bearer token authentication sourced from the local .env file.

## Facts
- Command ran with 180s timeout, completed in 28286ms with exit_code 0 and no error
- ss -ltn confirmed ports 3111 (0.0.0.0) and 49134 (127.0.0.1) are LISTEN
- GET http://10.1.2.1:3111/agentmemory/livez returned HTTP 200 with JSON {"service":"agentmemory","status":"ok","viewerPort":null,"viewerSkipped":false}
- POST http://10.1.2.1:3111/agentmemory/search with query "dxf visual search", limit 2 returned HTTP 200 in 0.714873s
- Authentication used Bearer token from AGENTMEMORY_SECRET in /home/davec/.agentmemory/.env

## Concepts
- agentmemory health check
- semantic search API
- Bearer token authentication
- port listening verification

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
