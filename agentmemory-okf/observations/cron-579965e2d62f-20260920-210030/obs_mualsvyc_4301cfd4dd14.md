---
type: Error
title: Calendar MCP tool timeout
description: Attempted to list calendar events
resource: agentmemory://observation/obs_mualsvyc_4301cfd4dd14
tags: ["MCP timeout", "calendar integration", "Apple MCP", "error"]
timestamp: 2026-09-21T02:06:01.662861+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260920_210030
importance: 3
confidence: 1
---
# Summary

The attempt to list calendar events using the Apple MCP tool failed because the request timed out after the 300-second limit. This suggests a connectivity issue or a hang in the underlying MCP server process.

## Facts
- Tool: mcp__apple_mcp__calendar
- Operation: list (limit: 10)
- Error: TimeoutError after 300.1s

## Concepts
- MCP timeout
- calendar integration
- Apple MCP

_Importance: 3 · Confidence: 1_
