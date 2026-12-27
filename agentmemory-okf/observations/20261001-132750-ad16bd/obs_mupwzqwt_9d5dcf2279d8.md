---
type: CommandRun
title: Inspect Hermes projects SQLite database
description: Python script querying /Users/davec/.hermes/projects.db and checking candidate directories
resource: agentmemory://observation/obs_mupwzqwt_9d5dcf2279d8
tags: ["SQLite database", "Hermes project management", "project_folders", "commandrun"]
timestamp: 2026-10-01T19:15:50.139810+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

A Python script inspected the Hermes projects database to view table schemas, enumerate all projects with their primary paths, list project_folders rows, and verify existence of candidate development directories. This reveals project storage locations and confirms /Users/davec/Work is available while other candidate dirs are missing.

## Facts
- Database path: /Users/davec/.hermes/projects.db
- projects table schema: id TEXT, slug TEXT, name TEXT, description TEXT, icon TEXT, color TEXT, board_slug TEXT, primary_path TEXT, created_at INTEGER, archived INTEGER
- project_folders table schema: project_id TEXT, path TEXT, label TEXT, is_primary INTEGER, added_at INTEGER
- 10 projects listed including 3D, CRS Swag, CarlsonCrafted, DXF, Leveler, OpenWarp, TurboQuant, WebSite, designs, grok_archive
- /Users/davec/Work exists (True); /Users/davec/Work/develop, /Users/davec/develop, /Volumes/projects/develop, /Users/davec/Dev do not exist
- Script exited with code 0, captured 2673 bytes of stdout

## Concepts
- SQLite database
- Hermes project management
- project_folders

## Files
- `/Users/davec/.hermes/projects.db`

_Importance: 3 · Confidence: 1_
