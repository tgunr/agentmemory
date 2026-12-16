---
type: CommandRun
title: Query projects database for 'software' project
description: Running sqlite3 command to locate project metadata
resource: agentmemory://observation/obs_mx2fhvnw_89b3b89dd3f3
tags: ["SQLite", "database query", "project management", "commandrun"]
timestamp: 2026-11-29T22:46:27.980620+00:00
source: agentmemory
session_id: local-1b191a14ae1aa0430eacb0ee186260dd1844e339ee3bea188659dc7a8d696e87
importance: 3
confidence: 1
---
# Summary

The agent attempted to retrieve project details for 'software' from the local Hermes projects database. The query returned no results, suggesting the project does not exist under that specific name or slug.

## Facts
- Database location: ~/.hermes/projects.db
- Query attempted to match slug 'software' or name 'Software'
- The command returned an empty output

## Concepts
- SQLite
- database query
- project management

## Files
- `~/.hermes/projects.db`

_Importance: 3 · Confidence: 1_
