---
type: discovery
title: Explore Hermes cron directory
description: Listing files in ~/.hermes/cron/ to understand job outputs and locks
resource: agentmemory://observation/obs_mxodyyjp_bd356d8148ff
tags: ["cron job outputs", "file locking", "audit logging", "directory structure", "discovery"]
timestamp: 2026-12-15T07:34:41.509745+00:00
source: agentmemory
session_id: local-a92a6450e520e3baae710db157fd1b3e1e54a4106db858aab31098b6cd9ba360
importance: 3
confidence: 1
---
# Summary

The user executed a command to list the contents and recently modified files within the Hermes cron directory. This reveals the structure of scheduled task outputs and the presence of various operational state and lock files.

## Facts
- Directory contains job outputs in .md format organized by hash subdirectories.
- Lock files exist: .tick.lock and .fire-*.lock.
- Cron state files include ticker_last_success, ticker_heartbeat, and catch_up_occurrences.
- Audit logs are stored in usage_audit.jsonl.

## Concepts
- cron job outputs
- file locking
- audit logging
- directory structure

## Files
- `~/.hermes/cron/ticker_last_success`
- `~/.hermes/cron/ticker_heartbeat`
- `~/.hermes/cron/usage_audit.jsonl`
- `~/.hermes/cron/output/`

_Importance: 3 · Confidence: 1_
