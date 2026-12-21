---
type: CommandRun
title: Local model API returns single system model
description: Queried localhost:8001/v1/models after 3-second delay
resource: agentmemory://observation/obs_mufo4oiu_9fb60920ee40
tags: ["local API endpoint", "model listing", "curl", "localhost:8001", "commandrun"]
timestamp: 2026-09-24T15:10:02.017336+00:00
source: agentmemory
session_id: 20260924_091419_9cba88
importance: 4
confidence: 1
---
# Summary

A terminal command waited three seconds then polled a local model-serving API at port 8001. The endpoint returned a JSON list containing a single model named "system" owned by Apple, confirming the service is reachable and responsive.

## Facts
- Executed command: sleep 3 && curl -s http://localhost:8001/v1/models 2>/dev/null | head -20
- API response: JSON list with one model, id="system", owned_by="Apple", object="model", created=1790262601
- Exit code 0, no error, working directory /Users/davec

## Concepts
- local API endpoint
- model listing
- curl
- localhost:8001

_Importance: 4 · Confidence: 1_
