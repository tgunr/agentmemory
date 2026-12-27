---
type: CommandRun
title: Queried Hermes projects database
description: Listed tables and project rows from ~/.hermes/projects.db
resource: agentmemory://observation/obs_muo08jxd_9f211e3f593a
tags: ["SQLite database", "Hermes project registry", "project_meta / projects schema", "Grok knowledge import", "grok-knowledge", "commandrun"]
timestamp: 2026-09-30T11:11:07.487029+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

Ran sqlite3 against ~/.hermes/projects.db to inspect the Hermes project registry. The projects table contains 9 entries with IDs, names, descriptions, file paths, and timestamps, revealing locally tracked projects including CarltonCrafted and grok-archive which reference imported Grok knowledge from August 2026.

## Facts
- Database path: ~/.hermes/projects.db
- Tables present: discovered_repos, project_folders, project_meta, projects
- Projects table returned 9 rows (website, openwarp, designs, turboquant, leveler, carltoncrafted, grok-archive, dxf, crs-swag)
- Project paths span /Volumes/www, /Users/davec/Work, /Users/davec/MCP_Local/turboquant-mlx-work, /Volumes/projects, /Users/davec/data/grok-archive
- carltoncrafted description notes grok-knowledge imported from Grok on 2026-08-31
- grok-archive description notes archive of imported Grok conversations bucketed by topic

## Concepts
- SQLite database
- Hermes project registry
- project_meta / projects schema
- Grok knowledge import
- grok-knowledge

## Files
- `~/.hermes/projects.db`

_Importance: 4 · Confidence: 1_
