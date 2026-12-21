---
type: CommandRun
title: List ~/.hermes/cron directory contents
description: Terminal command showing cron job state files and locks
resource: agentmemory://observation/obs_mxw7o0xk_a3ccd0136130
tags: ["cron jobs", "file locks", "SQLite database", "job scheduling", "commandrun"]
timestamp: 2026-12-20T19:00:23.096972+00:00
source: agentmemory
session_id: local-c08163e790d04717a9dc52d1b7d47cb2020eb8805f805348fe7c4ba60f3e3e97
importance: 3
confidence: 1
---
# Summary

A terminal command listed the contents of ~/.hermes/cron, revealing a cron-based job system with lock files, SQLite databases (deliveries.db, executions.db, notepad.db), job definitions (jobs.json), state files, and backups. The directory also contains email triage state files and an admissions subdirectory, indicating an automated task runner with persistence and recovery mechanisms.

## Facts
- Command executed: ls -la ~/.hermes/cron 2>/dev/null | head -30; echo ---; ls ~/.hermes/cron/* 2>/dev/null | head -50
- Directory contains multiple .fire-*.lock files dated from 2026
- Key files include deliveries.db, executions.db, jobs.json, notepad.db, dispatch_held.json
- Subdirectories present: admissions, email-inbox-triage
- Job backup files exist with dates: 20260805, 20260823, 20261005-0212, 20261215-okfworkdir
- Tool call completed successfully in 130ms

## Concepts
- cron jobs
- file locks
- SQLite database
- job scheduling

## Files
- `~/.hermes/cron/deliveries.db`
- `~/.hermes/cron/executions.db`
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/notepad.db`
- `~/.hermes/cron/dispatch_held.json`
- `~/.hermes/cron/email-triage-state.json`
- `~/.hermes/cron/admissions/`
- `~/.hermes/cron/email-inbox-triage/`

_Importance: 3 · Confidence: 1_
