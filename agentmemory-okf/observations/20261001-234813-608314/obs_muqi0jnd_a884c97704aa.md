---
type: CommandRun
title: Explored .hermes directory and found kanban config
description: Listed Hermes home directory and grepped config.yaml for kanban references
resource: agentmemory://observation/obs_muqi0jnd_a884c97704aa
tags: ["kanban", "SQLite database", "configuration file", "Hermes agent", "commandrun"]
timestamp: 2026-10-02T05:04:19.319060+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

The agent listed the Hermes home directory to understand its structure and searched config.yaml for kanban references. The directory contains a kanban SQLite database with WAL and lock files, and config.yaml defines kanban_decomposer and kanban sections, indicating kanban is an active component in the Hermes system.

## Facts
- Working directory: /Users/davec/.hermes
- Kanban-related files present: kanban, kanban.db, kanban.db-shm, kanban.db-wal, kanban.db.dispatch.lock, kanban.db.init.lock
- config.yaml line 52: kanban_decomposer section
- config.yaml line 338: kanban section
- config.yaml line 679: kanban referenced in a list
- Multiple config.yaml backup files exist, some with redacted secrets

## Concepts
- kanban
- SQLite database
- configuration file
- Hermes agent

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/kanban.db`
- `/Users/davec/.hermes/kanban`

_Importance: 5 · Confidence: 1_
