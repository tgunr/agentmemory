---
type: CommandRun
title: Verify port 8000 down and marker removed
description: Post-stop health check after model server shutdown
resource: agentmemory://observation/obs_mt9z6bt6_f7229d1f36d2
tags: ["service health check", "port availability", "model server shutdown verification", "commandrun"]
timestamp: 2026-08-26T10:52:55.235944+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

The post-stop verification confirms the model server on port 8000 is no longer accepting connections (HTTP 000) and the current-model marker file has been removed, indicating a clean shutdown.

## Facts
- curl to http://127.0.0.1:8000/v1/models returned HTTP code 000 (connection refused/down)
- Marker file /Users/davec/.hermes/turboquant-current-model does not exist
- Command exit code was 0

## Concepts
- service health check
- port availability
- model server shutdown verification

## Files
- `/Users/davec/.hermes/turboquant-current-model`

_Importance: 4 · Confidence: 1_
