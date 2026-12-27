---
type: discovery
title: sessions table lacks project_id column despite widespread project_id usage
description: Searched hermes_cli codebase and inspected ~/.hermes/state.db sessions schema
resource: agentmemory://observation/obs_mupx19ga_3efcc07314f8
tags: ["database schema", "project_id", "sessions table", "sqlite3 PRAGMA table_info", "discovery"]
timestamp: 2026-10-01T19:17:00.822581+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 7
confidence: 1
---
# Summary

A terminal grep found project_id used extensively throughout the Hermes CLI for Vertex, Bitwarden, and projects DB operations, but the sessions table in ~/.hermes/state.db has no project column. This means sessions are not currently associated with projects despite project_id being a core concept elsewhere in the codebase, which is relevant for any session-scoped project features.

## Facts
- project_id is referenced across hermes_cli/auth.py, proxy_cli.py, model_setup_flows.py, config_defaults.py, and projects_db.py
- projects_db.py defines project_id as TEXT NOT NULL referencing projects(id) in project_folders table
- sqlite3 PRAGMA table_info(sessions) returned no project column; output was "NO project column"
- Command searched *.py under hermes_cli/, api/, agent/ excluding test and kanban files

## Concepts
- database schema
- project_id
- sessions table
- sqlite3 PRAGMA table_info

## Files
- `hermes_cli/auth.py`
- `hermes_cli/proxy_cli.py`
- `hermes_cli/model_setup_flows.py`
- `hermes_cli/config_defaults.py`
- `hermes_cli/projects_db.py`
- `~/.hermes/state.db`

_Importance: 7 · Confidence: 1_
