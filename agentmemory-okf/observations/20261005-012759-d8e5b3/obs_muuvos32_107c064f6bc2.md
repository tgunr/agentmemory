---
type: CommandRun
title: Listed Hermes database files and session count
description: Terminal command listing ~/.hermes/*.db and counting session JSON files
resource: agentmemory://observation/obs_muuvos32_107c064f6bc2
tags: ["SQLite database", "Hermes memory system", "state management", "session storage", "データベース", "commandrun"]
timestamp: 2026-10-05T06:38:09.707788+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

A terminal command listed all SQLite database files in ~/.hermes/ and counted session files. The state.db file is exceptionally large at ~961MB with restricted permissions, suggesting it's the primary active state store. A 218MB state.db.1.db likely represents a previous version or backup. The sessions directory holds 1,391 JSON request dumps, indicating extensive request logging history.

## Facts
- ~/.hermes/state.db is 961,560,576 bytes (~961 MB) with restricted permissions (rw-------)
- ~/.hermes/state.db.1.db is 218,345,472 bytes (~218 MB), likely a backup or previous state
- ~/.hermes/shared-state.db is 155,648 bytes with restricted permissions (rw-------)
- ~/.hermes/kanban.db is 290,816 bytes; ~/.hermes/projects.db is 45,056 bytes; ~/.hermes/verification_evidence.db is 159,744 bytes
- ~/.hermes/sessions.db is 0 bytes (empty)
- The ~/.hermes/sessions directory contains 1,391 JSON request dump files
- state.db appears twice in the listing output (duplicate entry)

## Concepts
- SQLite database
- Hermes memory system
- state management
- session storage
- データベース

## Files
- `~/.hermes/state.db`
- `~/.hermes/state.db.1.db`
- `~/.hermes/shared-state.db`
- `~/.hermes/kanban.db`
- `~/.hermes/projects.db`
- `~/.hermes/sessions.db`
- `~/.hermes/verification_evidence.db`
- `~/.hermes/sessions/`

_Importance: 5 · Confidence: 1_
