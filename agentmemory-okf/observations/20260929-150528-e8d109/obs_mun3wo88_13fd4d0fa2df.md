---
type: CommandRun
title: Check Hermes database file sizes
description: Python script inspected three ~/.hermes/ database paths
resource: agentmemory://observation/obs_mun3wo88_13fd4d0fa2df
tags: ["database file inspection", "Hermes state storage", "file system diagnostics", "commandrun"]
timestamp: 2026-09-29T20:06:05.469077+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

A Python script checked the existence and size of three Hermes database files under ~/.hermes/. The main state.db is approximately 730 MB, sessions.db is empty, and the nested sessions/state.db path is absent. This diagnostic helps assess Hermes state storage footprint.

## Facts
- /Users/davec/.hermes/state.db exists, size 765202432 bytes
- /Users/davec/.hermes/sessions.db exists, size 0 bytes
- /Users/davec/.hermes/sessions/state.db does not exist
- Execution succeeded with exit code 0 in 0.05 seconds

## Concepts
- database file inspection
- Hermes state storage
- file system diagnostics

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/sessions.db`
- `/Users/davec/.hermes/sessions/state.db`

_Importance: 3 · Confidence: 1_
