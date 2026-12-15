---
type: discovery
title: Directory listing of Hermes cron directory
description: Exploring /Users/davec/.hermes/cron
resource: agentmemory://observation/obs_mxo7ozgq_c8f1a2c0cf9a
tags: ["cron job management", "distributed locking", "sqlite databases", "state management", "discovery"]
timestamp: 2026-12-15T04:38:58.442682+00:00
source: agentmemory
session_id: local-bdd11de7cfbbba71aae209a4c6343598f2a5b662917e6de18542865dfff8a9b1
importance: 3
confidence: 1
---
# Summary

The agent performed a directory listing of the Hermes cron configuration and data directory. This reveals the structure of the cron system, including its databases, job state files, and locking mechanism.

## Facts
- Directory contains 40 entries: 3 subdirectories and 37 other files/locks.
- Subdirectories include: admissions/, email-inbox-triage/, and output/.
- Key database files: executions.db (1MB), deliveries.db, jobs.json, and notepad.db.
- Multiple .fire-*.lock files are present, suggesting a distributed or transactional locking mechanism.
- Contains state and audit files like email-inbox-triage.state.json and usage_audit.jsonl.

## Concepts
- cron job management
- distributed locking
- sqlite databases
- state management

## Files
- `/Users/davec/.hermes/cron`

_Importance: 3 · Confidence: 1_
