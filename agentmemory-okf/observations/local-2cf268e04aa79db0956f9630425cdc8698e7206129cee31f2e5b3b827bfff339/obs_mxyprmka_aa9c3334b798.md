---
type: CommandRun
title: Hermes directory search for pattern and SQLite databases
description: Executed grep and find via hermes_tools terminal under /home/davec/.hermes
resource: agentmemory://observation/obs_mxyprmka_aa9c3334b798
tags: ["filesystem search", "SQLite database discovery", "Hermes tool cache", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T13:02:36.538864+00:00
source: agentmemory
session_id: local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339
importance: 3
confidence: 1
---
# Summary

A terminal search was executed via hermes_tools to locate files containing the pattern t_e558747b and identify SQLite databases under /home/davec/.hermes. The search returned cached terminal JSON files, session request dumps, and multiple SQLite database files across cache, sessions, projects, state, telemetry, and profiles directories. The operation completed successfully without errors after approximately 150 seconds.

## Facts
- Searched /home/davec/.hermes recursively for pattern 't_e558747b' using grep -rIl
- Found 10 cache/pruned terminal JSON files matching the pattern, dated 20261222T120718Z
- Found multiple request_dump JSON files in /home/davec/.hermes/sessions
- Discovered SQLite databases: projects.db, travel.sqlite, metrics.sqlite3, state.db, notepad.db, deliveries.db, executions.db, verification_evide...
- Databases located in cache, sessions, projects, state, telemetry, and profiles subdirectories
- Command completed successfully in 150281ms with no errors
- Task ID: local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339

## Concepts
- filesystem search
- SQLite database discovery
- Hermes tool cache
- terminal command execution

## Files
- `/home/davec/.hermes`

_Importance: 3 · Confidence: 1_
