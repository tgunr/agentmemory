---
type: Error
title: projects_db open_db requires db_label keyword argument
description: Debugging hermes_cli.projects_db API usage
resource: agentmemory://observation/obs_mupx7v3u_3f566ba43d42
tags: ["projects_db", "SQLite project registry", "API signature mismatch", "error"]
timestamp: 2026-10-01T19:22:08.823540+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

A debugging script imported hermes_cli.projects_db and confirmed the database path resolves to /Users/davec/.hermes/projects.db. The script then failed because open_db() expects a keyword-only 'db_label' argument in addition to the path, so the subsequent find_by_primary_path lookup for /Users/davec/projects/Develop never executed.

## Facts
- projects_db_path() returned /Users/davec/.hermes/projects.db
- open_db() signature requires a keyword-only argument 'db_label'
- Call pdb.open_db(path) failed with TypeError before find_by_primary_path could run
- Target project path under inspection: /Users/davec/projects/Develop

## Concepts
- projects_db
- SQLite project registry
- API signature mismatch

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 3 · Confidence: 1_
