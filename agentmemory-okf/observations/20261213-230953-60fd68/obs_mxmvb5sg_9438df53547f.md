---
type: CommandRun
title: Identify colliding SQLite session IDs
description: Debugging duplicate project entries across Hermes profiles
resource: agentmemory://observation/obs_mxmvb5sg_9438df53547f
tags: ["SQLite database collision", "ID duplication", "Hermes state management", "database attachment", "commandrun"]
timestamp: 2026-12-14T06:04:31.888517+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 7
confidence: 1
---
# Summary

A shell command was executed to compare session databases between a specific profile and the global state. This identified a specific session ID that exists in both databases, causing duplicate project entries.

## Facts
- The colliding ID is 20260730_052105_b2cb06
- The session title is "Investigate duplicate UV and uv projects"
- Collision detected between $HOME/.hermes/profiles/cc/state.db and $HOME/.hermes/state.db
- The colliding session has a message_count of 137

## Concepts
- SQLite database collision
- ID duplication
- Hermes state management
- database attachment

## Files
- `$HOME/.hermes/profiles/cc/state.db`
- `$HOME/.hermes/state.db`

_Importance: 7 · Confidence: 1_
