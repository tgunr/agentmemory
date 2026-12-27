---
type: file_edit
title: Add provider usage status readout function to server.py
description: Patch inserted _PROVIDER_USAGE_FEED cache and _provider_usage_fields() before _get_usage()
resource: agentmemory://observation/obs_mu9igxis_b5936b9a34ef
tags: ["provider usage status readout", "file mtime caching", "cron collector feed", "kilo_usage_status.json", "file_edit"]
timestamp: 2026-09-20T07:44:58.801072+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A patch added a provider-usage status readout to the TUI gateway server. The new _provider_usage_fields() function polls a JSON feed written by a cron script (scripts/kilo_usage.py, zero LLM tokens), caches it by file path and mtime, and attaches compact balance info to status output only when the current session's provider or model prefix matches the feed. Errors are silently swallowed so usage reporting never breaks.

## Facts
- Modified file: /Users/davec/.hermes/hermes-agent/tui_gateway/server.py
- Added module-level cache _PROVIDER_USAGE_FEED: dict with path, mtime, data keys
- Added _provider_usage_fields(model, provider) function that reads <hermes home>/scripts/kilo_usage_status.json
- Feed is cached by path and mtime; re-reads only when changed
- Returns provider_usage and optionally provider_usage_url fields only when session provider/model prefix matches the feed
- Missing or unreadable feed is a silent no-op returning empty dict
- Lint status: ok; patch applied successfully
- Warning: server.py was previously read with offset/limit pagination (partial view)

## Concepts
- provider usage status readout
- file mtime caching
- cron collector feed
- kilo_usage_status.json

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 5 · Confidence: 1_
