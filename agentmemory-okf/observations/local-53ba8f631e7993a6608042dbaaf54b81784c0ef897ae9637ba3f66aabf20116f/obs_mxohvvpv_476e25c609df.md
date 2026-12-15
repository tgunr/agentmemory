---
type: CommandRun
title: Analyze Hermes cache and state storage usage
description: Running disk usage inspection on .cache and .hermes directories
resource: agentmemory://observation/obs_mxohvvpv_476e25c609df
tags: ["disk usage analysis", "SQLite database management", "cache management", "Hermes filesystem structure", "commandrun"]
timestamp: 2026-12-15T09:24:16.339706+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 3
confidence: 1
---
# Summary

The agent executed a Python script to perform a disk usage analysis on the .cache and .hermes directories. This identifies major consumers of disk space within the Hermes environment, specifically highlighting tools and state database backups.

## Facts
- .hermes/tools is the largest directory at 2.5G
- .hermes/state.db is 792M, with several large backups (up to 438M)
- .hermes/state-snapshots is 43M
- .hermes/webui is 123M
- Multiple spawn-ledger.json.tmp files exist, indicating frequent writes or interrupted processes

## Concepts
- disk usage analysis
- SQLite database management
- cache management
- Hermes filesystem structure

## Files
- `~/.hermes/state.db`
- `~/.hermes/tools`
- `~/.hermes/state-snapshots`

_Importance: 3 · Confidence: 1_
