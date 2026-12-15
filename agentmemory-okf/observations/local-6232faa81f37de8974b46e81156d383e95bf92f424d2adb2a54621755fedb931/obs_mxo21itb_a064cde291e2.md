---
type: CommandRun
title: Inspect Hermes cron and triage directories
description: Listing contents of ~/.hermes/cron/ and checking /tmp for triage files
resource: agentmemory://observation/obs_mxo21itb_a064cde291e2
tags: ["cron jobs", "state management", "sqlite database", "triage process", "commandrun"]
timestamp: 2026-12-15T02:00:45.695540+00:00
source: agentmemory
session_id: local-6232faa81f37de8974b46e81156d383e95bf92f424d2adb2a54621755fedb931
importance: 3
confidence: 1
---
# Summary

The user executed a series of ls commands to survey the current state of the Hermes cron directory and temporary triage files. This helps identify active locks, database files, and the existence of triage-related artifacts in the system.

## Facts
- Directory ~/.hermes/cron/ contains various .lock files, sqlite databases (deliveries.db, executions.db, notepad.db), and JSON state files.
- Found email-inbox-triage.state.json and email-triage-state.json.
- Found jobs.json and multiple backup files (e.g., jobs.json.bak-disable-mail).
- Found /tmp/hermes-verify-inbox-1.json but no other files matching *triage* patterns in /tmp.

## Concepts
- cron jobs
- state management
- sqlite database
- triage process

## Files
- `~/.hermes/cron/deliveries.db`
- `~/.hermes/cron/executions.db`
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/email-inbox-triage.state.json`
- `/tmp/hermes-verify-inbox-1.json`

_Importance: 3 · Confidence: 1_
