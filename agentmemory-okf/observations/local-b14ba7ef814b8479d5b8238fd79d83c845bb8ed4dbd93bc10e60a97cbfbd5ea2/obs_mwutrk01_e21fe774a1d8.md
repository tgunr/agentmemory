---
type: Search
title: Search compression-status registrations in TypeScript functions
description: Pattern search in /Users/davec/MCP_Local/agentmemory/src/functions for compression-status|compressionStatus
resource: agentmemory://observation/obs_mwutrk01_e21fe774a1d8
tags: ["TypeScript function registration", "MCP tool registration", "compression recovery", "search"]
timestamp: 2026-11-24T15:03:44.641787+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 2
confidence: 1
---
# Summary

A search for compression-status and compressionStatus symbols in the agentmemory functions directory found a single registration of the mem::compression-status MCP function in compression-recovery.ts. This locates the function registration point relevant to compression recovery behavior.

## Facts
- Search scoped to /Users/davec/MCP_Local/agentmemory/src/functions with file_glob *.ts, limit 10, pattern compression-status|compressionStatus
- Search returned total_count 1 match
- Match located at /Users/davec/MCP_Local/agentmemory/src/functions/compression-recovery.ts, line 170
- Match content: sdk.registerFunction("mem::compression-status", (input: unknown) => run(input, false));
- Tool status ok, no error, duration 49ms

## Concepts
- TypeScript function registration
- MCP tool registration
- compression recovery

## Files
- `/Users/davec/MCP_Local/agentmemory/src/functions/compression-recovery.ts`

_Importance: 2 · Confidence: 1_
