---
type: discovery
title: Hermes local database and directory inventory
description: Terminal listing of ~/.hermes SQLite databases and directory contents
resource: agentmemory://observation/obs_mv0sluht_d3ed7e1d356e
tags: ["SQLite database", "Write-Ahead Logging (WAL)", "Hermes local storage", "file system discovery", "discovery"]
timestamp: 2026-10-09T09:58:31.064968+00:00
source: agentmemory
session_id: 20261009_030534_37b4eb
importance: 5
confidence: 1
---
# Summary

A terminal listing revealed the ~/.hermes directory structure, dominated by SQLite databases. The main state.db is nearly 1GB with a 13MB WAL file, and the sessions directory holds 2364 entries, indicating heavy local state persistence for the Hermes system.

## Facts
- ~/.hermes contains multiple SQLite databases: kanban.db (290KB), projects.db (45KB), state.db (~996MB), shared-state.db (155KB), verification_evidence.db (159KB), sessions.db (0 bytes)
- ~/.hermes/profiles/default contains projects.db (40KB) and state.db (221KB)
- state.db-wal is 13MB, indicating active SQLite write-ahead logging
- sessions directory contains 2364 entries; state directory has 168 entries; cron has 168 entries
- Most file timestamps cluster around Oct 9 04:58 UTC
- User is davec (staff group) on macOS

## Concepts
- SQLite database
- Write-Ahead Logging (WAL)
- Hermes local storage
- file system discovery

## Files
- `~/.hermes/state.db`
- `~/.hermes/state.db-wal`
- `~/.hermes/kanban.db`
- `~/.hermes/projects.db`
- `~/.hermes/sessions/`
- `~/.hermes/profiles/default/state.db`

_Importance: 5 · Confidence: 1_
