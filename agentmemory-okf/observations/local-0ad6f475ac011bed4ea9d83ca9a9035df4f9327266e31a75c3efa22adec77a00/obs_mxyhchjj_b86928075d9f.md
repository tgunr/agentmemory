---
type: CommandRun
title: Hermes develop project list via SQLite and CLI
description: Terminal command queried projects.db and invoked hermes project list
resource: agentmemory://observation/obs_mxyhchjj_b86928075d9f
tags: ["SQLite query", "Hermes CLI project management", "commandrun"]
timestamp: 2026-12-22T09:06:53.263615+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 3
confidence: 1
---
# Summary

A terminal command listed Hermes projects in the develop profile by querying the SQLite database directly and by running the Hermes CLI. Both methods returned a single active project named "freefall" at /Users/davec/Work/freefall, confirming consistency between the database and CLI outputs.

## Facts
- Executed command combined sqlite3 query on ~/.hermes/profiles/develop/projects.db with HERMES_PROFILE=develop hermes project list
- Database row: id=p_6ba23579, slug=freefall, name=Freefall, primary_path=/Users/davec/Work/freefall, archived=0
- CLI output: "freefall Freefall [1 folder(s)]"
- Exit code 0, status ok, no error, duration 2368ms

## Concepts
- SQLite query
- Hermes CLI project management

## Files
- `~/.hermes/profiles/develop/projects.db`

_Importance: 3 · Confidence: 1_
