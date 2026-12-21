---
type: CommandRun
title: Session consolidation script fails on missing SessionDB attribute
description: Terminal command backed up state.db then ran write_okf_sessions.py which failed on many session files
resource: agentmemory://observation/obs_mti6po1z_c2ab277ed767
tags: ["SessionDB", "_execute_read", "session consolidation", "Hermes import script", "commandrun"]
timestamp: 2026-09-01T04:46:04.279010+00:00
source: agentmemory
session_id: 20260831_233730_47a379
importance: 5
confidence: 1
---
# Summary

A terminal command backed up the Hermes state database to /tmp/state.db.pre-claude-import, then attempted to import OKF sessions using write_okf_sessions.py. The script failed on numerous claude__*.md session files because the SessionDB object lacks the _execute_read attribute that the script calls, indicating an API mismatch between the import script and the database class.

## Facts
- Backup created: cp ~/.hermes/state.db /tmp/state.db.pre-claude-import succeeded
- Script executed: python3 ~/.hermes/skills/session-consolidation/scripts/write_okf_sessions.py --bundle ~/data/consolidated-okf/bundle
- Multiple claude__*.md session files failed with error: 'SessionDB' object has no attribute '_execute_read'
- Output was truncated but shows repeated failures across many session markdown files

## Concepts
- SessionDB
- _execute_read
- session consolidation
- Hermes import script

## Files
- `~/.hermes/state.db`
- `/tmp/state.db.pre-claude-import`
- `~/.hermes/skills/session-consolidation/scripts/write_okf_sessions.py`
- `~/data/consolidated-okf/bundle`

_Importance: 5 · Confidence: 1_
