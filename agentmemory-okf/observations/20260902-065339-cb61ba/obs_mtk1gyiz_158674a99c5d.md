---
type: CommandRun
title: Query session counts in Hermes SQLite databases
description: Checking for existing 'grok' source sessions
resource: agentmemory://observation/obs_mtk1gyiz_158674a99c5d
tags: ["SQLite", "database query", "session management", "commandrun"]
timestamp: 2026-09-02T11:54:52.231993+00:00
source: agentmemory
session_id: 20260902_065339_cb61ba
importance: 2
confidence: 1
---
# Summary

The command checked two different Hermes state databases to see if any sessions originated from 'grok'. No such sessions were found in either the global or personal profile databases.

## Facts
- Queried ~/.hermes/state.db for sessions where source='grok'
- Queried ~/.hermes/profiles/personal/state.db for sessions where source='grok'
- Both queries returned a count of 0

## Concepts
- SQLite
- database query
- session management

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/personal/state.db`

_Importance: 2 · Confidence: 1_
