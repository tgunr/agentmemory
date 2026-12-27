---
type: CommandRun
title: Inspected create_project and add_folder in projects_db.py
description: Terminal grep/sed on ~/.hermes/hermes-agent/hermes_cli/projects_db.py
resource: agentmemory://observation/obs_mupx13vs_d30c6d28e356
tags: ["SQLite project/folder management", "primary path designation", "Python database transaction pattern", "commandrun"]
timestamp: 2026-10-01T19:16:53.605232+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

Examined the SQLite-backed project and folder management logic in hermes_cli/projects_db.py to understand how projects are created, how folders are associated with projects, and how the primary path is determined and maintained. The code enforces unique primary paths by default and auto-assigns primary status to the first folder when none is explicitly set.

## Facts
- create_project defined at line 220; returns str project id
- create_project signature: (conn, name, slug, folders, primary_path, description, icon, color, board_slug, allow_duplicate_path)
- folders normalized to absolute paths; primary_path added to folder set if absent and marked primary, else first folder becomes primary
- raises ValueError if primary path already belongs to another project unless allow_duplicate_path=True
- INSERT INTO projects sets archived=0; board_slug normalized via normalize_slug
- add_folder signature: (conn, project_id, path, label=None, is_primary=False) -> str
- add_folder inserts into project_folders; explicit primary or first folder of empty project becomes primary via _set_primary_locked
- remove_folder shown partially; deletes folder and repoints primary to earliest added folder if removed folder was primary

## Concepts
- SQLite project/folder management
- primary path designation
- Python database transaction pattern

## Files
- `~/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 4 · Confidence: 1_
