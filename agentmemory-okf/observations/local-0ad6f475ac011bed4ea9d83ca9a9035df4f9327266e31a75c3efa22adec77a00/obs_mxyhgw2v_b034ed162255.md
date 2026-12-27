---
type: FileRead
title: Inspect project folder DB functions (add/remove/set_primary/update)
description: hermes_cli/projects_db.py
resource: agentmemory://observation/obs_mxyhgw2v_b034ed162255
tags: ["SQLite project DB", "folder management", "primary folder", "fileread"]
timestamp: 2026-12-22T09:10:18.727992+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

Read source of project DB helpers to understand folder/project mutation semantics. update_project selectively patches fields, add_folder handles primary assignment and idempotent inserts, remove_folder repoints primary on deletion.

## Facts
- update_project patches top-level project fields; only non-None fields change; "" clears icon/color/board_slug to NULL, None leaves untouched
- add_folder inserts folder with INSERT OR IGNORE, sets label if provided, makes primary if is_primary=True or no existing primary folder
- remove_folder deletes folder and repoints primary if the removed folder was primary
- Functions use write_txn context manager and _normalize_path/_execute_rowcount helpers

## Concepts
- SQLite project DB
- folder management
- primary folder

## Files
- `hermes_cli/projects_db.py`

_Importance: 4 · Confidence: 1_
