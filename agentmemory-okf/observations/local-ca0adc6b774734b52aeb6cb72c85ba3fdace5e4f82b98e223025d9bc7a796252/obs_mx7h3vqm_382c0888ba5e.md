---
type: discovery
title: Explore Hermes directory structure
description: Inspecting ~/.hermes/ for configuration and state files
resource: agentmemory://observation/obs_mx7h3vqm_382c0888ba5e
tags: ["directory structure", "state management", "configuration backups", "discovery"]
timestamp: 2026-12-03T11:30:25.006802+00:00
source: agentmemory
session_id: local-ca0adc6b774734b52aeb6cb72c85ba3fdace5e4f82b98e223025d9bc7a796252
importance: 3
confidence: 1
---
# Summary

The user executed a command to check the last email triage timestamp and list the contents of the ~/.hermes directory. This provides a map of the agent's persistent storage, configuration history, and active state databases.

## Facts
- The last email triage run was at 2026-12-03T10:55:00Z.
- The directory contains numerous configuration backups (config.yaml.bak-*).
- Key state files include email-triage-state.json, mail-triage-state.json, and kanban.db.
- There are several temporary spawn-ledger.json files and database files (state.db, projects.db, sessions.db).

## Concepts
- directory structure
- state management
- configuration backups

## Files
- `~/.hermes/email-triage-lastrun.txt`
- `~/.hermes/config.yaml`
- `~/.hermes/state.db`
- `~/.hermes/kanban.db`

_Importance: 3 · Confidence: 1_
