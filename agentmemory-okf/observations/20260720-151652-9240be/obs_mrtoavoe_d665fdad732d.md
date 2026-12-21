---
type: Search
title: Search for consolidate-pipeline and timeout in api.ts
description: Search in /Volumes/AI/agentmemory/src/triggers/api.ts for "consolidate-pipeline|timeout"
resource: agentmemory://observation/obs_mrtoavoe_d665fdad732d
tags: ["consolidate-pipeline", "API trigger registration", "SDK trigger invocation", "engine invocation timeout", "search"]
timestamp: 2026-07-20T20:24:30.682669+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

A search was run to locate references to the consolidate-pipeline function and timeout handling in the API trigger file. The results show both the pipeline registration/trigger code and a nearby comment about engine invocation timeouts. This helps locate how the pipeline is exposed via the API and any timeout-related context.

## Facts
- Line 1313 contains a comment about iii engine invocation timeout and `agentmemory status` reporting 0.
- Line 1668 registers a function via sdk.registerFunction("api::consolidate-pipeline", ...).
- Line 1673 calls sdk.trigger with function_id "mem::consolidate-pipeline" and payload req.body || {}.
- Line 1683 references function_id "api::consolidate-pipeline".
- Line 1685 sets api_path to "/agentmemory/consolidate-pipeline".

## Concepts
- consolidate-pipeline
- API trigger registration
- SDK trigger invocation
- engine invocation timeout

## Files
- `/Volumes/AI/agentmemory/src/triggers/api.ts`

_Importance: 3 · Confidence: 1_
