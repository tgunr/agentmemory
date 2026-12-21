---
type: CommandRun
title: Query Hermes projects database for P3 and Onefinity projects
description: sqlite3 query on ~/.hermes/projects.db
resource: agentmemory://observation/obs_mwz8fk4m_eb527b40d5a6
tags: ["sqlite3 database query", "Hermes projects database", "project hierarchy", "commandrun"]
timestamp: 2026-11-27T17:05:23.878462+00:00
source: agentmemory
session_id: local-2f0d44e6fb4f992bacc38fe53d9b57daa063e4b9a9e065c0147c16946442d594
importance: 3
confidence: 1
---
# Summary

A sqlite3 command was executed against ~/.hermes/projects.db to find projects with parent_id p_4862a180 or matching P3 patterns. The query returned two projects—P3 and Onefinity—both located under /Volumes/projects/Equipment/ and sharing the same parent project p_4862a180.

## Facts
- Command: sqlite3 ~/.hermes/projects.db "SELECT id, slug, name, primary_path, parent_id FROM projects WHERE parent_id = 'p_4862a180' OR slug LIKE '%p3%' OR name LIKE '%P3%'"
- Result row 1: p_2ff8a9f6|p3|P3|/Volumes/projects/Equipment/P3|p_4862a180
- Result row 2: p_bcb8ff18|onefinity|Onefinity|/Volumes/projects/Equipment/Onefinity|p_4862a180
- Exit code: 0, status: ok, duration: 159ms

## Concepts
- sqlite3 database query
- Hermes projects database
- project hierarchy

## Files
- `~/.hermes/projects.db`

_Importance: 3 · Confidence: 1_
