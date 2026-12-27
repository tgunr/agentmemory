---
type: FileRead
title: Kilo usage script: balance parsing and status writing
description: Read lines 221 onward of /Users/davec/.hermes/scripts/kilo_usage.py
resource: agentmemory://observation/obs_mtyerp8a_9609d0c16576
tags: ["Kilo Code API usage", "JSON cache with TTL", "atomic file write via os.replace", "urllib request with Bearer auth", "fileread"]
timestamp: 2026-09-12T13:15:54.864198+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

The read exposed the backend logic of a Kilo usage tracking script, covering API calls, response parsing, caching, and atomic status output. This is relevant for understanding how balance and pass usage are computed and persisted. It also shows fallback behavior when session identity is unavailable.

## Facts
- fetch_kilo_usage builds a URL-encoded query with batch=1 and JSON input, sends a Bearer Authorization header using KILOCODE_API_KEY, and reads the API with a 12-second timeout.
- parse_kilo_balance extracts balance_usd from data[0]["result"]["data"]["totalBalance_mUsd"] divided by 1_000_000, and pass_used/pass_total from data[1]["result"]["data"]["subscription"] using currentPeriodUsageUsd, currentPeriodBaseCreditsUsd, and currentPeriodBonusCreditsUsd; all failures are swallowed with pass.
- get_cached_balance reuses BALANCE_CACHE when older than API_TTL, otherwise fetches fresh data, stores fetched_at as a timestamp, and writes the cache; missing KILOCODE_API_KEY or errors are recorded in the cached dict as an error field.
- format_balance returns "balance unavailable" when balance_usd is None, otherwise a dollar amount left plus an optional Pass used/total string.
- write_status atomically writes STATUS_JSON via a .tmp file and os.replace, then writes STATUS_TXT with the display text, returning False and printing to stderr on failure.
- main resolves the active session id and session model/provider, then falls back to `hermes config get model.default` and `hermes config get model.provider` with an 8-second timeout when no usable model is found.

## Concepts
- Kilo Code API usage
- JSON cache with TTL
- atomic file write via os.replace
- urllib request with Bearer auth

## Files
- `/Users/davec/.hermes/scripts/kilo_usage.py`

_Importance: 4 · Confidence: 1_
