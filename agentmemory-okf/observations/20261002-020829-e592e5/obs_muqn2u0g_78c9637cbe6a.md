---
type: CommandRun
title: Inspected Hermes projects.db and missing worker profile
description: Terminal check in /Users/davec/.hermes for project p_770c6748 and profiles/worker
resource: agentmemory://observation/obs_muqn2u0g_78c9637cbe6a
tags: ["SQLite projects table", "Hermes profile directory", "project metadata lookup", "commandrun"]
timestamp: 2026-10-02T07:26:04.141249+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

The terminal inspection confirmed the root projects database has a DXF project record at /Users/davec/Work/spotlights/DXF and 11 total project rows, while the expected profiles/worker directory is absent. This clarifies that project metadata exists in the root DB but not under that worker path.

## Facts
- The command ran in /Users/davec/.hermes and exited 0.
- ~/.hermes/profiles/worker/ does not exist: ls reported "No such file or directory".
- Root projects.db tables are discovered_repos, project_folders, project_meta, and projects.
- projects contains 11 rows.
- Row for p_770c6748 is: p_770c6748|dxf|DXF|||||/Users/davec/Work/spotlights/DXF|1789914128|0.

## Concepts
- SQLite projects table
- Hermes profile directory
- project metadata lookup

## Files
- `/Users/davec/.hermes/projects.db`
- `/Users/davec/Work/spotlights/DXF`

_Importance: 3 · Confidence: 1_
