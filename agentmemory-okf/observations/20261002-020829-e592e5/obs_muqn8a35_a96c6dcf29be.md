---
type: discovery
title: Inspect Hermes profiles schema and filesystem
description: Exploring 'shop' and 'ranch' profiles in ~/.hermes
resource: agentmemory://observation/obs_muqn8a35_a96c6dcf29be
tags: ["SQLite schema inspection", "profile management", "filesystem enumeration", "discovery"]
timestamp: 2026-10-02T07:30:18.254854+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

The agent executed a batch command to inspect the directory structure and SQLite content of two different Hermes profiles ('shop' and 'ranch'). This reveals the schema of projects.db and the presence of skills, cron jobs, and state management files.

## Facts
- Profile 'shop' contains 2 projects: '3d-prints' and '3d-prints-sharpwheel'.
- 'shop' has 39 skills and uses state.db (large WAL file).
- Profile 'ranch' has 0 projects in projects.db, 2 project_meta rows, and 0 project_folders.
- 'ranch' has 40 skills.
- Both profiles use SQLite for projects.db and state.db.

## Concepts
- SQLite schema inspection
- profile management
- filesystem enumeration

## Files
- `~/.hermes/profiles/shop/projects.db`
- `~/.hermes/profiles/shop/state.db`
- `~/.hermes/profiles/ranch/projects.db`
- `~/.hermes/profiles/ranch/state.db`

_Importance: 5 · Confidence: 1_
