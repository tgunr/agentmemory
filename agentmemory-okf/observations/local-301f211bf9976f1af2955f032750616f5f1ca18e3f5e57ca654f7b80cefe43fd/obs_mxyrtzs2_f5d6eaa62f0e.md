---
type: discovery
title: Introspected iMCP calendar and reminder tool schemas
description: tool_describe returned parameter schemas for two MCP tools
resource: agentmemory://observation/obs_mxyrtzs2_f5d6eaa62f0e
tags: ["tool introspection", "MCP tool schema", "calendar API", "reminders API", "discovery"]
timestamp: 2026-12-22T14:00:26.210214+00:00
source: agentmemory
session_id: local-301f211bf9976f1af2955f032750616f5f1ca18e3f5e57ca654f7b80cefe43fd
importance: 2
confidence: 1
---
# Summary

The agent used tool_describe to introspect two iMCP MCP tools, retrieving their JSON input schemas. calendars_list requires no parameters and lists available calendars, while reminders_fetch supports flexible filtering by completion status, date range, list names, and text query. The call completed successfully in 2ms.

## Facts
- tool_describe call succeeded in 2ms with status ok and no errors
- mcp__iMCP__calendars_list lists available calendars and accepts no parameters
- mcp__iMCP__reminders_fetch fetches reminders with optional filters: completed (boolean), start/end (date-time), lists (string array), query (string)
- Task ID: cron:a9b330e497a5:4cf19a76c317435c8b99f6b4851fbc1c; tool_call_id: call_fb1ffb0aac9d4c4b8fdbb675b8680537

## Concepts
- tool introspection
- MCP tool schema
- calendar API
- reminders API

_Importance: 2 · Confidence: 1_
