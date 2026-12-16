---
type: discovery
title: Inspect Hermes Cron Directory and Jobs
description: Listing contents of ~/.hermes/cron/ and reading jobs.json
resource: agentmemory://observation/obs_mvzfe8aq_00dda32ba706
tags: ["cron scheduling", "JSON job registry", "task automation", "file-based locking", "discovery"]
timestamp: 2026-11-02T15:40:36.862408+00:00
source: agentmemory
session_id: local-963de24bf52e42184aef3b00f56239d39578dd7fd1e8786ad97c80a9aef0de4e
importance: 5
confidence: 1
---
# Summary

The agent explored the Hermes cron directory to understand how scheduled tasks are managed and stored. It retrieved the file list and the first 200 lines of the jobs configuration to identify active scripts and scheduling patterns.

## Facts
- Directory ~/.hermes/cron/ contains multiple lock files, databases (executions.db, deliveries.db, notepad.db), and job configurations.
- jobs.json contains scheduled tasks, including a "Daily Unfinished-Session Audit" run via unfinished_session_audit.py.
- The cron system uses a JSON-based registry for jobs with fields for schedule (cron expr), state, and execution history.
- Multiple backup files for jobs.json exist (e.g., jobs.json.bak-20260805).

## Concepts
- cron scheduling
- JSON job registry
- task automation
- file-based locking

## Files
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/executions.db`

_Importance: 5 · Confidence: 1_
