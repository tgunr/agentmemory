---
type: CommandRun
title: Inserted 'freefall' project into Hermes projects database
description: sqlite3 terminal command against ~/.hermes/projects.db
resource: agentmemory://observation/obs_mxvzv6mb_ba86e72837e6
tags: ["SQLite", "Hermes projects database", "INSERT OR IGNORE", "commandrun"]
timestamp: 2026-12-20T15:22:00.131353+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the schema of the projects and project_folders tables in ~/.hermes/projects.db, then inserted a new 'freefall' project with its primary folder using INSERT OR IGNORE. Verification confirmed the project row, its folder entry, and that exactly one project matches the slug/name 'freefall'.

## Facts
- Database: ~/.hermes/projects.db; tables projects and project_folders inspected via .schema
- Inserted project id=p_6ba23579, slug='freefall', name='Freefall', description='Open source alternative to skydive', primary_path='/Users/davec/Work/freefall', parent_id=p_16507e75 (parent name 'Software'), archived=0
- Inserted project_folder: project_id=p_6ba23579, path='/Users/davec/Work/freefall', label='source', is_primary=1
- Verification query returned 1 row for slug/name 'freefall'; no duplicates
- Command exit code 0, no error; insert reported 'inserted'

## Concepts
- SQLite
- Hermes projects database
- INSERT OR IGNORE

## Files
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
