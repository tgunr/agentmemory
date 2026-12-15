---
type: discovery
title: Directory listing of Hermes free profile
description: Exploring the contents of /Users/davec/.hermes/profiles/free
resource: agentmemory://observation/obs_mxno1yft_8bb3c2f9528f
tags: ["directory traversal", "SQLite database", "YAML configuration", "file system structure", "discovery"]
timestamp: 2026-12-14T19:29:11.321771+00:00
source: agentmemory
session_id: local-b703780fc520eb26fb439fbc4f4a63ad4af592788ff381a6c600937dce6e382b
importance: 3
confidence: 1
---
# Summary

The agent performed a directory listing of the Hermes 'free' profile path. This reveals the file structure and key data stores (SQLite databases, YAML configs) used by the Hermes system.

## Facts
- The directory contains 42 entries: 23 directories and 19 files.
- Key files include config.yaml, profile.yaml, projects.db, and state.db (SQLite).
- Contains various operational directories like assets, audio_cache, logs, memories, plugins, and skills.
- Presence of .env and .skills_prompt_snapshot.json suggests configuration and prompt management.
- SQLite write-ahead logs (state.db-wal) and shared memory (state.db-shm) are present.

## Concepts
- directory traversal
- SQLite database
- YAML configuration
- file system structure

## Files
- `/Users/davec/.hermes/profiles/free`

_Importance: 3 · Confidence: 1_
