---
type: FileRead
title: Read compress.ts lines 185-230
description: Terminal command sed -n '185,230p' on ~/MCP_Local/agentmemory/src/functions/compress.ts
resource: agentmemory://observation/obs_mwus4bi8_98eba3c202d9
tags: ["observation compression", "KV store", "vector index", "keyed lock", "revision checking", "fileread"]
timestamp: 2026-11-24T14:17:40.928359+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 3
confidence: 1
---
# Summary

Read lines 185-230 of compress.ts revealing the observation compression pipeline: revision validation, bounded observation storage in KV, guarded vector index insertion with keyed locking, live event publishing on "compressed_observation", and metrics recording. The dispatch function begins, showing deduplication by session+observation ID key. This matters as core logic for the memory compression engine.

## Facts
- Tool: terminal, command: sed -n '185,230p' ~/MCP_Local/agentmemory/src/functions/compress.ts, exit_code: 0
- Output shows end of compression logic: revision check, KV list/set of bounded observation, indexObservation, vectorIndexAddGuarded with keyed lock obs:{sessionId}
- Start of dispatch function visible: deduplication via active map keyed by [sessionId, observationId], withKeyedLock for requestedRevision
- Code uses observationRevision, matchesScope, withoutObservationSource, emitLiveEvent with type "compressed_observation"
- Error handling: catch block logs "Observation retained for compression retry" and returns fail("compression_failed")

## Concepts
- observation compression
- KV store
- vector index
- keyed lock
- revision checking

## Files
- `~/MCP_Local/agentmemory/src/functions/compress.ts`

_Importance: 3 · Confidence: 1_
