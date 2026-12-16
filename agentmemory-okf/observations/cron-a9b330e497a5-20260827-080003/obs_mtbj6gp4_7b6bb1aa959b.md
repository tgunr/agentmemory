---
type: Error
title: Calendar MCP tool call failed
description: Attempted to list calendar events for 2026-08-27
resource: agentmemory://observation/obs_mtbj6gp4_7b6bb1aa959b
tags: ["MCP subprocess error", "TimeoutError", "stdio communication failure", "error"]
timestamp: 2026-08-27T13:00:40.069718+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20260827_080003
importance: 5
confidence: 1
---
# Summary

An attempt to list calendar events for the specified date range failed because the apple-mcp subprocess crashed or exited. This prevented the retrieval of scheduled events.

## Facts
- Tool: mcp__apple_mcp__calendar
- Error: TimeoutError
- Root cause: MCP stdio subprocess for 'apple-mcp' exited unexpectedly

## Concepts
- MCP subprocess error
- TimeoutError
- stdio communication failure

_Importance: 5 · Confidence: 1_
