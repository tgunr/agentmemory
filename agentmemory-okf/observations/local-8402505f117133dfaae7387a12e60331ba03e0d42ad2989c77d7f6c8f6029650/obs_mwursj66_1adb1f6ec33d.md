---
type: CommandRun
title: Retry agent memory compression for local session
description: POST to localhost:3111 /agentmemory/compression/retry returned success:false with one failed, retryable observation
resource: agentmemory://observation/obs_mwursj66_1adb1f6ec33d
tags: ["agent memory compression", "retry endpoint", "observation processing", "failed item retryability", "commandrun"]
timestamp: 2026-11-24T14:08:30.990861+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

An automated retry was issued for agent memory compression on a local session. The endpoint scanned 70 observations across 1 session but failed on one observation after 14 attempts, marking it retryable while leaving the overall operation unsuccessful. This indicates compression work remains outstanding and may need further retries or intervention.

## Facts
- Command was a curl POST to http://127.0.0.1:3111/agentmemory/compression/retry with sessionId local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650 and limit 3, using an Authorization header.
- Response reported attempted:1, failed:1, recovered:0, scannedObservations:70, scannedSessions:1, success:false, with a nextCursor provided for resuming scanning.
- Failed item had observationId obs_mwteth6y_4fcc8b2a4f98, attempts:14, error:compression_failed, retryable:true, status:failed, inFlight:false, truncated:false.
- Exit code was 0 even though the compression result was unsuccessful.

## Concepts
- agent memory compression
- retry endpoint
- observation processing
- failed item retryability

_Importance: 4 · Confidence: 1_
