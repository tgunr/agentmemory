---
type: Search
title: Search for Kanban claim timeout constants
description: Searching kanban_db.py for TTL and heartbeat staleness settings
resource: agentmemory://observation/obs_muqjgttv_38b1a41dd3d7
tags: ["TTL (Time To Live)", "heartbeat mechanism", "task claiming logic", "search"]
timestamp: 2026-10-02T05:44:58.624824+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 4
confidence: 0.9
---
# Summary

The search identified the specific constant values used for claim lifetimes and heartbeat staleness in the Kanban database implementation. This is necessary for understanding task ownership and expiration logic.

## Facts
- DEFAULT_CLAIM_TTL_SECONDS is set to 15 * 60 (900 seconds)
- DEFAULT_CLAIM_HEARTBEAT_MAX_STALE_SECONDS is set to 60 * 60 (3600 seconds)

## Concepts
- TTL (Time To Live)
- heartbeat mechanism
- task claiming logic

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`

_Importance: 4 · Confidence: 0.9_
