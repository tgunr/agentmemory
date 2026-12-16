---
type: FileRead
title: Read kilo_usage.py script
description: Exploring Hermes usage meter logic
resource: agentmemory://observation/obs_mxop5t9a_6c3f505b077b
tags: ["usage meter", "tRPC API", "session awareness", "billing provider", "token counting", "fileread"]
timestamp: 2026-12-15T12:47:57.022553+00:00
source: agentmemory
session_id: local-758513eebacecc0459f9c34bcc3d74b77de0fe74a660c6d621e4c22c96bea0d5
importance: 3
confidence: 1
---
# Summary

The user read the source code of kilo_usage.py to understand how Hermes tracks and displays usage/billing status for different providers. This script acts as a bridge between Hermes's backend state and a standalone macOS menu bar application.

## Facts
- The script kilo_usage.py is a usage meter collector that is per-session aware.
- It determines the active Hermes session via ~/.hermes/runtime/active_sessions.json or state.db.
- For Kilo (kilocode) providers, it fetches live credit/pass balances via Kilo's tRPC API.
- For free models, it tracks token in/out counts.
- It writes status to kilo_usage_status.json and kilo_usage_status.txt for a Swift menu bar app.
- API results are cached for 300 seconds (API_TTL).

## Concepts
- usage meter
- tRPC API
- session awareness
- billing provider
- token counting

## Files
- `/Users/davec/.hermes/scripts/kilo_usage.py`

_Importance: 3 · Confidence: 1_
