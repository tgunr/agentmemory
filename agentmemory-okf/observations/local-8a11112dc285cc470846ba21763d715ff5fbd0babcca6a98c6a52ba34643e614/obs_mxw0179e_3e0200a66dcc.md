---
type: CommandRun
title: Inspected Hermes process and project/session databases
description: Terminal command checked running Hermes app and queried develop-state SQLite databases
resource: agentmemory://observation/obs_mxw0179e_3e0200a66dcc
tags: ["SQLite database query", "process inspection", "Hermes agent state", "commandrun"]
timestamp: 2026-12-20T15:26:40.898416+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to verify the Hermes desktop process is running and to inspect the develop profile's SQLite databases. The output confirms one Hermes process is active, a single Freefall project exists in projects.db, and session working-directory distribution shows most activity under /Users/davec/Work.

## Facts
- Hermes.app process running with PID 927 at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes
- projects.db contains one project: id=p_6ba23579, slug=freefall, name=Freefall, path=/Users/davec/Work/freefall
- state.db sessions distribution: /Users/davec/Work has 3 sessions, /Users/davec has 1 session
- Command exit code was 0 with no error message

## Concepts
- SQLite database query
- process inspection
- Hermes agent state

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`
- `~/.hermes/profiles/develop/projects.db`
- `~/.hermes/profiles/develop/state.db`

_Importance: 4 · Confidence: 1_
