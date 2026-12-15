---
type: CommandRun
title: Inspect Hermes cron directory
description: Listing files and lock files in ~/.hermes/cron/
resource: agentmemory://observation/obs_mxnyx94y_62abbac730db
tags: ["cron job management", "file locking", "sqlite databases", "state management", "commandrun"]
timestamp: 2026-12-15T00:33:27.682962+00:00
source: agentmemory
session_id: local-63ef0e08c64efce856783310363a6b6ed2855b0b4c19d5146dffdd0408066ed2
importance: 3
confidence: 1
---
# Summary

The user executed a complex shell command to list the contents of the Hermes cron directory, find files modified in the last 2880 minutes, and view recent output files. This provides an overview of the current state of scheduled tasks, database files, and locking mechanisms.

## Facts
- Directory contains multiple .lock files prefixed with .fire-
- Key data files include deliveries.db, executions.db, jobs.json, and notepad.db
- Presence of task-specific directories: admissions, email-inbox-triage
- State files include email-inbox-triage.state.json and various .bak files for jobs.json

## Concepts
- cron job management
- file locking
- sqlite databases
- state management

## Files
- `~/.hermes/cron/deliveries.db`
- `~/.hermes/cron/executions.db`
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/output/`

_Importance: 3 · Confidence: 1_
