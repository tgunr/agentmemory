---
type: CommandRun
title: agentmemory service liveness check returns ok
description: curl health probe to localhost:3111/agentmemory/livez
resource: agentmemory://observation/obs_mrxfa0f7_992e2517d6b5
tags: ["health check", "liveness probe", "agentmemory service", "commandrun"]
timestamp: 2026-07-23T11:22:58.335798+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 3
confidence: 1
---
# Summary

A curl command authenticated with a Bearer token from $AGENTMEMORY_SECRET probed the agentmemory liveness endpoint at localhost:3111/agentmemory/livez. The response returned status ok, viewerPort 3113, and viewerSkipped false with exit code 0, confirming the agentmemory service is running and healthy.

## Facts
- Service: agentmemory
- Status: ok
- Viewer port: 3113
- Viewer skipped: false
- Exit code: 0, error: null
- Request used Authorization: Bearer $AGENTMEMORY_SECRET

## Concepts
- health check
- liveness probe
- agentmemory service

_Importance: 3 · Confidence: 1_
