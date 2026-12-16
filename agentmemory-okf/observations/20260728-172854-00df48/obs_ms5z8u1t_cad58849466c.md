---
type: CommandRun
title: Search for project database schema and connection logic
description: Investigating hermes_cli projects_db.py implementation
resource: agentmemory://observation/obs_ms5z8u1t_cad58849466c
tags: ["SQLite", "per-profile storage", "database connection pattern", "hermes_cli", "commandrun"]
timestamp: 2026-07-29T11:04:05.149207+00:00
source: agentmemory
session_id: 20260728_172854_00df48
importance: 5
confidence: 1
---
# Summary

The user executed a grep command to locate the storage mechanism and connection logic for the Hermes project database. This reveals that the system uses per-profile SQLite databases and provides utility functions for connecting to them.

## Facts
- Projects are stored in a per-profile SQLite database located at $HERMES_HOME/projects.db
- The projects_db.py file uses a `projects_db_path()` function to resolve the DB location
- The `connect()` function handles database initialization and accepts an optional `db_path`
- Schema includes a `project_folders` table with a primary key/index on `path`

## Concepts
- SQLite
- per-profile storage
- database connection pattern
- hermes_cli

## Files
- `~/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
