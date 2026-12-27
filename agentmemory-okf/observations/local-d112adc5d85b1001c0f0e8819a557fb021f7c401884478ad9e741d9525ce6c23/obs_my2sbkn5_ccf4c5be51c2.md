---
type: CommandRun
title: Log analysis reveals HTTP 500 errors and Node.js crash in agentmemory service
description: grep of http.log and agentmemory.log for error patterns
resource: agentmemory://observation/obs_my2sbkn5_ccf4c5be51c2
tags: ["log analysis", "HTTP 500 errors", "invocation_stopped", "Node.js crash", "OpenTelemetry", "commandrun"]
timestamp: 2026-12-25T09:25:11.105256+00:00
source: agentmemory
session_id: local-d112adc5d85b1001c0f0e8819a557fb021f7c401884478ad9e741d9525ce6c23
importance: 5
confidence: 1
---
# Summary

A terminal grep of the agentmemory http.log and agentmemory.log surfaced repeated HTTP 500 errors on remember, sessions, and export endpoints, all paired with remote invocation_stopped errors. The agentmemory.log also contains a Node.js V8 crash/abort stack trace, indicating the service process terminated unexpectedly. OTel instrumentation was initialized and connected to a local engine before the failure.

## Facts
- Command searched /home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/logs/http.log and agentmemory.log for 500, error, Error, heap, invocation_stopped
- Multiple 500 responses on POST /agentmemory/remember, GET /agentmemory/sessions, and GET /agentmemory/export endpoints with durations up to 131891ms
- Remote errors logged as invocation_stopped with error IDs: 265a4cf35051, 265a4cfbb621, 27c2df3390a4, 74d5c6f2eed9, 74d5c701c57d
- agentmemory.log shows Node.js process aborted with V8 stack trace and Aborted message
- OTel initialized and connected to engine at ws://127.0.0.1:49134/otel; worker registered ID 6ab32afa-43c8-4864-aa9d-506aa6cf98d7

## Concepts
- log analysis
- HTTP 500 errors
- invocation_stopped
- Node.js crash
- OpenTelemetry

## Files
- `/home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/logs/http.log`
- `/home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/logs/agentmemory.log`

_Importance: 5 · Confidence: 1_
