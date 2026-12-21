---
type: CommandRun
title: Listed all projects from Hermes projects.db registry
description: sqlite3 query on projects table ordered by created_at
resource: agentmemory://observation/obs_mwz7s7zt_1c89b078dfa0
tags: ["sqlite3 query", "project registry schema", "Hermes projects.db", "parent_id hierarchy", "archived flag", "primary_path", "commandrun"]
timestamp: 2026-11-27T16:47:15.065670+00:00
source: agentmemory
session_id: local-a1c8daa656ac76f7d4002dc0f4c350fa2cc704db0891fa8482711b69ef0eac5c
importance: 5
confidence: 1
---
# Summary

The agent queried the Hermes project registry database to enumerate all 16 projects with their slugs, names, parent relationships, primary paths, and archived flags. This establishes the mapping between project identifiers and filesystem roots, including the single parent/child relationship (P3 under Equipment) and two archived projects.

## Facts
- Command: sqlite3 /Users/davec/.hermes/projects.db "SELECT id, slug, name, parent_id, primary_path, archived FROM projects ORDER BY created_at" (exit_code 0)
- Schema columns confirmed: id, slug, name, parent_id, primary_path, archived (plus created_at used for ordering)
- Returns 16 projects; ids use p_ + 8 hex chars format
- Archived projects (archived=1): p_23ec8d8b crs-swag /Volumes/www/html/crs; p_d2874158 eviction /Users/davec/Documents/Eviction
- Active projects include: p_de24ddd0 website /Volumes/www; p_8da6b635 openwarp /Users/davec/Work/openwarp; p_770c6748 dxf /Users/davec/Work/spotlights/DXF; p_aaea2288 develop /Users/davec/projects/Develop; p_4045d7fe hermes /Users/davec/.hermes; p_b4b1cb2e home /Users/davec; p_7431349e imgtagplus /Users/davec/Desktop/DXF/imgtagplus; p_6afabd46 multiboard /Volumes/projects/Multiboard; p_8069fbcf factor /Users/davec/Factor; p_07edb157 ctc Nextcloud path; p_57da9a23 designs iCloud path; p_f427bbf4 ideas /Volumes/projects/Ideas; p_4862a180 equipment /Volumes/projects/Equipment
- Only hierarchical entry: p_2ff8a9f6 p3 (P3) with parent_id p_4862a180 (/Volumes/projects/Equipment/P3)
- Project paths span local /Users/davec, iCloud/Nextcloud CloudStorage, and external /Volumes mounts

## Concepts
- sqlite3 query
- project registry schema
- Hermes projects.db
- parent_id hierarchy
- archived flag
- primary_path

## Files
- `/Users/davec/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
