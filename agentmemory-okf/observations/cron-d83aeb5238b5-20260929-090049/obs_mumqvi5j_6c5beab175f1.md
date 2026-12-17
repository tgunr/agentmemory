---
type: Error
title: Failed tool call: mcp__iMCP__reminders_fetch
description: Argument validation error due to unexpected 'status' property
resource: agentmemory://observation/obs_mumqvi5j_6c5beab175f1
tags: ["API argument validation", "parameter schema mismatch", "reminders management", "error"]
timestamp: 2026-09-29T14:01:15.937813+00:00
source: agentmemory
session_id: cron_d83aeb5238b5_20260929_090049
importance: 3
confidence: 1
---
# Summary

An attempt to fetch incomplete reminders from the "Hermes Unfinished" list failed because an invalid 'status' argument was passed. The tool expects the 'completed' parameter to be used for filtering finished vs unfinished tasks.

## Facts
- The tool 'mcp__iMCP__reminders_fetch' failed because 'status' is not a valid parameter.
- The schema requires 'completed' (boolean) instead of 'status' to filter reminders.
- Valid parameters include: lists, query, start, end, and completed.

## Concepts
- API argument validation
- parameter schema mismatch
- reminders management

_Importance: 3 · Confidence: 1_
