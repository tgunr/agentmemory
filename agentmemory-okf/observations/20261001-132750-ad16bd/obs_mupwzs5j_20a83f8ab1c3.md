---
type: CommandRun
title: Inspect develop profile cron and memory files
description: Terminal command listing Hermes develop profile state and help
resource: agentmemory://observation/obs_mupwzs5j_20a83f8ab1c3
tags: ["Hermes profile management", "cron files", "memory files", "commandrun"]
timestamp: 2026-10-01T19:15:51.745137+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to list the develop profile's cron and memory directories, check for active processes using the profile, and view the hermes profile help. The output shows stored ticker state and memory files with no running process, and confirms a delete subcommand exists for profile removal.

## Facts
- Develop cron files: ticker_last_success, ticker_heartbeat, .tick.lock, .jobs.lock, executions.db
- Develop memories: MEMORY.md (1998 bytes), MEMORY.md.lock (0 bytes), USER.md (1202 bytes), USER.md.lock (0 bytes)
- No process found using HERMES_HOME with develop
- hermes profile subcommands include delete for removing a profile

## Concepts
- Hermes profile management
- cron files
- memory files

## Files
- `/Users/davec/.hermes/profiles/develop/cron/ticker_last_success`
- `/Users/davec/.hermes/profiles/develop/cron/ticker_heartbeat`
- `/Users/davec/.hermes/profiles/develop/cron/.tick.lock`
- `/Users/davec/.hermes/profiles/develop/cron/.jobs.lock`
- `/Users/davec/.hermes/profiles/develop/cron/executions.db`
- `/Users/davec/.hermes/profiles/develop/memories/MEMORY.md`
- `/Users/davec/.hermes/profiles/develop/memories/MEMORY.md.lock`
- `/Users/davec/.hermes/profiles/develop/memories/USER.md`
- `/Users/davec/.hermes/profiles/develop/memories/USER.md.lock`

_Importance: 4 · Confidence: 1_
