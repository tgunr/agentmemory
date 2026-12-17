---
type: FileRead
title: Read Hermes projects database
description: Inspecting ~/.hermes/projects.db schema and contents
resource: agentmemory://observation/obs_mwz7rswo_948b58881b67
tags: ["SQLite database schema", "project management metadata", "relational data modeling", "fileread"]
timestamp: 2026-11-27T16:46:55.512034+00:00
source: agentmemory
session_id: local-a1c8daa656ac76f7d4002dc0f4c350fa2cc704db0891fa8482711b69ef0eac5c
importance: 4
confidence: 1
---
# Summary

The user read the Hermes SQLite database to understand the project structure and metadata. This reveals how projects, their primary paths, and metadata are stored and managed within the Hermes system.

## Facts
- Database contains 4 tables: discovered_repos, project_folders, project_meta, and projects
- The 'projects' table has 16 rows, including 'website', 'openwarp', 'dxf', and 'develop'
- The 'project_meta' table indicates the active project ID is 'p_4045d7fe'
- Project folders are mapped to specific local paths like /Volumes/www and /Users/davec/Work/openwarp

## Concepts
- SQLite database schema
- project management metadata
- relational data modeling

## Files
- `~/.hermes/projects.db`

_Importance: 4 · Confidence: 1_
