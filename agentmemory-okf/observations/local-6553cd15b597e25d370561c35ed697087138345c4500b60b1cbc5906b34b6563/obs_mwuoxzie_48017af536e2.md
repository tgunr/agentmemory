---
type: CommandRun
title: Inspect projects database schema
description: Querying SQLite database ~/.hermes/projects.db
resource: agentmemory://observation/obs_mwuoxzie_48017af536e2
tags: ["SQLite schema", "Relational database design", "SQLite", "commandrun"]
timestamp: 2026-11-24T12:48:46.598281+00:00
source: agentmemory
session_id: local-6553cd15b597e25d370561c35ed697087138345c4500b60b1cbc5906b34b6563
importance: 5
confidence: 1
---
# Summary

The user executed a terminal command to inspect the schema and table list of the local Hermes projects database. This provides the structural foundation for how projects, folders, and discovered repositories are persisted.

## Facts
- Database contains tables: projects, project_folders, project_meta, and discovered_repos
- projects table uses TEXT for id and includes fields like slug, name, board_slug, and primary_path
- project_folders table links to projects via project_id with ON DELETE CASCADE
- discovered_repos tracks repository root paths and last seen timestamps

## Concepts
- SQLite schema
- Relational database design
- SQLite

## Files
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
