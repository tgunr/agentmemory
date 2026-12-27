---
type: CommandRun
title: AgentMemory compression retry failed for one observation
description: curl retry to localhost:3111 returned HTTP 200 but reported compression_failed
resource: agentmemory://observation/obs_mwuuc2od_f45181bc4876
tags: ["AgentMemory compression", "compression retry API", "retryable failure", "HTTP 200 business failure", "session observation", "commandrun"]
timestamp: 2026-11-24T15:19:41.965738+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

A terminal command retried AgentMemory compression for one session with limit 2. The API responded quickly at the HTTP level but reported that one compression item failed after two attempts with zero recoveries, so the retry did not resolve the failure.

## Facts
- Ran a curl POST to http://localhost:3111/agentmemory/compression/retry with JSON body containing sessionId local-5155854777fde5f5566f8dff84e9cbd092bf6a4285b937f45ef7603de7c52b1e and limit 2.
- Authorization was read from ~/.agentmemory/.env as AGENTMEMORY_SECRET; the secret value was not included in the result.
- Response had HTTP 200 in 0.005129s and exit_code 0, but success was false: attempted 1, failed 1, recovered 0.
- The failed item had observationId obs_mwutn1nt_6411e70875aa, attempts 2, error compression_failed, retryable true, inFlight false, status failed, and truncated false.
- Scanned 1 observation and 1 session; a nextCursor was returned.

## Concepts
- AgentMemory compression
- compression retry API
- retryable failure
- HTTP 200 business failure
- session observation

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
