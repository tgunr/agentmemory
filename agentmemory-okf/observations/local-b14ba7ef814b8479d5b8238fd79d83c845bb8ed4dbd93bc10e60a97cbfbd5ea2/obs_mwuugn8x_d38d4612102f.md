---
type: CommandRun
title: Compression retry via curl API endpoint
description: POST to localhost:3111/agentmemory/compression/retry returned HTTP 200
resource: agentmemory://observation/obs_mwuugn8x_d38d4612102f
tags: ["compression retry", "agent memory", "API endpoint", "HTTP 200", "commandrun"]
timestamp: 2026-11-24T15:23:15.249375+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A terminal command executed a curl POST to the agent memory compression retry endpoint, authenticating with a secret read from ~/.agentmemory/.env. The API returned HTTP 200 but reported one failed compression item that is retryable after 4 attempts, indicating a persistent compression failure for observation obs_mwutn1nt_6411e70875aa in the given session.

## Facts
- Tool: terminal; command ran for 14234 ms with exit code 0 and no error
- Secret loaded from ~/.agentmemory/.env via grep for AGENTMEMORY_SECRET=
- POST request sent to http://localhost:3111/agentmemory/compression/retry with Authorization Bearer token
- Request body: sessionId local-5155854777fde5f5566f8dff84e9cbd092bf6a4285b937f45ef7603de7c52b1e, limit 2
- Response: attempted 1, failed 1, success false, scannedObservations 1, scannedSessions 1, recovered 0
- One item failed with error compression_failed, retryable true, observationId obs_mwutn1nt_6411e70875aa, attempts 4
- nextCursor and HTTP 200 in 0.006230s included in output

## Concepts
- compression retry
- agent memory
- API endpoint
- HTTP 200

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
