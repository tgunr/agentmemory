---
type: CommandRun
title: Agent memory compression retry reports failed observation
description: POST to localhost:3111/agentmemory/compression/retry returned compression_failed
resource: agentmemory://observation/obs_mwus2806_4d6530cfbc25
tags: ["agent memory compression", "retry mechanism", "compression_failed", "commandrun"]
timestamp: 2026-11-24T14:16:03.078386+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

A curl command invoked the agent memory compression retry endpoint on localhost port 3111. The retry scanned one observation in one session but failed to compress observation obs_mt91wz0w_1e2e1f60b992, returning error compression_failed with retryable set to true. The underlying command succeeded (exit code 0) even though the compression operation itself did not.

## Facts
- Terminal command ran curl POST to http://127.0.0.1:3111/agentmemory/compression/retry with sessionId 20260825_141931_bb0a47 and limit 3
- Response: attempted 1, failed 1, success false, recovered 0, scannedObservations 1, scannedSessions 1
- Failed observation obs_mt91wz0w_1e2e1f60b992 with error compression_failed, retryable true, status failed
- Command completed in 855ms with exit code 0; Authorization header was redacted

## Concepts
- agent memory compression
- retry mechanism
- compression_failed

_Importance: 5 · Confidence: 1_
