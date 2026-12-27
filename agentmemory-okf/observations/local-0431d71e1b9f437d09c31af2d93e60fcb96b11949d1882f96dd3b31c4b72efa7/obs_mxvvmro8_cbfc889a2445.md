---
type: CommandRun
title: Listed Hermes desktop profile directory contents
description: Inspected /Users/davec/.hermes/profiles/desktop/ structure
resource: agentmemory://observation/obs_mxvvmro8_cbfc889a2445
tags: ["Hermes AI agent profile directory", "local agent state management", "configuration files and SQLite databases", "commandrun"]
timestamp: 2026-12-20T13:23:29.047285+00:00
source: agentmemory
session_id: local-0431d71e1b9f437d09c31af2d93e60fcb96b11949d1882f96dd3b31c4b72efa7
importance: 2
confidence: 1
---
# Summary

The user listed the contents of the Hermes desktop profile directory to inspect its structure. The directory reveals a local AI agent installation with persistent state including configuration files, SQLite databases, cache directories, session data, and plugin data. This provides visibility into the agent's file organization and state management approach.

## Facts
- Command executed: ls -la /Users/davec/.hermes/profiles/desktop/
- Exit code: 0, no errors
- Directory contains config files: .env, config.yaml, profile.yaml, SOUL.md
- Directory contains SQLite databases: projects.db, state.db, state.db-wal, state.db-shm
- Directory contains provider_models_cache.json and .skills_prompt_snapshot.json
- Subdirectories include: cache, checkpoints, logs, sessions, skills, plugins, plugins-data, runtime, backups, browser-profile
- Multiple .lock files present for concurrency control (.checkpoints.lock, auth.lock, gateway.lock, etc.)
- Owner: davec, group: staff

## Concepts
- Hermes AI agent profile directory
- local agent state management
- configuration files and SQLite databases

## Files
- `/Users/davec/.hermes/profiles/desktop/`

_Importance: 2 · Confidence: 1_
