---
type: CommandRun
title: Inspected memory file metadata and basic-memory config
description: Post-tool-call hook examining underscore-named file and ~/.basic-memory/config.json
resource: agentmemory://observation/obs_mtg0y6qt_1d41af96100f
tags: ["basic-memory configuration", "file metadata stat", "semantic search embedding", "ファイルメタデータ", "commandrun"]
timestamp: 2026-08-30T16:29:11.712258+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

Ran stat on a memory summary file to check its creation/modification timestamps and size, then displayed the basic-memory configuration JSON to understand the memory system setup including project path, database backend, and semantic search settings.

## Facts
- File 20260613_090729_23008600.md in ~/.startup/basic-memory/summary/agentmemory has birth: 2026-08-30 11:23:59, mtime: 2026-08-30 11:23:59, size: 1203 bytes
- basic-memory config at ~/.basic-memory/config.json: env=dev, default_project=main, project main path=/Users/davec/basic-memory mode=local
- Database backend is sqlite, semantic search enabled with fastembed provider, model bge-small-en-v1.5, min similarity 0.55
- Project mode is local with workspace_id null, local_sync_path null, bisync_initialized false
- Command was flagged by security scan (MEDIUM schemeless URL, HIGH pipe to interpreter) and auto-approved

## Concepts
- basic-memory configuration
- file metadata stat
- semantic search embedding
- ファイルメタデータ

## Files
- `/Users/davec/.startup/basic-memory/summary/agentmemory/20260613_090729_23008600.md`
- `/Users/davec/.basic-memory/config.json`

_Importance: 5 · Confidence: 1_
