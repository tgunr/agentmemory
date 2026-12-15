---
type: CommandRun
title: Query project list from SQLite database
description: Running SQL query against ~/.hermes/projects.db
resource: agentmemory://observation/obs_mx2ffrnq_027df58a67c6
tags: ["SQLite", "project management", "database query", "commandrun"]
timestamp: 2026-11-29T22:44:49.478441+00:00
source: agentmemory
session_id: local-1b191a14ae1aa0430eacb0ee186260dd1844e339ee3bea188659dc7a8d696e87
importance: 3
confidence: 1
---
# Summary

The agent executed a terminal command to list all non-archived, top-level projects stored in the local Hermes SQLite database. This provides a directory of available project slugs for further navigation or manipulation.

## Facts
- Database location: ~/.hermes/projects.db
- Query selected slug and name from unarchived top-level projects
- Found 13 active projects including ctc, dxf, designs, develop, equipment, factor, hermes, home, ideas, multiboard, openwarp, website, and imgtagplus

## Concepts
- SQLite
- project management
- database query

## Files
- `~/.hermes/projects.db`

_Importance: 3 · Confidence: 1_
