---
type: CommandRun
title: Memory compression retry failed for obs_mwteth6y_4fcc8b2a4f98
description: curl POST to localhost:3111/agentmemory/compression/retry
resource: agentmemory://observation/obs_mwuqdejg_92062ac7a9a9
tags: ["memory compression", "agent memory", "retry mechanism", "compression_failed", "commandrun"]
timestamp: 2026-11-24T13:28:45.532841+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

A compression retry job was invoked via curl against the local agent memory API. It scanned 70 observations in one session but failed to compress a single item (obs_mwteth6y_4fcc8b2a4f98) after 12 attempts, returning a compression_failed error. The item is marked retryable and a nextCursor is available for further pagination.

## Facts
- Scanned 70 observations across 1 session via the compression retry endpoint
- 1 item attempted, 1 failed with compression_failed error; 0 recovered; success: false
- Failed item observationId obs_mwteth6y_4fcc8b2a4f98 had 12 attempts, retryable: true, truncated: false
- Response includes nextCursor for pagination; request duration 79451ms, exit code 0, no error

## Concepts
- memory compression
- agent memory
- retry mechanism
- compression_failed

_Importance: 4 · Confidence: 1_
