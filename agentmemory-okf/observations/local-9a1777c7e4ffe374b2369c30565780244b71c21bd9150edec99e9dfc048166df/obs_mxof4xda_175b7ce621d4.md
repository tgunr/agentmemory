---
type: discovery
title: Directory listing of Hermes cron directory
description: Exploring /Users/davec/.hermes/cron
resource: agentmemory://observation/obs_mxof4xda_175b7ce621d4
tags: ["cron jobs", "sqlite database", "file locking", "state management", "discovery"]
timestamp: 2026-12-15T08:07:19.534984+00:00
source: agentmemory
session_id: local-9a1777c7e4ffe374b2369c30565780244b71c21bd9150edec99e9dfc048166df
importance: 3
confidence: 1
---
# Summary

The agent performed a directory listing of the Hermes cron directory to understand the system's persistence layer and job management structure. This revealed the presence of SQLite databases, JSON state files, and various lock files used for concurrency control.

## Facts
- The directory contains 40 entries: 3 directories and 37 files.
- Key databases identified: executions.db, deliveries.db, notepad.db.
- Multiple lock files present (e.g., .jobs.lock, .tick.lock, and various .fire-*.lock files).
- State and configuration files include jobs.json, email-inbox-triage.state.json, and usage_audit.jsonl.
- Contains subdirectories: admissions/, email-inbox-triage/, and output/.

## Concepts
- cron jobs
- sqlite database
- file locking
- state management

## Files
- `/Users/davec/.hermes/cron`

_Importance: 3 · Confidence: 1_
