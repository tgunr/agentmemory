---
type: discovery
title: Discovered Apple/iMCP calendar MCP tool capabilities
description: tool_describe returned schemas for three calendar tools
resource: agentmemory://observation/obs_mxzb4bmd_e4f8184b9c0b
tags: ["MCP", "calendar integration", "tool_describe", "Apple Calendar", "discovery"]
timestamp: 2026-12-22T23:00:20.821606+00:00
source: agentmemory
session_id: local-161f3eeec8fd30976d7191a296fef301eff105d9a508c1b2d50e9fc27c595b4e
importance: 4
confidence: 1
---
# Summary

A post_tool_call hook captured the output of tool_describe, revealing the schemas and descriptions of three MCP calendar integration tools. This discovery enables the agent to understand how to search, create, list, and filter calendar events across Apple Calendar and iMCP calendars.

## Facts
- tool_describe called for mcp__apple_mcp__calendar, mcp__iMCP__calendars_list, and mcp__iMCP__events_fetch
- mcp__apple_mcp__calendar supports search, open, list, and create operations for Apple Calendar events
- mcp__iMCP__calendars_list lists available calendars with no required parameters
- mcp__iMCP__events_fetch fetches events with filters for availability, calendars, date range, alarms, recurrence, query, and status
- Task ID: cron:579965e2d62f:161981bed19c46688348eaa6245473d1; Tool call ID: call_25b694300268; Duration: 31ms; Status: ok

## Concepts
- MCP
- calendar integration
- tool_describe
- Apple Calendar

_Importance: 4 · Confidence: 1_
