---
type: CommandRun
title: Hermes projects database queried via sqlite3
description: Terminal command listing ~/.hermes/projects.db schema and rows
resource: agentmemory://observation/obs_mxyhagr5_ae008db808d4
tags: ["sqlite3", "Hermes projects database", "project_folders", "commandrun"]
timestamp: 2026-12-22T09:05:18.929172+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 3
confidence: 1
---
# Summary

A terminal command listed the Hermes projects database file and queried its projects and project_folders tables using sqlite3. The output reveals 24 registered projects with their primary paths and archive status, providing visibility into the project directory structure managed by Hermes.

## Facts
- Database file located at ~/.hermes/projects.db
- Query selected projects (id, slug, name, primary_path, archived) and project_folders (project_id, path, label, is_primary)
- 24 projects returned including website, openwarp, dxf, hermes, home, factor, ctc, designs, ideas, systems
- Archived projects: crs-swag (CRS Swag) and eviction
- Primary paths span /Volumes/... and /Users/davec/... locations
- Command completed successfully (status: ok, duration_ms: 183)

## Concepts
- sqlite3
- Hermes projects database
- project_folders

## Files
- `~/.hermes/projects.db`

_Importance: 3 · Confidence: 1_
