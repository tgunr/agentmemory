---
type: FileRead
title: Read mem::export function implementation
description: Lines 47-130 of export-import.ts showing SDK export function
resource: agentmemory://observation/obs_mt5l802f_e79093caf69d
tags: ["memory export function", "KV store pagination", "Promise.all parallel fetch", "TypeScript SDK function registration", "fileread"]
timestamp: 2026-08-23T09:11:14.003846+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 3
confidence: 1
---
# Summary

Read the mem::export SDK function implementation which exports agent memory data with pagination support. The function fetches sessions, observations, memories, summaries, project profiles, and 18 other data types from a KV store using parallel Promise.all calls, then assembles them into an ExportData structure with versioning and timestamps.

## Facts
- File path: /Users/davec/MCP_Local/agentmemory/src/functions/export-import.ts
- Function registered as sdk.registerFunction("mem::export", ...)
- Accepts optional params maxSessions (capped at 1000) and offset (default 0)
- Fetches sessions with pagination, then observations per session in parallel
- Collects unique project profiles from paginated sessions
- Uses Promise.all to fetch 18 KV store types: graphNodes, graphEdges, semantic, procedural, actions, actionEdges, sentinels, sketches, crystals, facets, lessons, insights, routines, signals, checkpoints, accessLog
- ExportData includes version, exportedAt, sessions, observations, memories, summaries, profiles, and optional graph/semantic/action data
- Individual KV list calls use .catch(() => [] or null) for error resilience

## Concepts
- memory export function
- KV store pagination
- Promise.all parallel fetch
- TypeScript SDK function registration

## Files
- `/Users/davec/MCP_Local/agentmemory/src/functions/export-import.ts`

_Importance: 3 · Confidence: 1_
