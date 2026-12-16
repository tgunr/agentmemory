---
type: Error
title: Reminders MCP List Operation Timeout
description: Attempt to list reminders via apple_mcp failed
resource: agentmemory://observation/obs_mummlpx7_e93dd5bcf6e6
tags: ["MCP timeout", "tool error handling", "error"]
timestamp: 2026-09-29T12:01:40.979964+00:00
source: agentmemory
session_id: cron_d83aeb5238b5_20260929_065549
importance: 3
confidence: 1
---
# Summary

The attempt to list reminders using the apple_mcp tool failed due to a timeout after 300 seconds. This suggests either a large volume of data or a connectivity issue with the MCP server.

## Facts
- Operation: list
- Error: TimeoutError
- Timeout duration: 300.0s

## Concepts
- MCP timeout
- tool error handling

_Importance: 3 · Confidence: 1_
