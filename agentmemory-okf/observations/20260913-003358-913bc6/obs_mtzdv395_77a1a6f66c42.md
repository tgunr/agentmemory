---
type: CommandRun
title: Inspect Hermes cron directory and configuration
description: Listing files and reading initial config in ~/.hermes/cron/
resource: agentmemory://observation/obs_mtzdv395_77a1a6f66c42
tags: ["cron jobs", "state management", "job orchestration", "SQLite database", "commandrun"]
timestamp: 2026-09-13T05:38:19.566729+00:00
source: agentmemory
session_id: 20260913_003358_913bc6
importance: 4
confidence: 1
---
# Summary

The user inspected the Hermes cron directory to understand the scheduled tasks and state management. The presence of various .json and .db files indicates a job orchestration system that tracks executions and state.

## Facts
- Directory ~/.hermes/cron/ contains several job state files: email-inbox-triage.state.json, email-triage-state.json, jobs.json, and usage_audit.jsonl.
- SQLite databases are present: executions.db and notepad.db.
- The command attempted to read the first 60 lines of config.yaml, but the output suggests only the directory listing was returned or the file was empty/missing.

## Concepts
- cron jobs
- state management
- job orchestration
- SQLite database

## Files
- `~/.hermes/cron/config.yaml`
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/executions.db`
- `~/.hermes/cron/notepad.db`

_Importance: 4 · Confidence: 1_
