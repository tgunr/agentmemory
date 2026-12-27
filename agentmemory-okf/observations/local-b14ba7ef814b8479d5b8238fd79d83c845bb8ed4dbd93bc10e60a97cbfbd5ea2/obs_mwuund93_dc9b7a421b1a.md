---
type: CommandRun
title: AgentMemory compression retry API returned failure for one observation
description: Terminal command posting to localhost:3111 compression/retry after a 35s sleep
resource: agentmemory://observation/obs_mwuund93_dc9b7a421b1a
tags: ["AgentMemory compression retry API", "compression_failed", "retryable failure / pagination cursor", "local HTTP endpoint localhost:3111", "commandrun"]
timestamp: 2026-11-24T15:28:28.887675+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

An automated retry was issued to the local AgentMemory compression endpoint for a specific session and limit=1, after waiting 35 seconds. The endpoint acknowledged the request but the target observation failed compression (attempts already at 6, error compression_failed, retryable true), indicating a persistent compression failure rather than an transient error. This matters because the observation remains un-compressed and may need manual or cursored retry handling.

## Facts
- Command slept 35s, then sourced AGENTMEMORY_SECRET from ~/.agentmemory/.env and POSTed to http://localhost:3111/agentmemory/compression/retry with sessionId local-5155854777fde5f5566f8dff84e9cbd092bf6a4285b937f45ef7603de7c52b1e and limit=1
- API returned HTTP 200 with JSON: attempted 1, failed 1, success false, scannedObservations 1, scannedSessions 1, recovered 0, dryRun false
- The single item: observationId obs_mwutn1nt_6411e70875aa, status failed, attempts already 6, retryable true, inFlight false, truncated false, error compression_failed
- A nextCursor was returned (base64-ish cursor referencing compression-scope_a5949bc53e03726e, local-5155854777fde5f5566f8dff84e9cbd092bf6a4285b937f45ef7603de7c52b1e, obs_mwutn1nt_6411e70875aa) suggesting pagination for further retries
- Total wall duration 45258 ms; the HTTP call itself completed in ~0.007156s, so the delay was the sleep/timeout overhead, not the endpoint
- Exit code 0 and is_error false, but logical compression still failed and remains retryable

## Concepts
- AgentMemory compression retry API
- compression_failed
- retryable failure / pagination cursor
- local HTTP endpoint localhost:3111

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
