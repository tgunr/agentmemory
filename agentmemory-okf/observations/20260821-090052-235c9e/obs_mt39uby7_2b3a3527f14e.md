---
type: Search
title: Found command dispatch patterns in run.py
description: grep for command.dispatch and _substitute_quick in Hermes gateway run.py
resource: agentmemory://observation/obs_mt39uby7_2b3a3527f14e
tags: ["command dispatch", "slash command", "plugin command dispatch", "Hermes agent gateway", "search"]
timestamp: 2026-08-21T18:17:08.092155+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

Searched the Hermes agent gateway run.py for command dispatch and quick substitution references. Found three relevant locations: a Guard 2 mid-run slash command dispatch at line 16171, a fall-through to normal command dispatch at line 17772, and a plugin command dispatch failure warning at line 17793. This indicates layered command handling with guards and plugin dispatch logic.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/gateway/run.py for "command.dispatch|_substitute_quick"
- Line 16171: Mid-run (busy-session) slash command dispatch — "Guard 2"
- Line 17772: Fall through to normal command dispatch below
- Line 17793: logger.warning("Plugin command dispatch failed: %s", e)
- Exit code 0, 3 matches found

## Concepts
- command dispatch
- slash command
- plugin command dispatch
- Hermes agent gateway

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 5 · Confidence: 1_
