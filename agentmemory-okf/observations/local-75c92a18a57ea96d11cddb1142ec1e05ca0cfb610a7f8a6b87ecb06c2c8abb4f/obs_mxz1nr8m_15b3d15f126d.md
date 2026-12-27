---
type: CommandRun
title: Enumerated Hermes profile cron directories and root scheduled jobs
description: Terminal command listing ~/.hermes profile cron dirs and parsing ~/.hermes/cron/jobs.json
resource: agentmemory://observation/obs_mxz1nr8m_15b3d15f126d
tags: ["cron scheduling", "Hermes profiles", "system administration", "scheduled tasks", "commandrun"]
timestamp: 2026-12-22T18:35:31.366572+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

The agent ran a terminal command to enumerate Hermes profile cron directories and root scheduled jobs from ~/.hermes/cron/jobs.json. It found cron state files in ctc, free, and systems profiles, an empty default profile, and 10 root cron jobs ranging from nightly mirrors to daily reminders and hourly syncs. The command executed successfully after being auto-approved despite being flagged for inline script execution.

## Facts
- Command checked cron directories for profiles ctc, default, free, and systems
- ctc and free cron contain: dispatch_held.json, executions.db, output, ticker_heartbeat, ticker_last_success
- default cron directory was empty
- systems cron contains: admissions, catch_up_occurrences, deliveries.db, dispatch_held.json, executions.db, external-workers, jobs.json, notepad.db (+shm/wal), output, ticker_heartbeat, ticker_last_success, usage_audit.jsonl
- ~/.hermes/cron/jobs.json is a dict with scheduled tasks including Daily Unfinished-Session Audit (0 2 * * *), Morning briefing (0 8 * * *), Evening wind-down (0 17 * * *), Workday start reminder (0 9 * * 1-5), shared-skills-sync hourly (0 * * * *), prune-request-dumps (0 4 * * *), Important-mail monitor pve (0 6 * * *), and OKF mirror/index tasks
- Command exit code 0, duration 4733ms, no error
- Command was flagged for script execution via python3 -c and auto-approved by a saved 'always' approval

## Concepts
- cron scheduling
- Hermes profiles
- system administration
- scheduled tasks

## Files
- `~/.hermes/profiles/ctc/cron/`
- `~/.hermes/profiles/default/cron/`
- `~/.hermes/profiles/free/cron/`
- `~/.hermes/profiles/systems/cron/`
- `~/.hermes/cron/jobs.json`

_Importance: 5 · Confidence: 1_
