---
type: CommandRun
title: Query session usage from Hermes state database
description: Checking model usage statistics via SQLite
resource: agentmemory://observation/obs_mxnn6gsh_852c2b1d3d98
tags: ["SQLite", "session tracking", "model usage monitoring", "commandrun"]
timestamp: 2026-12-14T19:04:42.113033+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 3
confidence: 1
---
# Summary

The agent queried the local Hermes state database to monitor session-based model usage. This was done to understand usage patterns or verify tracking for the current session.

## Facts
- Executed read-only SQLite queries against ~/.hermes/state.db
- The specific session count for the current task ID returned 0
- The command attempted to identify the top 5 sessions by model usage

## Concepts
- SQLite
- session tracking
- model usage monitoring

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
