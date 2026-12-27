---
type: CommandRun
title: List Hermes cron directory and recent triage state files
description: Inspected ~/.hermes/cron and related state databases for cron/email triage artifacts
resource: agentmemory://observation/obs_my44q89g_6dc034d880df
tags: ["cron scheduling", "email triage state", "Hermes local databases", "commandrun"]
timestamp: 2026-12-26T08:00:16.468544+00:00
source: agentmemory
session_id: local-651e0c6b7c16f5b5e8ca2a56e683fc1a617aac75761124529c46ed8ff6fbe232
importance: 3
confidence: 1
---
# Summary

A directory and state-file inspection of the Hermes cron workspace ran successfully. It revealed active cron triage artifacts, recent lock files, and multiple local SQLite state databases that can be used for follow-up cron or email-triage diagnostics.

## Facts
- ~/.hermes/cron contains deliveries.db (155648 bytes, updated Dec 26 01:30), email-triage-state.json, email-inbox-triage.state.json, dispatch_held.json, and numerous .fire-*.lock files
- Relevant state files found: /Users/davec/.hermes/mail-triage-state.json, /Users/davec/.hermes/cron/email-triage-state.json, and /Users/davec/.hermes/cron/email-inbox-triage.state.json
- Hermes databases present include kanban.db, projects.db, sessions.db, shared-state.db, state.db, and verification_evidence.db
- Command completed successfully with exit code 0 and no error

## Concepts
- cron scheduling
- email triage state
- Hermes local databases

## Files
- `/Users/davec/.hermes/cron/email-triage-state.json`
- `/Users/davec/.hermes/cron/email-inbox-triage.state.json`
- `/Users/davec/.hermes/mail-triage-state.json`
- `/Users/davec/.hermes/cron/deliveries.db`

_Importance: 3 · Confidence: 1_
