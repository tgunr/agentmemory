---
type: CommandRun
title: Agent Memory compression retry failed for session
description: POST /agentmemory/compression/retry with limit 3 returned HTTP 200 but one item failed
resource: agentmemory://observation/obs_mwutu4m0_f4d018cda200
tags: ["Agent Memory compression", "compression retry endpoint", "session observations", "REST API diagnostics", "commandrun"]
timestamp: 2026-11-24T15:05:44.664951+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

A terminal command called the Agent Memory compression retry API for a specific session and limit of 3. The endpoint responded with HTTP 200 but reported that one compression attempt failed with a retryable compression_failed error and no recoveries. This indicates the retry did not resolve the failed observation and may require another retry or further investigation.

## Facts
- Command sent a POST to http://localhost:3111/agentmemory/compression/retry for sessionId local-5155854777fde5f5566f8dff84e9cbd092bf6a4285b937f45ef7603de7c52b1e with limit 3.
- Authentication used a Bearer token from AGENTMEMORY_SECRET in ~/.agentmemory/.env; the token value was not included.
- The command exited with code 0 and reported HTTP 200 in 0.004660s.
- API result: attempted 1, failed 1, recovered 0, scannedObservations 1, scannedSessions 1, success false.
- One observation obs_mwutn1nt_6411e70875aa had status failed, error compression_failed, retryable true, inFlight false, and truncated false.
- A nextCursor was returned by the retry response.

## Concepts
- Agent Memory compression
- compression retry endpoint
- session observations
- REST API diagnostics

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
