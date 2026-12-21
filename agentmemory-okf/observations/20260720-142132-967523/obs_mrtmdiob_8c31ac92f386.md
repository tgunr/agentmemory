---
type: CommandRun
title: Timed sessions endpoint performance via curl
description: Local agentmemory API load simulation at localhost:3111
resource: agentmemory://observation/obs_mrtmdiob_8c31ac92f386
tags: ["API performance testing", "bearer token authentication", "HTTP timing with curl", "localhost API endpoint", "commandrun"]
timestamp: 2026-07-20T19:30:34.568240+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 4
confidence: 1
---
# Summary

The command timed the agent memory sessions endpoint three times using bearer token authorization to simulate viewer load. All attempts succeeded with HTTP 200, returning approximately 88KB in roughly 9ms each, indicating fast local API performance.

## Facts
- Auth secret length: 64 characters
- 3 curl attempts all returned HTTP 200
- Each response: 88397 bytes, ~0.009s (9ms) total time
- Endpoint: http://localhost:3111/agentmemory/sessions
- Response saved to /tmp/s.json
- Exit code: 0, no errors

## Concepts
- API performance testing
- bearer token authentication
- HTTP timing with curl
- localhost API endpoint

## Files
- `/tmp/s.json`

_Importance: 4 · Confidence: 1_
