---
type: CommandRun
title: Grep for projects.db path definitions in Hermes CLI
description: Searched hermes_cli/projects_db.py and related files for projects_db_path usage
resource: agentmemory://observation/obs_mxyhd2lk_df3b6a4c56df
tags: ["projects database path", "Hermes CLI", "SQLite database path resolution", "commandrun"]
timestamp: 2026-12-22T09:07:20.552669+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 3
confidence: 1
---
# Summary

A terminal grep command was executed to locate all references to projects.db and path-related functions in the Hermes CLI codebase. The results confirmed that projects_db_path() resolves to $HERMES_HOME/projects.db and serves as the default database path across multiple functions including project existence checks.

## Facts
- projects_db_path() is defined at hermes_cli/projects_db.py line 25
- The function returns get_hermes_home() / "projects.db" (line 27)
- Line 122 uses projects_db_path() as default when db_path is None
- Lines 273 and 295 use Path(home) / "projects.db" for project existence and folder lookups
- Command ran in cwd /Users/davec/.hermes/hermes-agent with exit code 0

## Concepts
- projects database path
- Hermes CLI
- SQLite database path resolution

## Files
- `hermes_cli/projects_db.py`

_Importance: 3 · Confidence: 1_
