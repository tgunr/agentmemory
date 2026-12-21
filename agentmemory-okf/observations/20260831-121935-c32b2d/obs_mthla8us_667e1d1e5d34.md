---
type: CommandRun
title: Queried Hermes project databases across profiles
description: terminal sqlite3 lookup of projects and project_meta tables
resource: agentmemory://observation/obs_mthla8us_667e1d1e5d34
tags: ["sqlite3", "hermes profiles", "project database", "commandrun"]
timestamp: 2026-08-31T18:46:12.817551+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 2
confidence: 1
---
# Summary

Executed a sqlite3 command to inspect project records in Hermes profiles. The default profile had no projects, while the personal profile contained two projects: recipies and banking, with their primary file paths. The project_meta table in the default profile was empty.

## Facts
- Ran sqlite3 against ~/.hermes/profiles/default/projects.db, ~/.hermes/profiles/personal/projects.db, and ~/.hermes/profiles/default/projects.db (project_meta)
- Default projects.db returned no rows (empty before ---personal)
- Personal projects.db returned two rows: p_630fef30|recipies|/Users/davec/Documents/Recipes and p_ee2a7d4a|banking|/Users/davec/Documents/Finance/USAA
- project_meta query in default profile returned no rows (empty after ---meta-default)
- Exit code 0, no errors

## Concepts
- sqlite3
- hermes profiles
- project database

## Files
- `~/.hermes/profiles/default/projects.db`
- `~/.hermes/profiles/personal/projects.db`

_Importance: 2 · Confidence: 1_
