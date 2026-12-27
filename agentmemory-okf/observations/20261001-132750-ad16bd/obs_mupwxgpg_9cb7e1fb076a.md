---
type: CommandRun
title: Inspected Hermes project SQLite databases
description: Python script queried two .hermes projects.db files to list schema and project rows
resource: agentmemory://observation/obs_mupwxgpg_9cb7e1fb076a
tags: ["SQLite database inspection", "Hermes project registry", "projects table schema", "commandrun"]
timestamp: 2026-10-01T19:14:03.600745+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

A Python script inspected two SQLite databases under ~/.hermes to discover the project registry schema and contents. Both databases share the same table structure, and the primary database lists multiple projects with filesystem paths spanning local directories and mounted volumes. This reveals how Hermes tracks registered projects and their primary locations.

## Facts
- Database /Users/davec/.hermes/projects.db exists and contains tables: projects, project_folders, project_meta, discovered_repos
- Database /Users/davec/.hermes/profiles/default/projects.db exists with the same four tables
- Projects table columns include: id, slug, name, description, icon, color, board_slug, primary_path, created_at, archived
- First DB returned 10 visible projects (limit 15), e.g. website at /Volumes/www, OpenWarp at /Users/davec/Work/openwarp, TurboQuant at /Users/davec/MCP_Local/turboquant-mlx-work
- Second DB exists but no project rows were printed in output

## Concepts
- SQLite database inspection
- Hermes project registry
- projects table schema

## Files
- `/Users/davec/.hermes/projects.db`
- `/Users/davec/.hermes/profiles/default/projects.db`

_Importance: 4 · Confidence: 1_
