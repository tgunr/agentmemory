---
type: CommandRun
title: Explore Hermes cron directory structure
description: Listing configuration and state files in ~/.hermes/cron
resource: agentmemory://observation/obs_mxntgs5l_782a9c0234a5
tags: ["cron job state management", "file-based locking", "SQLite databases", "Hermes cron", "commandrun"]
timestamp: 2026-12-14T22:00:41.097261+00:00
source: agentmemory
session_id: local-db384c23046bb1617ce468be4b2b4e079248e61b775b0f0463fa0c8a84f7dc9c
importance: 3
confidence: 1
---
# Summary

The user executed a command to survey the contents of the Hermes cron directory. This was done to understand the file structure, identify active state files, and locate job configuration or history databases.

## Facts
- Directory contains various .json and .yaml files related to email triage, admissions, and jobs
- Multiple .lock files exist, some dating back to August, indicating job execution locking mechanism
- Database files found: deliveries.db, executions.db, and notepad.db
- State files identified: email-triage-state.json, dispatch_held.json, and jobs.json

## Concepts
- cron job state management
- file-based locking
- SQLite databases
- Hermes cron

## Files
- `~/.hermes/cron/email-triage-state.json`
- `~/.hermes/cron/dispatch_held.json`
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/deliveries.db`
- `~/.hermes/cron/executions.db`

_Importance: 3 · Confidence: 1_
