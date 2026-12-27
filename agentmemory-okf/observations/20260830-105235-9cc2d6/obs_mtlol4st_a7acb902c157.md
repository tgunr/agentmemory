---
type: CommandRun
title: Direct inference API smoke test failed
description: Tested localhost:8001 model listing and chat completions with curl
resource: agentmemory://observation/obs_mtlol4st_a7acb902c157
tags: ["inference API connectivity", "curl HTTP status", "localhost:8001", "commandrun"]
timestamp: 2026-09-03T15:29:44.330456+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

A direct smoke test of the local inference API on port 8001 failed to return a response, suggesting the service may not be running or the port is not reachable. This matters because any agent relying on the local inference endpoint would be unable to complete model requests until connectivity is resolved.

## Facts
- curl request to http://localhost:8001/v1/models returned HTTP status code 000, indicating no HTTP response or connection failure.
- A /v1/chat/completions request using model kilo-auto/frontier with max_tokens 10 produced no visible output in the first 5 lines.
- The overall command exited with code 0 despite the API connectivity failure.

## Concepts
- inference API connectivity
- curl HTTP status
- localhost:8001

_Importance: 3 · Confidence: 1_
