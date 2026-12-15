---
type: FileRead
title: Read kilo_usage.py script
description: Inspecting the usage meter collector implementation
resource: agentmemory://observation/obs_munyi8na_8962470b3a4a
tags: ["usage meter", "session management", "API caching", "provider mapping", "trpc API", "fileread"]
timestamp: 2026-09-30T10:22:40.195531+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 4
confidence: 1
---
# Summary

The user examined the first 80 lines of the kilo_usage.py script. This script acts as a bridge between the Hermes runtime and a desktop menu bar application, handling session detection and credit/token usage monitoring.

## Facts
- Script determines active Hermes session via ~/.hermes/runtime/active_sessions.json or state.db
- Provides billing/credit info for 'kilocode' provider via Kilo trpc API
- Writes usage status to kilo_usage_status.json and kilo_usage_status.txt for a Swift menu bar app
- Uses a 300s cache (API_TTL) for balance fetches to reduce API load
- Maps various billing_providers (kilocode, nous, openrouter, etc.) to human-readable labels

## Concepts
- usage meter
- session management
- API caching
- provider mapping
- trpc API

## Files
- `~/.hermes/scripts/kilo_usage.py`

_Importance: 4 · Confidence: 1_
