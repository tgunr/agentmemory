---
type: FileRead
title: Read Kilo usage meter collector script
description: Inspected /Users/davec/.hermes/scripts/kilo_usage.py, a 348-line Python utility
resource: agentmemory://observation/obs_mtyerdds_4bf6e1397181
tags: ["Python usage meter", "Kilo trpc API", "SQLite session state", "Hermes session tracking", "credits cache", "Swift menu bar app", "fileread"]
timestamp: 2026-09-12T13:15:39.512756+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

The read revealed a Python usage-meter collector that resolves the current Hermes session and provider, fetches paid Kilo credit balances with a 5-minute cache, or counts tokens for free models, then writes status files for a Swift menu bar app. The relevant implementation details were limited to the first 80 lines, so the remaining logic was not inspected.

## Facts
- Script determines the active Hermes session from ~/.hermes/runtime/active_sessions.json, falling back to the newest non-cron session in ~/.hermes/state.db.
- It looks up that session's provider/model in state.db and handles paid Kilo billing via the Kilo trpc API at https://app.kilo.ai/api/trpc, cached for 300 seconds (API_TTL).
- For free models it records token input/output counts for the session.
- It writes JSON status to ~/.hermes/scripts/kilo_usage_status.json and a plain-text mirror to ~/.hermes/scripts/kilo_usage_status.txt for a standalone Swift menu bar app that polls every 30 seconds.
- The model name is intentionally not displayed; only the provider is shown because the meter is per-provider.
- Constants include STATE_DB, RUNTIME_ACTIVE, BALANCE_CACHE at ~/.hermes/scripts/.kilo_balance_cache.json, and CREDITS_URL at https://app.kilo.ai/credits.
- The read was truncated at lines 1-80 of 348 total lines (11249 bytes).

## Concepts
- Python usage meter
- Kilo trpc API
- SQLite session state
- Hermes session tracking
- credits cache
- Swift menu bar app

## Files
- `/Users/davec/.hermes/scripts/kilo_usage.py`

_Importance: 2 · Confidence: 1_
