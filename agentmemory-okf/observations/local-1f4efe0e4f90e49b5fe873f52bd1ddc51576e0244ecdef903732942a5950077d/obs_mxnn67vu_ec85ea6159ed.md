---
type: CommandRun
title: Query session and usage data from Hermes state database
description: Analyzing billing provider and gateway usage for 'kilo' related endpoints
resource: agentmemory://observation/obs_mxnn67vu_ec85ea6159ed
tags: ["SQLite database", "billing provider audit", "session usage tracking", "API gateway monitoring", "commandrun"]
timestamp: 2026-12-14T19:04:30.570684+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 3
confidence: 1
---
# Summary

The agent executed SQL queries against the local Hermes state database to audit billing and session usage for Kilo-related API gateways. This provides insight into how different billing modes and providers are being utilized within the system.

## Facts
- Querying ~/.hermes/state.db using sqlite3
- Identified billing providers: custom, kilocode, kilo, and auto
- Most frequent billing base URL is https://api.kilo.ai/api/gateway/
- Usage counts for 'kilocode' provider show significant session activity (696 and 655 counts)
- The 'session_model_usage' table tracks usage counts and last_seen timestamps

## Concepts
- SQLite database
- billing provider audit
- session usage tracking
- API gateway monitoring

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
