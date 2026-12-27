---
type: Error
title: events_fetch blocked by wrong parameter names
description: mcp__iMCP__events_fetch called with startDate/endDate instead of start/end
resource: agentmemory://observation/obs_my0ql3mh_2cea02a99088
tags: ["calendar event fetch", "parameter naming mismatch", "iMCP events API", "error"]
timestamp: 2026-12-23T23:01:04.025623+00:00
source: agentmemory
session_id: local-94016ad2e558b6df990873c5b01a9ad2471c104e104742ee55a48bde76576aa0
importance: 4
confidence: 1
---
# Summary

A scheduled calendar fetch failed validation because the caller used startDate/endDate instead of the schema's start/end parameter names. The tool was blocked and never executed, so no events were retrieved for the requested December 24-25, 2026 window.

## Facts
- Tool mcp__iMCP__events_fetch was not invoked due to argument validation failure
- Unsupported properties passed: 'startDate' and 'endDate'
- Correct schema parameters are 'start' and 'end' (date-time format)
- Attempted range: 2026-12-24T00:00:00-06:00 to 2026-12-25T00:00:00-06:00
- Task context: cron:579965e2d62f:0f08f76d709f4e13ad1839dcec4b4bd1

## Concepts
- calendar event fetch
- parameter naming mismatch
- iMCP events API

_Importance: 4 · Confidence: 1_
