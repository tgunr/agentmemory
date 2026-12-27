---
type: CommandRun
title: Failed to retrieve task payload from Hermes kanban DB due to missing column
description: Terminal command run in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muqlpynu_e88f3b8ff9df
tags: ["SQLite schema", "kanban task database", "Hermes", "JSON parsing", "commandrun"]
timestamp: 2026-10-02T06:48:04.023799+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

The command attempted to extract a task's payload from the Hermes kanban database to inspect fields like completion_contract, project, and branch. The tasks table lacks a payload column, so SQLite returned an error, the JSON file was never properly written, and the subsequent Python parsing step failed with a JSON decode error. The fallback path under || also could not recover.

## Facts
- Query: SELECT payload FROM tasks WHERE id='t_c971f783' on ~/.hermes/kanban.db
- SQLite error: no such column: payload
- SQL output (empty/error text) redirected to /tmp/card_full.json
- Python json.load failed with JSONDecodeError: Expecting value: line 1 column 1 (char 0)
- Fallback branch (cd into workdir and re-run Python) would also fail on the empty/invalid JSON file
- Exit code: 1

## Concepts
- SQLite schema
- kanban task database
- Hermes
- JSON parsing

## Files
- `~/.hermes/kanban.db`
- `/tmp/card_full.json`

_Importance: 5 · Confidence: 1_
