---
type: Error
title: mcp__iMCP__events_fetch argument validation failure
description: Failed to fetch calendar events due to incorrect status parameter format
resource: agentmemory://observation/obs_muuls5r4_ff0dea3d4e63
tags: ["argument validation error", "enum mismatch", "calendar event filtering", "error"]
timestamp: 2026-10-05T02:00:51.229363+00:00
source: agentmemory
session_id: cron_579965e2d62f_20261004_210009
importance: 3
confidence: 1
---
# Summary

An attempt to fetch calendar events for 2026-10-05 failed because the 'status' argument was passed as a dictionary/list object instead of a single valid string enum. The tool schema requires a direct string value for filtering event status.

## Facts
- The tool expected 'status' to be a single string from the enum: ['none', 'tentative', 'confirmed', 'canceled']
- The input provided 'status' as an object: {'item': ['confirmed', 'tentative']}
- The tool was not invoked due to this schema mismatch

## Concepts
- argument validation error
- enum mismatch
- calendar event filtering

_Importance: 3 · Confidence: 1_
