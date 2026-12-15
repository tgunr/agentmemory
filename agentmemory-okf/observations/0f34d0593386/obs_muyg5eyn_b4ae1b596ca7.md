---
type: Error
title: Agentmemory compression failures
description: Diagnosing errors in the memory compression engine
resource: agentmemory://observation/obs_muyg5eyn_b4ae1b596ca7
tags: ["circuit breaker pattern", "memory compression", "fetch failure", "error"]
timestamp: 2026-10-07T18:34:16.701328+00:00
source: agentmemory
session_id: 0f34d0593386
importance: 7
confidence: 1
---
# Summary

The agent performed a diagnostic check on the memory compression service. The logs reveal recurring failures during the observation compression phase, specifically due to fetch errors and an open circuit breaker.

## Facts
- Multiple "Compression failed" errors recorded in /tmp/agentmemory.stderr.log
- Errors include "fetch failed" and "circuit_breaker_open"
- Process 'iii' is running with config /Users/davec/MCP_Local/agentmemory/iii-config.yaml
- Service ID 'com.github.agentmemory' is active in launchctl

## Concepts
- circuit breaker pattern
- memory compression
- fetch failure

## Files
- `/tmp/agentmemory.stderr.log`
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`

_Importance: 7 · Confidence: 1_
