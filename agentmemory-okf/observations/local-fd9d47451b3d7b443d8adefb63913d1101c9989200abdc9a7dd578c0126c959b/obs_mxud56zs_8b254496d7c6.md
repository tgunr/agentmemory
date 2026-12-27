---
type: FileRead
title: Read compression pipeline code in compress.ts lines 180-225
description: Inspecting commit and vector-index logic for observation compression in the agentmemory MCP server
resource: agentmemory://observation/obs_mxud56zs_8b254496d7c6
tags: ["TypeScript", "observation compression", "keyed locks / mutex per session", "optimistic concurrency with revision checks", "vector index / embeddings", "live event emission", "memory budget", "fileread"]
timestamp: 2026-12-19T11:58:09.832362+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 3
confidence: 1
---
# Summary

An agent read the observation compression implementation in the agentmemory MCP server to understand the commit flow. The excerpt shows an optimistic-concurrency pipeline that validates revisions, enforces a memory budget, indexes embeddings, and emits a compressed_observation live event. This is relevant for understanding consistency and retry semantics of compression.

## Facts
- Command was sed -n '180,225p' on /opt/mcp/agentmemory/src/functions/compress.ts; exit code 0, no errors
- Commit path validates revision and scope (observationRevision, matchesScope) under a keyed lock named obs:${sessionId} before writing to KV.observations(sessionId)
- Candidate is bounded by budgetLiveObservationSource and re-read from KV before persisting; success returns compressed object, qualityScore, and optional sourceTruncated
- Vector indexing uses vectorIndexAddGuarded with observationEmbedText and a lock-guarded callback that only adds when revision still matches committedRevision
- On success emits live event id compressed-${observationId} of type compressed_observation with data type compressed via withoutObservationSource
- Failure paths return observation_changed with skipped true and retryable false, or compression_failed; logs Observation retained for compression retry
- Metrics recorded via metricsStore?.record for mem::compress with duration and qualityScore, errors swallowed

## Concepts
- TypeScript
- observation compression
- keyed locks / mutex per session
- optimistic concurrency with revision checks
- vector index / embeddings
- live event emission
- memory budget

## Files
- `/opt/mcp/agentmemory/src/functions/compress.ts`

_Importance: 3 · Confidence: 1_
