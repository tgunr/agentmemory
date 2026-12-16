---
type: CommandRun
title: Execution of build_rows.py failed
description: Running asset validation script in workspace
resource: agentmemory://observation/obs_mxoqga0c_9300e24c97c3
tags: ["Python TypeError", "Asset Validation", "NoneType subscriptable error", "commandrun"]
timestamp: 2026-12-15T13:24:04.908700+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 5
confidence: 1
---
# Summary

The asset build script failed due to a bug in its error reporting logic. While it identified several asset validation failures, it crashed while attempting to print a failure message because an expected string field was None.

## Facts
- The command `python3 build_rows.py` exited with status 1.
- Validation results showed 242 rows: 237 pass, 5 fail.
- Failures include 'ground not black' (medium severity) and 'invisible at display size' (high severity).
- A Python TypeError occurred at line 88 of build_rows.py.
- The error `TypeError: 'NoneType' object is not subscriptable` happened when trying to access index 0 of `(r["estkey"] or r["thumb"])`.

## Concepts
- Python TypeError
- Asset Validation
- NoneType subscriptable error

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_aa4dba71/build_rows.py`

_Importance: 5 · Confidence: 1_
