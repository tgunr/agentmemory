---
type: CommandRun
title: Update freefall project parent_id and description in SQLite
description: Terminal sqlite3 command on ~/.hermes/projects.db
resource: agentmemory://observation/obs_mxvzux7w_0d9f96f30f0b
tags: ["SQLite", "database update", "project hierarchy", "commandrun"]
timestamp: 2026-12-20T15:21:47.948933+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 4
confidence: 1
---
# Summary

A terminal command ran sqlite3 against ~/.hermes/projects.db to update the project with slug='freefall', setting parent_id to p_16507e75 and description to 'Open source alternative to skydive'. The UPDATE reported success, but subsequent verification queries for the freefall slug and its folders returned no visible rows, while a nested-project query showed xtool-studio nested under the Software parent.

## Facts
- Database: ~/.hermes/projects.db
- UPDATE projects SET parent_id='p_16507e75', description='Open source alternative to skydive' WHERE slug='freefall'
- Command exit code 0, no error, printed "updated"
- Verification SELECT for slug='freefall' returned no visible rows
- project_folders query for project_id='p_6ba23579' returned no rows
- Nested view shows xtool-studio child of Software parent at /Volumes/projects/Software/Xtool Studio

## Concepts
- SQLite
- database update
- project hierarchy

## Files
- `~/.hermes/projects.db`

_Importance: 4 · Confidence: 1_
