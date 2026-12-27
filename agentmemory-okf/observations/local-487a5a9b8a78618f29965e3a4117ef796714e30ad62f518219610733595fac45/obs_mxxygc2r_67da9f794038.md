---
type: CommandRun
title: List Hermes backups and locate .db files
description: Inspected ~/.hermes_backups for available database backups
resource: agentmemory://observation/obs_mxxygc2r_67da9f794038
tags: ["Hermes backup", "SQLite database", "commandrun"]
timestamp: 2026-12-22T00:18:00.099927+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 2
confidence: 1
---
# Summary

A terminal command listed the Hermes backup directory and located all .db files. The only backup is a pre-consolidation snapshot from 2026-10-02 containing kanban and per-profile project databases.

## Facts
- ~/.hermes_backups contains one backup directory: preconsolidation_20261002_022958
- Backup includes kanban.db and root_projects.db at top level
- Per-profile projects.db files exist for personal, ranch, shop, default, ai, designer, cc, and ollama profiles

## Concepts
- Hermes backup
- SQLite database

## Files
- `~/.hermes_backups/preconsolidation_20261002_022958/kanban.db`
- `~/.hermes_backups/preconsolidation_20261002_022958/root_projects.db`

_Importance: 2 · Confidence: 1_
