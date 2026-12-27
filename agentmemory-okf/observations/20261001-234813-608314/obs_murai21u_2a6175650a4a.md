---
type: CommandRun
title: Query projects.db for project p_770c6748 and project_folders
description: Inspected ~/.hermes/projects.db schema/data for DXF project
resource: agentmemory://observation/obs_murai21u_2a6175650a4a
tags: ["SQLite schema inspection", "projects database", "Hermes project management", "commandrun"]
timestamp: 2026-10-02T18:21:45.566976+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 3
confidence: 1
---
# Summary

The command inspected the Hermes projects database to locate project p_770c6748 and enumerate project folders. It found the DXF project rooted at /Users/davec/Work/spotlights/DXF and confirmed the projects table uses primary_path (not primary_repo). The final summary query errored due to the wrong column name.

## Facts
- Project p_770c6748 exists: slug "dxf", name "DXF", primary_path "/Users/davec/Work/spotlights/DXF", archived 0, created_at 1789914128
- projects table columns: id, slug, name, description, icon, color, board_slug, primary_path, created_at, archived
- project_folders table links project_id to path with is_primary and added_at fields
- Query "SELECT id, name, primary_repo" failed: no such column primary_repo (correct column is primary_path)
- project_folders contains entries for multiple projects including p_de24ddd0 (www, html, design), p_8da6b635 (openwarp), p_f23c1670 (designs), etc.

## Concepts
- SQLite schema inspection
- projects database
- Hermes project management

## Files
- `/Users/davec/.hermes/projects.db`

_Importance: 3 · Confidence: 1_
