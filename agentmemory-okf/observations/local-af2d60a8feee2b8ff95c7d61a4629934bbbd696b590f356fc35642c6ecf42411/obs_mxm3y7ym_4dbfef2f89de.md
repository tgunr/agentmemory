---
type: CommandRun
title: grep for "profile" in hermes_cli/projects_db.py
description: Searched profile-related references in the projects database module
resource: agentmemory://observation/obs_mxm3y7ym_4dbfef2f89de
tags: ["per-profile project store", "SQLite database migration", "profile-scoped data access", "commandrun"]
timestamp: 2026-12-13T17:18:38.542573+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 5
confidence: 1
---
# Summary

A terminal grep searched for "profile" references in hermes_cli/projects_db.py, revealing the per-profile project store architecture. The module manages SQLite databases scoped by agent profile, with functions to list, get, and store projects per profile, plus an active profile resolver. A merge conflict marker from commit 9aae281915 indicates recent work scoping discovered_repos by active profile.

## Facts
- Command: grep -n "profile" hermes_cli/projects_db.py | head -30
- Exit code 0, no error, duration 105ms
- File defines a per-profile first-class Project store at $HERMES_HOME/projects.db
- Projects table includes profile TEXT NOT NULL DEFAULT 'default' column
- discovered_repos table also has profile column added via migration
- Key functions: _profile_project_rows, list_profile_projects, get_profile_project, _active_profile
- Merge conflict marker visible at line 530: >>>>>>> 9aae281915 (fix(projects): scope discovered_repos by active profile)

## Concepts
- per-profile project store
- SQLite database migration
- profile-scoped data access

## Files
- `hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
