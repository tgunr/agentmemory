---
type: FileRead
title: Read compress.ts observation compression logic
description: Lines 180-226 of agentmemory compression function
resource: agentmemory://observation/obs_mwuuk3on_41fd309e51f8
tags: ["optimistic concurrency control", "keyed locking", "KV store", "vector index", "observation compression", "TypeScript", "fileread"]
timestamp: 2026-11-24T15:25:56.519862+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 3
confidence: 1
---
# Summary

Read the TypeScript compression function showing how observations are committed to a KV store with revision-based optimistic locking, guarded vector index updates, and live event publishing. The function aborts with observation_changed if the current revision mismatches, ensuring safe concurrent compression. This reveals the core concurrency and indexing pattern for the memory compression system.

## Facts
- File path: /Users/davec/MCP_Local/agentmemory/src/functions/compress.ts
- Tool: read_file with offset 180, limit 100, status ok, duration 44ms
- Code uses withKeyedLock(`obs:${sessionId}`) for optimistic concurrency on observation writes
- Revision validated via observationRevision before kv.set and vector index add
- Emits compressed_observation live event after successful publish
- Records mem::compress metric on successful compression

## Concepts
- optimistic concurrency control
- keyed locking
- KV store
- vector index
- observation compression
- TypeScript

## Files
- `/Users/davec/MCP_Local/agentmemory/src/functions/compress.ts`

_Importance: 3 · Confidence: 1_
