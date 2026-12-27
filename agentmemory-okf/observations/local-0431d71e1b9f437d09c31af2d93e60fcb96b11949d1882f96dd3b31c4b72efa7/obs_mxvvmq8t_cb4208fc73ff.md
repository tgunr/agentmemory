---
type: FileRead
title: Read Hermes desktop profile directory
description: Listed 46 entries in /Users/davec/.hermes/profiles/desktop
resource: agentmemory://observation/obs_mxvvmq8t_cb4208fc73ff
tags: ["Hermes desktop profile directory structure", "SQLite database with WAL mode", "配置文件管理", "fileread"]
timestamp: 2026-12-20T13:23:27.196626+00:00
source: agentmemory
session_id: local-0431d71e1b9f437d09c31af2d93e60fcb96b11949d1882f96dd3b31c4b72efa7
importance: 4
confidence: 1
---
# Summary

The agent read the Hermes desktop profile directory, revealing its structural layout including configuration files, SQLite databases (state.db, projects.db), caches, and lock files. This provides context about the local state and configuration of the Hermes desktop profile without modifying anything.

## Facts
- Path is a directory containing 46 entries: 25 subdirectories and 21 files
- Notable files include .env (25,710 bytes), config.yaml (30,438 bytes), profile.yaml (312 bytes), SOUL.md (236 bytes)
- Database files present: projects.db (45,056 bytes), state.db (1,765,376 bytes) with WAL/SHM sidecars
- Cache-related files: provider_models_cache.json (13,968 bytes), .skills_prompt_snapshot.json (93,763 bytes)
- Multiple .lock files exist for state.db, config.yaml, auth, gateway, and checkpoints

## Concepts
- Hermes desktop profile directory structure
- SQLite database with WAL mode
- 配置文件管理

## Files
- `/Users/davec/.hermes/profiles/desktop`

_Importance: 4 · Confidence: 1_
