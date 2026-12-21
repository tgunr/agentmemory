---
type: CommandRun
title: Queried local model API at localhost:8001
description: curl -s http://localhost:8001/v1/models returned one model entry
resource: agentmemory://observation/obs_mugaqub2_2d5fb2257e98
tags: ["local model API", "REST endpoint", "localhost:8001", "commandrun"]
timestamp: 2026-09-25T01:43:07.500848+00:00
source: agentmemory
session_id: 20260924_091419_9cba88
importance: 2
confidence: 1
---
# Summary

A curl request to the local model server at localhost:8001/v1/models succeeded and returned a JSON list containing a single model named "system" owned by Apple. This confirms the local inference/model API is operational and reachable.

## Facts
- Command: curl -s http://localhost:8001/v1/models 2>/dev/null | head -20
- Response: {"data":[{"owned_by":"Apple","object":"model","id":"system","created":1790300587}],"object":"list"}
- Exit code: 0, no error
- Server is running locally on port 8001 and exposing a /v1/models endpoint
- Only one model listed: id "system", owned_by "Apple", created timestamp 1790300587

## Concepts
- local model API
- REST endpoint
- localhost:8001

## Files
- `http://localhost:8001/v1/models`

_Importance: 2 · Confidence: 1_
