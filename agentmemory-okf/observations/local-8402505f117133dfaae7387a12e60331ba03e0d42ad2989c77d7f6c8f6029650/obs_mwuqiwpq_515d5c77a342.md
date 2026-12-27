---
type: CommandRun
title: Memory compression retry failed for observation obs_mwteth6y_4fcc8b2a4f98
description: POST to http://127.0.0.1:3111/agentmemory/compression/retry via curl
resource: agentmemory://observation/obs_mwuqiwpq_515d5c77a342
tags: ["agent memory compression retry", "cursor-based pagination", "compression_failed error", "commandrun"]
timestamp: 2026-11-24T13:33:02.366496+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

A curl command was executed against the local agent memory compression retry endpoint to retry failed compression items. The endpoint returned that one observation (obs_mwteth6y_4fcc8b2a4f98) failed compression after 13 attempts with error compression_failed and is marked retryable. The command completed successfully (exit code 0) but the underlying retry operation reported success:false.

## Facts
- Command: curl POST to http://127.0.0.1:3111/agentmemory/compression/retry with limit 2
- Session ID: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
- 1 item attempted, 1 failed, 0 recovered
- Observation obs_mwteth6y_4fcc8b2a4f98: 13 attempts, error compression_failed, retryable true, status failed
- 70 observations scanned across 1 session
- Next cursor provided for continuing pagination
- HTTP exit code 0, command itself succeeded but compression retry returned success:false

## Concepts
- agent memory compression retry
- cursor-based pagination
- compression_failed error

## Files
- `http://127.0.0.1:3111/agentmemory/compression/retry`

_Importance: 5 · Confidence: 1_
