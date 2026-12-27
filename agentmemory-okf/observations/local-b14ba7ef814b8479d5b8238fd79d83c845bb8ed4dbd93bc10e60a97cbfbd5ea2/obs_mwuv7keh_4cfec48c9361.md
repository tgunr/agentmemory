---
type: CommandRun
title: Agent memory compression retry returned failure for one observation
description: terminal curl POST to localhost:3111/agentmemory/compression/retry
resource: agentmemory://observation/obs_mwuv7keh_4cfec48c9361
tags: ["agent memory compression retry", "HTTP API retry mechanism", "session-based observation scanning", "commandrun"]
timestamp: 2026-11-24T15:44:11.273288+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A compression retry was triggered for session local-5155854777fde5f5566f8dff84e9cbd092bf6a4285b937f45ef7603de7c52b1e with a limit of 1 item. The single observation obs_mwutn1nt_6411e70875aa failed compression after 9 attempts with error compression_failed and is marked retryable. The API returned HTTP 200 overall, but the retry did not recover the failed observation.

## Facts
- Command: sleep 5 then curl POST http://localhost:3111/agentmemory/compression/retry with Authorization Bearer from ~/.agentmemory/.env AGENTMEMORY_SECRET
- Request body: sessionId local-5155854777fde5f5566f8dff84e9cbd092bf6a4285b937f45ef7603de7c52b1e, limit 1
- Result: attempted 1, failed 1, success false, scannedObservations 1, scannedSessions 1, recovered 0
- Item obs_mwutn1nt_6411e70875aa: error compression_failed, attempts 9, outcome failed, retryable true, status failed, truncated false
- HTTP 200 in 0.237450s; tool exit_code 0, is_error false, duration_ms 20227

## Concepts
- agent memory compression retry
- HTTP API retry mechanism
- session-based observation scanning

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
