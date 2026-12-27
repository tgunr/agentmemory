---
type: Error
title: Apple Calendar tool call failed: missing required 'operation' argument
description: mcp__apple_mcp__calendar was blocked, not invoked
resource: agentmemory://observation/obs_my0qk4gl_71e43f3acf92
tags: ["MCP tool call", "missing required argument", "Apple Calendar", "error"]
timestamp: 2026-12-23T23:00:18.453069+00:00
source: agentmemory
session_id: local-94016ad2e558b6df990873c5b01a9ad2471c104e104742ee55a48bde76576aa0
importance: 2
confidence: 1
---
# Summary

A scheduled tool call attempted to invoke the Apple Calendar MCP tool without specifying an operation. The call was blocked before invocation because the required "operation" argument was absent. The caller needs to retry with a valid operation value and any operation-specific required fields.

## Facts
- Tool mcp__apple_mcp__calendar was called with empty arguments {}
- Required parameter "operation" (enum: search, open, list, create) was missing
- Tool was NOT invoked; status blocked with duration_ms 0
- task_id: cron:579965e2d62f:0f08f76d709f4e13ad1839dcec4b4bd1

## Concepts
- MCP tool call
- missing required argument
- Apple Calendar

_Importance: 2 · Confidence: 1_
