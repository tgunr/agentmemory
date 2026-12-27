---
type: FileRead
title: Read export-import.ts import strategy logic (lines 260-380)
description: Inspected memory export/import implementation to understand replace/skip import semantics
resource: agentmemory://observation/obs_mxvy20xp_698a388d261d
tags: ["export/import", "KV storage namespaces", "import strategies replace/skip", "memory records backup restore", "fileread"]
timestamp: 2026-12-20T14:31:20.123329+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

The agent read the export/import module to understand how saved memories are restored, focusing on the replace and skip strategies. This clarifies backup/restore behavior and what data is wiped versus preserved on import.

## Facts
- Inspected /Volumes/AI/agentmemory/src/functions/export-import.ts lines 260-380 via a sed command in an execute_code terminal call
- Import logic supports a "replace" strategy that deletes all records across many KV namespaces before re-importing
- Namespaces cleared on replace: sessions, observations, memories, summaries, actions, actionEdges, routines, signals, checkpoints, sentinels, sketches, crystals, facets, lessons, insights, graphNodes, graphEdges, semantic, procedural, profiles, accessLog
- Import also supports a "skip" strategy that skips already-existing sessions and observations, incrementing stats.skipped
- Stats tracked include sessions, memories, summaries, skipped counts during import

## Concepts
- export/import
- KV storage namespaces
- import strategies replace/skip
- memory records backup restore

## Files
- `/Volumes/AI/agentmemory/src/functions/export-import.ts`

_Importance: 5 · Confidence: 1_
