---
type: discovery
title: Search for files containing 'inbox' in .hermes directory
description: Exploring file structure in the .hermes user directory
resource: agentmemory://observation/obs_mtekhg1x_d0877876aa31
tags: ["profile-based architecture", "cron job management", "SQLite WAL mode", "multi-tenancy", "discovery"]
timestamp: 2026-08-29T16:00:30.594671+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_110011
importance: 3
confidence: 1
---
# Summary

The search was performed to locate files related to 'inbox' within the .hermes directory. The results reveal a complex, multi-profile system containing cron jobs, state databases, and logs for various sub-environments.

## Facts
- Found 50 files matching the pattern '*inbox*' in /Users/davec/.hermes
- Directory structure includes multiple profiles: systems, shop, ranch, personal, ollama, develop, cc, and ai
- Files include cron ticker status files, SQLite WAL/SHM files, logs, and lock files
- The system uses a profile-based architecture for managing different environments

## Concepts
- profile-based architecture
- cron job management
- SQLite WAL mode
- multi-tenancy

## Files
- `/Users/davec/.hermes/profiles/ai/logs/errors.log`
- `/Users/davec/.hermes/cron/jobs.json`
- `/Users/davec/.hermes/profiles/ai/auth.json`
- `/Users/davec/.hermes/shared/nous_auth.json`

_Importance: 3 · Confidence: 1_
