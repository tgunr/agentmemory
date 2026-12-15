---
type: CommandRun
title: Search for database references in project_tree.py
description: Searching for database-related strings in the TUI gateway project tree
resource: agentmemory://observation/obs_ms5z8r5l_358ada13e0b2
tags: ["database schema", "data serialization", "projects_db", "commandrun"]
timestamp: 2026-07-29T11:04:01.392105+00:00
source: agentmemory
session_id: 20260728_172854_00df48
importance: 3
confidence: 0.9
---
# Summary

The user searched the project_tree.py file to identify how projects and databases are referenced. One match was found indicating a 'projects_db' object is used to convert project data to dictionaries.

## Facts
- Command executed: grep for specific database keywords in ~/.hermes/hermes-agent/tui_gateway/project_tree.py
- Found reference at line 436: projects_db.Project.to_dict()

## Concepts
- database schema
- data serialization
- projects_db

## Files
- `~/.hermes/hermes-agent/tui_gateway/project_tree.py`

_Importance: 3 · Confidence: 0.9_
