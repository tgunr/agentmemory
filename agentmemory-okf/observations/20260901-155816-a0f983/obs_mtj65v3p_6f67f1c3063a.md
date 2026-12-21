---
type: CommandRun
title: List agentmemory directory and database files
description: Inspecting ~/.agentmemory/ for service state and state store
resource: agentmemory://observation/obs_mtj65v3p_6f67f1c3063a
tags: ["agent memory service", "state store", "PID files", "commandrun"]
timestamp: 2026-09-01T21:18:26.482124+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 3
confidence: 1
---
# Summary

A terminal command listed the contents of ~/.agentmemory/ and checked for database files. The directory contains agent memory service runtime files including PID files, engine state, configuration, and preferences, but the state_store.db is empty and no SQLite databases are present.

## Facts
- ~/.agentmemory/ contains: agentmemory-service.pid, iii-engine.pid, engine-state.json, iii-config.yaml, preferences.json, launchd-wrapper.sh
- Subdirectories present: backups, current-session, data, images
- /Users/davec/.agentmemory/state_store.db exists but is empty
- No *.sqlite* files exist in ~/.agentmemory/
- Command exit code was 0 with no error

## Concepts
- agent memory service
- state store
- PID files

## Files
- `/Users/davec/.agentmemory/`
- `/Users/davec/.agentmemory/state_store.db`

_Importance: 3 · Confidence: 1_
