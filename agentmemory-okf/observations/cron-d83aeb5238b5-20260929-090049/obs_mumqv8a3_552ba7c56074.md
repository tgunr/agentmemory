---
type: Error
title: Failed tool call: mcp__iMCP__events_fetch
description: Argument validation error due to incorrect parameter names
resource: agentmemory://observation/obs_mumqv8a3_552ba7c56074
tags: ["API parameter validation", "calendar event fetching", "schema mismatch", "error"]
timestamp: 2026-09-29T14:01:03.141805+00:00
source: agentmemory
session_id: cron_d83aeb5238b5_20260929_090049
importance: 3
confidence: 1
---
# Summary

An attempt to fetch calendar events failed because the wrong parameter names were used. The agent must retry using 'start' and 'end' to align with the tool's parameter schema.

## Facts
- The tool 'mcp__iMCP__events_fetch' was called with 'from' and 'to' arguments.
- The schema requires 'start' instead of 'from' and 'end' instead of 'to'.
- The tool uses strict schema validation (additionalProperties: false).

## Concepts
- API parameter validation
- calendar event fetching
- schema mismatch

_Importance: 3 · Confidence: 1_
