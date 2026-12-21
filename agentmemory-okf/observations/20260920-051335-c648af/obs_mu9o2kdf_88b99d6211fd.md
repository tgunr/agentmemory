---
type: file_write
title: Wrote kilo_usage.py Hermes usage meter script
description: /Users/davec/.hermes/scripts/kilo_usage.py
resource: agentmemory://observation/obs_mu9o2kdf_88b99d6211fd
tags: ["Python usage meter script", "Hermes session detection", "Kilo trpc API balance caching", "menu bar status file", "file_write"]
timestamp: 2026-09-20T10:21:46.269460+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 5
confidence: 1
---
# Summary

A Python usage meter collector was written to the Hermes scripts directory. It detects the active Hermes session, looks up the provider/model in state.db, fetches Kilo credit balance (cached) for paid sessions or token counts for free models, and emits JSON/text status files for a Swift menu bar app. The write was verified and lint passed.

## Facts
- Wrote 12600 bytes to /Users/davec/.hermes/scripts/kilo_usage.py
- Directories created: true; verified: true; lint status: ok
- Script is per-session aware, reading active sessions from ~/.hermes/runtime/active_sessions.json or state.db
- Supports paid Kilo (kilocode) via trpc API with 300s balance cache, and free models via token in/out counts
- Writes kilo_usage_status.json and kilo_usage_status.txt consumed by a Swift menu bar app polling every 30s
- Model name is intentionally not displayed; only provider label is shown

## Concepts
- Python usage meter script
- Hermes session detection
- Kilo trpc API balance caching
- menu bar status file

## Files
- `/Users/davec/.hermes/scripts/kilo_usage.py`

_Importance: 5 · Confidence: 1_
