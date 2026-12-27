---
type: Search
title: Located withKeyedLock usages across agentmemory source
description: grep scan of /opt/mcp/agentmemory/src for a keyed-lock utility
resource: agentmemory://observation/obs_mxud5kra_1ed128f7c9e8
tags: ["withKeyedLock", "keyed lock / mutex pattern", "TypeScript", "grep codebase search", "search"]
timestamp: 2026-12-19T11:58:27.670097+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 2
confidence: 1
---
# Summary

Searched the agentmemory codebase for a shared keyed-lock utility (withKeyedLock) to understand its usage scope. Found it referenced across trigger and function modules, but the export definition was not located in the likely utility paths, indicating the helper is defined elsewhere or exported differently.

## Facts
- withKeyedLock is referenced in 10 TypeScript files under /opt/mcp/agentmemory/src
- Files containing withKeyedLock: src/triggers/api.ts, src/triggers/viewer-streams.ts, src/functions/graph.ts, src/functions/sketches.ts, src/functions/summary-state.ts, src/functions/smart-search.ts, src/functions/export-import.ts, src/functions/compress.ts, src/functions/evict.ts, src/functions/mesh.ts
- A follow-up grep for 'export function withKeyedLock' or 'export async function withKeyedLock' in src/utils/*.ts and src/*.ts produced no matching output, so the definition likely lives in a different file/pattern
- Command exited with code 0 and no errors

## Concepts
- withKeyedLock
- keyed lock / mutex pattern
- TypeScript
- grep codebase search

## Files
- `/opt/mcp/agentmemory/src/triggers/api.ts`
- `/opt/mcp/agentmemory/src/triggers/viewer-streams.ts`
- `/opt/mcp/agentmemory/src/functions/graph.ts`
- `/opt/mcp/agentmemory/src/functions/sketches.ts`
- `/opt/mcp/agentmemory/src/functions/summary-state.ts`
- `/opt/mcp/agentmemory/src/functions/smart-search.ts`
- `/opt/mcp/agentmemory/src/functions/export-import.ts`
- `/opt/mcp/agentmemory/src/functions/compress.ts`
- `/opt/mcp/agentmemory/src/functions/evict.ts`
- `/opt/mcp/agentmemory/src/functions/mesh.ts`

_Importance: 2 · Confidence: 1_
