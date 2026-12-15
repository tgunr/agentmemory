---
type: discovery
title: Explore Hermes Cron Directory Structure
description: Listing files in ~/.hermes/cron to understand job management
resource: agentmemory://observation/obs_mxo0yvvx_ca1617ac5643
tags: ["cron job management", "state persistence", "file-based locking", "SQLite databases", "discovery"]
timestamp: 2026-12-15T01:30:43.053884+00:00
source: agentmemory
session_id: local-1e1a7c9949a0ac331154645e46faadc9db2d5d89ad074eb7edb14060cf384b79
importance: 4
confidence: 1
---
# Summary

The user executed a terminal command to inspect the contents of the Hermes cron directory. This revealed the storage pattern for job locks, state files, historical execution logs, and database files used for cron job management.

## Facts
- Directory ~/.hermes/cron contains lock files (prefixed with .fire-)
- Job state is managed via JSON files like email-triage-state.json and jobs.json.bak-*
- Historical run outputs are stored in ~/.hermes/cron/output/a9b330e497a5/ as Markdown files
- Persistence is handled via SQLite databases: deliveries.db and executions.db
- Presence of ticker_last_success and ticker_heartbeat suggests a heartbeat mechanism

## Concepts
- cron job management
- state persistence
- file-based locking
- SQLite databases

## Files
- `~/.hermes/cron/email-triage-state.json`
- `~/.hermes/cron/deliveries.db`
- `~/.hermes/cron/executions.db`
- `~/.hermes/cron/jobs.json.bak-disable-kilo-models`

_Importance: 4 · Confidence: 1_
