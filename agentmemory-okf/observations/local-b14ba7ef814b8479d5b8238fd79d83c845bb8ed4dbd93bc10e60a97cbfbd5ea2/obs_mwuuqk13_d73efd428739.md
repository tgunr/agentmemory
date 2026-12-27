---
type: CommandRun
title: AgentMemory compression retry failed with compression_failed
description: Manual retry POST to localhost:3111 returned HTTP 200 but reported 1 failed item after 7 attempts
resource: agentmemory://observation/obs_mwuuqk13_d73efd428739
tags: ["AgentMemory compression retry", "HTTP API POST retry", "localhost:3111", "retryable failure", "commandrun"]
timestamp: 2026-11-24T15:30:57.639704+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A diagnostic retry of AgentMemory compression for a specific session was triggered after a 30-second delay. The API acknowledged the request with HTTP 200 but still reported the compression item as failed after seven attempts, so the compression pipeline remains unresolved and retryable. This matters because ongoing memory compaction for that session is blocked until the underlying compression failure is fixed.

## Facts
- Command ran sleep 30 then POSTed to http://localhost:3111/agentmemory/compression/retry with Authorization Bearer token from ~/.agentmemory/.env, JSON body containing sessionId local-5155854777fde5f5566f8dff84e9cbd092bf6a4285b937f45ef7603de7c52b1e and limit 1.
- Response was HTTP 200 in 0.004903s and command exit code 0, but body showed success:false with attempted:1 and failed:1.
- Failed item had attempts:7, error:compression_failed, retryable:true, inFlight:false, truncated:false, outcome:failed, status:failed.
- Result included recovered:0, scannedObservations:1, scannedSessions:1, and a nextCursor for pagination.
- Observation ID for the failed item is obs_mwutn1nt_6411e70875aa.

## Concepts
- AgentMemory compression retry
- HTTP API POST retry
- localhost:3111
- retryable failure

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
