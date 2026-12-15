---
type: file_edit
title: Update SQL ordering column in kilo_usage.py
description: Changing order column from updated_at to last_activity_at
resource: agentmemory://observation/obs_mtlrlzyi_948db941b29e
tags: ["SQL query update", "database schema", "token usage tracking", "file_edit"]
timestamp: 2026-09-03T16:54:23.556836+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 0.9
---
# Summary

The script was patched to reflect a schema change or to use a more accurate timestamp for session activity. This ensures the most recent usage data is correctly fetched from the sessions table.

## Facts
- The SQL query in kilo_usage.py was updated to use last_activity_at instead of updated_at.
- This change targets the retrieval of the most recent session's token usage.

## Concepts
- SQL query update
- database schema
- token usage tracking

## Files
- `/Users/davec/.hermes/scripts/kilo_usage.py`

_Importance: 5 · Confidence: 0.9_
