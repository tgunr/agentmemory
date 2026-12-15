---
type: FileRead
title: Read kilo_usage.py script
description: Inspecting the Hermes usage meter collector
resource: agentmemory://observation/obs_mxnn5cs1_f660481ad602
tags: ["usage meter", "session management", "trpc API", "token counting", "Python automation", "fileread"]
timestamp: 2026-12-14T19:03:50.257754+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 3
confidence: 1
---
# Summary

The user read the source code for the kilo_usage.py script. This script is responsible for monitoring Kilo credits and token usage for the Hermes runtime to display in a macOS menu bar app.

## Facts
- Script: /Users/davec/.hermes/scripts/kilo_usage.py
- Purpose: Collects per-session usage/balance data for a Swift menu bar app.
- Logic: Identifies active Hermes session from active_sessions.json or state.db.
- Handles 'kilocode' provider via Kilo trpc API with a 300s cache.
- Handles free models by counting token in/out via session state.
- Outputs status to kilo_usage_status.json and kilo_usage_status.txt.

## Concepts
- usage meter
- session management
- trpc API
- token counting
- Python automation

## Files
- `/Users/davec/.hermes/scripts/kilo_usage.py`

_Importance: 3 · Confidence: 1_
