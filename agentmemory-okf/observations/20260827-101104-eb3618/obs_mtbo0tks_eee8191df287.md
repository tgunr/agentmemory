---
type: CommandRun
title: Inspect projects database schema and content
description: Querying SQLite database for project metadata
resource: agentmemory://observation/obs_mtbo0tks_eee8191df287
tags: ["SQLite schema", "project management", "database inspection", "commandrun"]
timestamp: 2026-08-27T15:16:14.905687+00:00
source: agentmemory
session_id: 20260827_101104_eb3618
importance: 5
confidence: 1
---
# Summary

The command retrieved the schema and all records from the hermes projects SQLite database. This provides the structural definition and current state of all managed projects in the system.

## Facts
- Database path: /Users/davec/.hermes/projects.db
- Table 'projects' contains: id, slug, name, description, icon, color, board_slug, primary_path, created_at, archived
- Four projects exist: website, openwarp, designs, and turboquant
- Project 'turboquant' is located at /Users/davec/MCP_Local/turboquant-mlx-work

## Concepts
- SQLite schema
- project management
- database inspection

## Files
- `/Users/davec/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
