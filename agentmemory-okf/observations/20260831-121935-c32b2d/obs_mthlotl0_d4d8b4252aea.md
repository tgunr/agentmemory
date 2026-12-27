---
type: CommandRun
title: Updated Hermes projects database with path fix and new projects
description: Ran SQL via sqlite3 on ~/.hermes/projects.db
resource: agentmemory://observation/obs_mthlotl0_d4d8b4252aea
tags: ["SQLite database", "Hermes projects database", "commandrun"]
timestamp: 2026-08-31T18:57:32.864012+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 6
confidence: 1
---
# Summary

Executed a terminal command that backed up the Hermes projects database, then ran SQL to fix a dead path for the Leveler project and insert two new projects: CarltonCrafted and grok_archive. A final SELECT query confirmed the changes were applied successfully with exit code 0.

## Facts
- Created backup at /tmp/root-projects.db.bak-2 before modifying database
- Updated Leveler project (p_f0198f8a) primary_path and project_folders path to /Volumes/projects/Epoxy/projects/self-leveling-bed
- Inserted CarltonCrafted project (p_grokcc01) with path /Volumes/projects/CarltonCrafted
- Inserted grok_archive project (p_grokar01) with path /Users/davec/data/grok-archive
- Verification SELECT confirmed all 7 projects ordered by created_at

## Concepts
- SQLite database
- Hermes projects database

## Files
- `~/.hermes/projects.db`

_Importance: 6 · Confidence: 1_
