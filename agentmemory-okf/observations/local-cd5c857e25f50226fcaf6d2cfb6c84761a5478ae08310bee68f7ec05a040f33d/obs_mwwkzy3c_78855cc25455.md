---
type: FileRead
title: Read projects_db.py implementation
description: Examining project creation and retrieval logic
resource: agentmemory://observation/obs_mwwkzy3c_78855cc25455
tags: ["sqlite3", "project management schema", "slugification", "hierarchical data structures", "fileread"]
timestamp: 2026-11-25T20:33:51.960916+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The user read the implementation of projects_db.py to understand how projects are instantiated, linked to folders, and managed in the SQLite backend. This reveals the schema structure for projects and their hierarchical relationships.

## Facts
- create_project function handles name validation, slug generation, and primary path assignment.
- Projects are stored in a SQLite database using 'projects' and 'project_folders' tables.
- The system prevents self-parenting and duplicate primary paths unless allow_duplicate_path is True.
- Project IDs are generated using 'p_' prefix followed by 8 hex characters via secrets.token_hex(4).

## Concepts
- sqlite3
- project management schema
- slugification
- hierarchical data structures

## Files
- `/Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project/hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
