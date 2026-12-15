---
type: discovery
title: Explore Hermes Cron Directory
description: Listing files and searching for urgency patterns in ~/.hermes/cron/
resource: agentmemory://observation/obs_mxnzwq5h_31fc2bba97a1
tags: ["cron job management", "SQLite database", "JSON state management", "audit logging", "discovery"]
timestamp: 2026-12-15T01:01:02.693242+00:00
source: agentmemory
session_id: local-2871946c0696b39f8d6e5c7391d3057f413020ae229089e3adf0eaf3ede51e82
importance: 3
confidence: 1
---
# Summary

The user explored the Hermes cron directory to identify active job files, audit logs, and specific strings related to "urgency classifier" or "needs a reply today". This provides an overview of the cron system's state and data persistence mechanisms.

## Facts
- Directory contains SQLite databases: executions.db, deliveries.db, notepad.db
- Job configurations are stored in jobs.json
- Audit logs are available in usage_audit.jsonl
- Output markdown files are organized by ID and timestamp in the output/ directory
- State files include email-inbox-triage.state.json and dispatch_held.json

## Concepts
- cron job management
- SQLite database
- JSON state management
- audit logging

## Files
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/executions.db`
- `~/.hermes/cron/deliveries.db`
- `~/.hermes/cron/usage_audit.jsonl`

_Importance: 3 · Confidence: 1_
