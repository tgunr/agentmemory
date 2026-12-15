---
type: file_write
title: Create session transfer script
description: New utility to move sessions between Hermes profiles
resource: agentmemory://observation/obs_mtcmo5q6_9562a22b3e34
tags: ["session migration", "SQLite database manipulation", "profile management", "Hermes profiles", "file_write"]
timestamp: 2026-08-28T07:26:10.681338+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 6
confidence: 1
---
# Summary

Created a Python utility to transfer active or explicit sessions and their messages between different Hermes profiles. This allows for moving context between isolated profile environments.

## Facts
- Script is named transfer_session.py
- Uses SQLite to interact with Hermes state databases
- Supports transferring sessions using "this" keyword for the active session
- Targets databases located in ~/.hermes/profiles/<profile>/state.db or ~/.hermes/state.db

## Concepts
- session migration
- SQLite database manipulation
- profile management
- Hermes profiles

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/scripts/transfer_session.py`

_Importance: 6 · Confidence: 1_
