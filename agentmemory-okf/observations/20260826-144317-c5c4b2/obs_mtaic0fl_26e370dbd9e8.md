---
type: CommandRun
title: Copy Hermes session to AI profile database
description: Python script migrates session 20260826_095759_48b148 from ~/.hermes/state.db to ~/.hermes/profiles/ai/state.db
resource: agentmemory://observation/obs_mtaic0fl_26e370dbd9e8
tags: ["SQLite database migration", "ID remapping", "FTS index rebuild", "profile session copy", "commandrun"]
timestamp: 2026-08-26T19:49:13.131946+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 5
confidence: 1
---
# Summary

A Python script migrated a single Hermes session from the global state database into the 'ai' profile database. It remapped message IDs to avoid collisions, copied the session row with profile_name='ai', inserted messages and model usage rows via executemany, then rebuilt both FTS indexes and verified counts matched.

## Facts
- Session ID: 20260826_095759_48b148
- Source DB: ~/.hermes/state.db; Target DB: ~/.hermes/profiles/ai/state.db
- Session title: TurboQuant: Ollama teardown logic + wedged TQ serve fix
- 141 messages copied with ID remapping (old ~85347+ to new ~85229+)
- 3 session_model_usage rows copied; profile_name set to 'ai'; cwd: /Users/davec/MCP_Local/turboquant-mlx-work
- FTS indexes (messages_fts, messages_fts_trigram) rebuilt after insert; all counts verified matching

## Concepts
- SQLite database migration
- ID remapping
- FTS index rebuild
- profile session copy

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/ai/state.db`

_Importance: 5 · Confidence: 1_
