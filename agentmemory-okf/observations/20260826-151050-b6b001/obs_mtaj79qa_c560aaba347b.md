---
type: CommandRun
title: Inspect data directories and project discovery logic
description: Terminal command run in agentmemory repo
resource: agentmemory://observation/obs_mtaj79qa_c560aaba347b
tags: ["project discovery", "data directory", "state_store.db", "stream_store", "commandrun"]
timestamp: 2026-08-26T20:13:31.515247+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 4
confidence: 1
---
# Summary

A terminal command listed the contents of data, data.migrated, and data.old directories and grepped the source for project discovery logic. The directories each contain state_store.db and stream_store, with data.migrated also holding a nested data folder. The only project discovery match found references ~/.claude/projects as the default root in replay.ts.

## Facts
- Three data directory variants exist: data, data.migrated, and data.old
- Each data directory contains state_store.db and stream_store
- data.migrated additionally contains a nested data subdirectory
- Project discovery uses defaultRoot = join(homedir(), ".claude", "projects") in src/functions/replay.ts:305

## Concepts
- project discovery
- data directory
- state_store.db
- stream_store

## Files
- `src/functions/replay.ts`
- `data`
- `data.migrated`
- `data.old`

_Importance: 4 · Confidence: 1_
