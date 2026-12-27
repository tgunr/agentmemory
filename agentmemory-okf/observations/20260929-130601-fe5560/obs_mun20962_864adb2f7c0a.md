---
type: Search
title: Inspect display_kind handling and _persist_session_row_for_submit
description: grep in session_workdir.py and methods_prompt.py
resource: agentmemory://observation/obs_mun20962_864adb2f7c0a
tags: ["display_kind", "session persistence", "submit user row", "search"]
timestamp: 2026-09-29T19:12:53.350259+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Inspected how display_kind is threaded into submit user rows and how session persistence handles the submit path. The persistence flow lazily writes the DB row on first user message, seeds branch data, then stores the message with optional display_kind, with structured error handling on storage failure. This confirms the submit path's storage contract for timeline markers carried as role=user.

## Facts
- session_workdir.py references display_kind in seed row fields and _write_submit_user_row/_persist_submit_user_row helpers around lines 423-494
- _persist_session_row_for_submit defined in methods_prompt.py at line 447
- It ensures the DB row, persists branch seed, then persists the submit user row with optional display_kind
- On failure it releases the session slot and returns an error object

## Concepts
- display_kind
- session persistence
- submit user row

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 4 · Confidence: 1_
