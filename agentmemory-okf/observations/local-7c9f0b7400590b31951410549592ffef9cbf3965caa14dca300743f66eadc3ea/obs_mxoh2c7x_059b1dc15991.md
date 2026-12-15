---
type: discovery
title: Explore Hermes cron and triage directories
description: Investigating system state and file structure in ~/.hermes
resource: agentmemory://observation/obs_mxoh2c7x_059b1dc15991
tags: ["cron job management", "state persistence", "file locking mechanism", "email triage", "SQLite database", "discovery"]
timestamp: 2026-12-15T09:01:18.045550+00:00
source: agentmemory
session_id: local-7c9f0b7400590b31951410549592ffef9cbf3965caa14dca300743f66eadc3ea
importance: 3
confidence: 1
---
# Summary

The user ran a discovery command to inspect the Hermes cron directory, find triage/inbox related files, and check temporary files. This provides a baseline of the current system state, including active lock files, databases, and job tracking files.

## Facts
- Directory ~/.hermes/cron/ contains multiple .lock files (e.g., .fire-*.lock) and job state files.
- A SQLite database 'executions.db' exists in ~/.hermes/cron/.
- 'email-inbox-triage.state.json' is present in ~/.hermes/cron/.
- 'jobs.json' and 'deliveries.db' are located in ~/.hermes/cron/.
- Triage-related paths identified: ~/.hermes/email-inbox-triage, ~/.hermes/plugin-data/whiteboard/inbox, and ~/.hermes/mail-triage-state.

## Concepts
- cron job management
- state persistence
- file locking mechanism
- email triage
- SQLite database

## Files
- `~/.hermes/cron/executions.db`
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/email-inbox-triage.state.json`
- `~/.hermes/cron/deliveries.db`

_Importance: 3 · Confidence: 1_
