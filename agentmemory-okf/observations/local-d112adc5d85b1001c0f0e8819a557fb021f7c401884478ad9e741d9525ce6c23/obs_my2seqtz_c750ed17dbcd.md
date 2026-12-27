---
type: CommandRun
title: System health check reveals HTTP 500 errors and worker process
description: post_tool_call hook executing diagnostic terminal command
resource: agentmemory://observation/obs_my2seqtz_c750ed17dbcd
tags: ["log monitoring", "HTTP 500 errors", "FATAL ERROR crashes", "worker process health", "commandrun"]
timestamp: 2026-12-25T09:27:39.095382+00:00
source: agentmemory
session_id: local-d112adc5d85b1001c0f0e8819a557fb021f7c401884478ad9e741d9525ce6c23
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command was run to investigate system health across multiple log files. It found HTTP 500 errors in nightly.log, 4 FATAL ERROR crashes in agentmemory.log today, several 500 responses to agentmemory API endpoints after 03:30 AM, and confirmed the dist/index.mjs worker process is active. This indicates the system is experiencing intermittent 500 errors but the worker remains running.

## Facts
- Command completed in 410ms with exit code 0 and no error
- nightly.log shows urllib.error.HTTPError: HTTP Error 500: Internal Server Error
- agentmemory.log contains 4 "FATAL ERROR" occurrences today
- http.log shows multiple 500 responses after 03:30, including endpoints /agentmemory/remember, /agentmemory/export, and /agentmemory/livez at 03:03:59, 03:05:04, and 03:51:09
- Worker process dist/index.mjs is running as PID 3645707 (started 03:23:32, RSS ~1988MB)

## Concepts
- log monitoring
- HTTP 500 errors
- FATAL ERROR crashes
- worker process health

## Files
- `/home/davec/data/okf/nightly.log`
- `/home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/logs/agentmemory.log`
- `/home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/logs/http.log`
- `dist/index.mjs`

_Importance: 5 · Confidence: 1_
