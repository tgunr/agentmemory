---
type: CommandRun
title: Hermes LevelDB snapshot created in /tmp
description: Copied Hermes Local Storage LevelDB files to /tmp/hermes-ls-snapshot/
resource: agentmemory://observation/obs_mtye7g6w_c08cf8a48eee
tags: ["LevelDB", "Hermes Local Storage", "snapshot backup", "commandrun"]
timestamp: 2026-09-12T13:00:10.032438+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A terminal command created a snapshot of Hermes Local Storage LevelDB data by copying log, database, manifest, and current pointer files into /tmp/hermes-ls-snapshot/. The operation completed successfully with exit code 0, though it was initially flagged for involving a delete in a root path before being auto-approved.

## Facts
- Command removed and recreated /tmp/hermes-ls-snapshot/, then copied *.log, *.ldb, CURRENT, and MANIFEST-* files from ~/Library/Application Support/Hermes/"Local Storage"/leveldb
- Snapshot contains 8 files: 012640.ldb, 012641.ldb, 018929.ldb, 018931.ldb, 018932.log, 018933.ldb, CURRENT, MANIFEST-000001
- Command was flagged for delete in root path and auto-approved by smart approval; exit code 0

## Concepts
- LevelDB
- Hermes Local Storage
- snapshot backup

## Files
- `/tmp/hermes-ls-snapshot/`
- `~/Library/Application Support/Hermes/"Local Storage"/leveldb`

_Importance: 5 · Confidence: 1_
