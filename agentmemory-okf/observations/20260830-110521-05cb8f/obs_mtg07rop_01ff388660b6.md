---
type: CommandRun
title: Discovered basic-memory and AgentMemory local stores
description: Terminal listing of ~/.basic-memory and ~/.agentmemory directories
resource: agentmemory://observation/obs_mtg07rop_01ff388660b6
tags: ["basic-memory local storage", "SQLite memory database", "AgentMemory store", "basic-memory ローカルストレージ", "commandrun"]
timestamp: 2026-08-30T16:08:39.141437+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

Ran a shell command to locate basic-memory local files and the AgentMemory (AM) store. The output confirms both ~/.basic-memory and ~/.agentmemory directories exist on the system, containing configuration, a SQLite memory database, logs, caches, and environment files. This establishes where local memory data is persisted for these tools.

## Facts
- ~/.basic-memory exists with config.json, memory.db (57MB SQLite), memory.db-shm, memory.db-wal, fastembed_cache, watch-status.json, and multiple log files
- ~/.basic-memory/config.json is 2470 bytes, last modified Aug 29 12:23
- ~/.basic-memory/memory.db is 57204736 bytes, last modified Aug 30 10:23
- ~/.agentmemory exists with .env, .env.bak, agentmemory-service.pid, backups/, data/, current-session, engine-state.json
- Additional basic-memory-related paths found: ~/.config/basic-memory, ~/.local/bin/basic-memory, ~/basic-memory, ~/.mcpm/servers/basic-memory
- Command exit code was 0, no errors

## Concepts
- basic-memory local storage
- SQLite memory database
- AgentMemory store
- basic-memory ローカルストレージ

## Files
- `~/.basic-memory`
- `~/.basic-memory/config.json`
- `~/.basic-memory/memory.db`
- `~/.agentmemory`
- `~/.agentmemory/.env`
- `~/.agentmemory/engine-state.json`

_Importance: 5 · Confidence: 1_
