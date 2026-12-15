---
type: CommandRun
title: List active Hermes projects
description: Querying projects.db via sqlite3
resource: agentmemory://observation/obs_mwz85m7t_ffb2b868cf25
tags: ["sqlite3", "project management", "database query", "commandrun"]
timestamp: 2026-11-27T16:57:40.025551+00:00
source: agentmemory
session_id: local-2f0d44e6fb4f992bacc38fe53d9b57daa063e4b9a9e065c0147c16946442d594
importance: 3
confidence: 1
---
# Summary

The agent executed a SQL query against the local Hermes projects database to identify available project directories. This provides context on where user projects are located across various paths like CloudStorage, Work, and external Volumes.

## Facts
- Database location: ~/.hermes/projects.db
- Retrieved 13 top-level, non-archived projects
- Columns: id, slug, name, primary_path

## Concepts
- sqlite3
- project management
- database query

## Files
- `~/.hermes/projects.db`

_Importance: 3 · Confidence: 1_
