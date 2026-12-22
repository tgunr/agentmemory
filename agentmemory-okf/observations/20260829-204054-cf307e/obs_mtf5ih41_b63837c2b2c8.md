---
type: CommandRun
title: Inspect Hermes Local Storage leveldb for workspace data
description: Searched leveldb files under Hermes Application Support for davec/Home workspace JSON strings
resource: agentmemory://observation/obs_mtf5ih41_b63837c2b2c8
tags: ["LevelDB", "local storage", "workspace metadata", "Hermes application", "commandrun"]
timestamp: 2026-08-30T01:49:10.557081+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 5
confidence: 1
---
# Summary

The command listed the Hermes application's Local Storage leveldb directory and ran binary-safe grep/strings searches for entries containing 'davec' and 'Home'. It discovered several leveldb files and log files owned by user davec, and extracted strings revealing workspace paths under /Users/davec/MCP_Local/turboquant-mlx along with a JSON fragment containing an ollama entry and a UUID, indicating stored workspace or session metadata in the leveldb store.

## Facts
- Directory inspected: /Users/davec/Library/Application Support/Hermes/Local Storage/leveldb/
- LevelDB files present: 012640.ldb (2.2MB), 012641.ldb (1.5MB), 013750.ldb (1.6MB), 013748.log, CURRENT, LOCK, LOG, LOG.old, MANIFEST-000001
- Directory owner/permissions: davec staff, drwx------
- Strings found referencing workspace path: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Strings found referencing workspace path: /Users/davec/MCP_Local/turboquant-mlx
- JSON fragment found: ["cc","ollama","personal","ec1fdb9f-cab9-4471-8d89-33797906d1ca","/Users/davec/.
- UUID found in leveldb strings: ec1fdb9f-cab9-4471-8d89-33797906d1ca
- Command exit code: 0

## Concepts
- LevelDB
- local storage
- workspace metadata
- Hermes application

## Files
- `/Users/davec/Library/Application Support/Hermes/Local Storage/leveldb/`

_Importance: 5 · Confidence: 1_
