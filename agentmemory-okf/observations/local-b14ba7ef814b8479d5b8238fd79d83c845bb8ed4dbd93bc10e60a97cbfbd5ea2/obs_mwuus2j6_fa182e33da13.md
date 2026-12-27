---
type: CommandRun
title: Agent memory compression retry failed for one observation
description: POST /agentmemory/compression/retry returned HTTP 200 but reported success:false with one retryable compression_failed item.
resource: agentmemory://observation/obs_mwuus2j6_fa182e33da13
tags: ["Agent Memory compression", "compression retry API", "compression_failed", "retryable error handling", "commandrun"]
timestamp: 2026-11-24T15:32:08.274743+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A retry request was sent to the local Agent Memory compression endpoint for one observation and session. The endpoint acknowledged the request with HTTP 200 but reported that one item remained failed after 8 attempts with error compression_failed and retryable true, while recovering zero items. This suggests the retry did not resolve the compression failure and may require follow-up or manual intervention.

## Facts
- A terminal command authenticated with a secret from ~/.agentmemory/.env and POSTed to http://localhost:3111/agentmemory/compression/retry.
- Request body specified sessionId local-5155854777fde5f5566f8dff84e9cbd092bf6a4285b937f45ef7603de7c52b1e and limit 1.
- API response showed attempted:1, dryRun:false, failed:1, scannedObservations:1, scannedSessions:1, recovered:0, success:false.
- The failed item had attempts:8, status:failed, outcome:failed, error:compression_failed, retryable:true, inFlight:false, truncated:false.
- Response included an observationId obs_mwutn1nt_6411e70875aa and a nextCursor value, and completed in HTTP 200 in about 0.251 seconds.

## Concepts
- Agent Memory compression
- compression retry API
- compression_failed
- retryable error handling

_Importance: 5 · Confidence: 1_
