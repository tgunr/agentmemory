---
type: CommandRun
title: MCP iMCP calendar events fetch returned US holidays
description: Cron task fetched Christmas Eve and Christmas Day 2026 events
resource: agentmemory://observation/obs_mxzb4hjs_7ca157743053
tags: ["MCP tool calls", "calendar events fetch", "iMCP", "commandrun"]
timestamp: 2026-12-22T23:00:28.504263+00:00
source: agentmemory
session_id: local-161f3eeec8fd30976d7191a296fef301eff105d9a508c1b2d50e9fc27c595b4e
importance: 2
confidence: 1
---
# Summary

The MCP iMCP events_fetch tool successfully retrieved calendar events from the "Holidays in United States" calendar for December 22-25, 2026. It returned two all-day events: Christmas Eve on Dec 24 and Christmas Day on Dec 25, both with timezone offset -06:00. The call completed in 50ms with no errors as part of a cron-triggered task.

## Facts
- Tool: mcp__iMCP__events_fetch, status: ok, duration: 50ms
- Date range queried: 2026-12-22T00:00:00 to 2026-12-25T23:59:59
- Returned events: Christmas Eve (2026-12-24) and Christmas Day (2026-12-25)
- Calendar source: "Holidays in United States", timezone offset -06:00
- Task ID: cron:579965e2d62f:161981bed19c46688348eaa6245473d1

## Concepts
- MCP tool calls
- calendar events fetch
- iMCP

_Importance: 2 · Confidence: 1_
