---
type: CommandRun
title: Listed Hermes cron profile directory and config files
description: Enumerated /Users/davec/.hermes/profiles/systems/cron/ contents
resource: agentmemory://observation/obs_mtoikj3z_8cc7f61f424e
tags: ["cron job configuration", "SQLite database state tracking", "Hermes agent profiles", "commandrun"]
timestamp: 2026-09-05T15:04:37.052404+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 2
confidence: 1
---
# Summary

The command listed the Hermes system cron profile directory to locate job definitions. It found jobs.json as the sole configuration file, with SQLite state databases and lock/ticker files indicating scheduled job execution tracking.

## Facts
- Directory /Users/davec/.hermes/profiles/systems/cron/ contains jobs.json, executions.db (20480 bytes), notepad.db (12288 bytes), .jobs.lock, .tick.lock, .fire-c0046e9bde455b6b939f8d8973398c36.lock, ticker_heartbeat, ticker_last_success, and an output/ subdirectory.
- Only one schedule/config file matched the search: /Users/davec/.hermes/profiles/systems/cron/jobs.json (1601 bytes, modified Sep 5 10:03).
- ticker_heartbeat and ticker_last_success are each 18 bytes and timestamped Sep 5 10:04; catch_up_occurrences is 1601 bytes dated Aug 16 06:13.
- The find command used -name '*.json' -o -name '*.yaml' -o -name '*.yml' with 2>/dev/null and head -20, and returned exit code 0.

## Concepts
- cron job configuration
- SQLite database state tracking
- Hermes agent profiles

## Files
- `/Users/davec/.hermes/profiles/systems/cron/jobs.json`
- `/Users/davec/.hermes/profiles/systems/cron/executions.db`
- `/Users/davec/.hermes/profiles/systems/cron/notepad.db`

_Importance: 2 · Confidence: 1_
