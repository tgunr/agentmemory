---
type: FileRead
title: Read compress.ts observation compression logic
description: Lines 80-127 of /Users/davec/MCP_Local/agentmemory/src/functions/compress.ts
resource: agentmemory://observation/obs_mwuuiyoe_4fa2c72e79c0
tags: ["observation compression", "key-value store", "optimistic concurrency control", "keyed lock", "fileread"]
timestamp: 2026-11-24T15:25:03.374848+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

The agent read a segment of compress.ts implementing observation compression with optimistic concurrency control via keyed locks and a KV store. The logic handles scope matching, revision checks, compression skipping, fallback synthetic compression, image modality support, failure recording with metrics, and observation indexing. This reveals the core compression pipeline for the agent memory system.

## Facts
- Tool read_file read path /Users/davec/MCP_Local/agentmemory/src/functions/compress.ts with offset 80 and limit 100
- Code uses withKeyedLock(`obs:${sessionId}`) for concurrent access control on observations
- KV store operations: kv.get, kv.set, kv.list for StoredObservation and CompressedObservation types
- Compression logic checks matchesScope, expectedRevision, needsCompression, and raw flag before proceeding
- Fallback path uses budgetLiveObservationSource(buildSyntheticCompression(scrubRecord(stored)), rows) when title not in stored
- Compression status tracking includes attempts count, lastAttemptAt, status (failed), and error fields
- Image handling: checks raw.modality === "image" || "mixed" and provider.describeImage for image descriptions
- fail() function records metrics via metricsStore?.record("mem::compress", duration, false) on failure
- Indexing occurs via indexObservation(claimed) when claimed has a title field

## Concepts
- observation compression
- key-value store
- optimistic concurrency control
- keyed lock

## Files
- `/Users/davec/MCP_Local/agentmemory/src/functions/compress.ts`

_Importance: 5 · Confidence: 1_
