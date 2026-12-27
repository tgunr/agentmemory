---
type: FileRead
title: Read keyed-mutex.ts concurrency utility
description: AgentMemory state layer keyed lock implementation
resource: agentmemory://observation/obs_mxud66l6_4f810cf4f355
tags: ["AsyncLocalStorage", "keyed mutex", "Node.js async_hooks", "deferred lock callbacks", "ordered lock acquisition", "TypeScript concurrency utilities", "fileread"]
timestamp: 2026-12-19T11:58:55.962962+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 6
confidence: 1
---
# Summary

The agent read a TypeScript keyed-mutex module used by the AgentMemory state layer. The implementation provides per-key serialization, deferred post-lock callbacks, and ordered multi-key acquisition. This is relevant for understanding concurrency semantics and potential lock-ordering behavior.

## Facts
- File is TypeScript source at /opt/mcp/agentmemory/src/state/keyed-mutex.ts, 67 lines, 2234 bytes, fully read without truncation.
- Uses AsyncLocalStorage from node:async_hooks to track active lock frames and contexts per key, including parent frames for nested locks.
- Exports isKeyedLockHeld, afterKeyedLock, withKeyedLock, and withKeyedLocks.
- withKeyedLock serializes work per key by chaining promises in a Map, runs the callback inside an AsyncLocalStorage frame, then marks the context inactive and cleans up the map entry when appropriate.
- afterKeyedLock registers a deferred callback in an active lock context using an optional taskKey or a generated Symbol; callbacks run after lock cleanup and errors are rethrown singly or aggregated as an AggregateError.
- If the locked callback rejects, deferred callbacks are flushed before the original error is rethrown.
- withKeyedLocks de-duplicates keys with a Set, sorts them lexicographically, and acquires them sequentially through nested withKeyedLock calls to maintain consistent lock ordering.

## Concepts
- AsyncLocalStorage
- keyed mutex
- Node.js async_hooks
- deferred lock callbacks
- ordered lock acquisition
- TypeScript concurrency utilities

## Files
- `/opt/mcp/agentmemory/src/state/keyed-mutex.ts`

_Importance: 6 · Confidence: 1_
