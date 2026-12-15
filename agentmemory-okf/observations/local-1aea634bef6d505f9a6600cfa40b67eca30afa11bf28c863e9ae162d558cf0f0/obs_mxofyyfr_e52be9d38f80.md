---
type: CommandRun
title: Inspect Hermes cron directory and state files
description: Listing files in ~/.hermes/cron/ and identifying state management files
resource: agentmemory://observation/obs_mxofyyfr_e52be9d38f80
tags: ["cron job management", "state persistence", "SQLite database", "JSON state files", "commandrun"]
timestamp: 2026-12-15T08:30:40.599532+00:00
source: agentmemory
session_id: local-1aea634bef6d505f9a6600cfa40b67eca30afa11bf28c863e9ae162d558cf0f0
importance: 3
confidence: 1
---
# Summary

The user executed a diagnostic command to inspect the Hermes cron directory structure and recent file activity. This reveals the persistence layer (SQLite databases and JSON files) used for managing jobs, executions, and triage states.

## Facts
- Directory ~/.hermes/cron/ contains executions.db, deliveries.db, and jobs.json
- State tracking files include email-inbox-triage.state.json and email-triage-state.json
- Jobs are partially stored as JSON files in the admissions/ subdirectory
- System timestamp is 2026-12-15T08:30:40Z

## Concepts
- cron job management
- state persistence
- SQLite database
- JSON state files

## Files
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/executions.db`
- `~/.hermes/cron/deliveries.db`
- `~/.hermes/cron/email-inbox-triage.state.json`
- `~/.hermes/cron/admissions/`

_Importance: 3 · Confidence: 1_
