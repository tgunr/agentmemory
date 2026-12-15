---
type: CommandRun
title: Database Inspection and Backup
description: Analyzing sqlite state databases and checking for ID collisions
resource: agentmemory://observation/obs_mxmvb1zc_abc62426c58e
tags: ["sqlite backup", "database collision", "id collisions", "sqlite3 attach", "commandrun"]
timestamp: 2026-12-14T06:04:26.952576+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 6
confidence: 1
---
# Summary

The user executed a diagnostic script to back up Hermes state databases and check for primary key collisions between the 'cc' profile and the default profile. A single ID collision was identified in the sessions table.

## Facts
- Created backups of cc-state.db (75M) and default-state.db (659M) in /tmp
- Detected exactly 1 ID collision between cc/state.db and default/state.db sessions
- sqlite3 used for both backup and cross-database join analysis

## Concepts
- sqlite backup
- database collision
- id collisions
- sqlite3 attach

## Files
- `~/.hermes/profiles/cc/state.db`
- `~/.hermes/state.db`
- `~/.hermes/projects.db`

_Importance: 6 · Confidence: 1_
