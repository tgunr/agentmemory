---
type: Search
title: Search for set_model_override definition
description: Searching codebase for model override implementation
resource: agentmemory://observation/obs_mupvyctt_c1d9bc1af6ca
tags: ["model override", "session management", "data persistence", "concurrency locking", "search"]
timestamp: 2026-10-01T18:46:45.614140+00:00
source: agentmemory
session_id: 20261001_120542_df63e6
importance: 5
confidence: 1
---
# Summary

The user searched for the definition of 'set_model_override'. The search revealed a primary implementation in gateway/session.py that manages session-specific model configuration overrides.

## Facts
- Found 74 matches for 'def set_model_override'
- Implementation located in /Users/davec/.hermes/hermes-agent/gateway/session.py
- set_model_override persists or clears a /model override for a session key
- The method uses sanitize_model_override and ensures persistence before publishing via _snapshot_routing_locked

## Concepts
- model override
- session management
- data persistence
- concurrency locking

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/session.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`

_Importance: 5 · Confidence: 1_
