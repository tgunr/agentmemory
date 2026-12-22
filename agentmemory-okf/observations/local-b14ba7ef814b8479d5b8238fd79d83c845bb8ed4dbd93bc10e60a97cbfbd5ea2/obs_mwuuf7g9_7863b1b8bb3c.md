---
type: CommandRun
title: AgentMemory compression retry returned failure
description: POST to local AgentMemory compression retry endpoint for session local-5155854777fde5f5566f8dff84e9cbd092bf6a4285b937f45ef7603de7c52b1e
resource: agentmemory://observation/obs_mwuuf7g9_7863b1b8bb3c
tags: ["AgentMemory compression retry", "HTTP POST API", "localhost:3111", "compression_failed", "commandrun"]
timestamp: 2026-11-24T15:22:08.121293+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 6
confidence: 1
---
# Summary

The agent attempted to retry a failed AgentMemory compression operation for one observation using a local HTTP endpoint. The request succeeded at HTTP level but the compression retry itself failed and remains retryable, so the observation was not recovered.

## Facts
- Command was a terminal HTTP POST to http://localhost:3111/agentmemory/compression/retry with JSON body containing sessionId local-5155854777fde5f5566f8dff84e9cbd092bf6a4285b937f45ef7603de7c52b1e and limit 2.
- Response was HTTP 200 in 0.004581 seconds with exit code 0.
- Retry result: success false, attempted 1, failed 1, recovered 0, scannedObservations 1, scannedSessions 1.
- The single item had observationId obs_mwutn1nt_6411e70875aa, attempts 3, status failed, outcome failed, error compression_failed, retryable true, inFlight false, truncated false.
- Response included a nextCursor value for pagination or retry continuation.

## Concepts
- AgentMemory compression retry
- HTTP POST API
- localhost:3111
- compression_failed

_Importance: 6 · Confidence: 1_
