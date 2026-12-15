---
type: Error
title: Tool call error: non-deferrable tool
description: Attempt to call mcp__apple_mcp__calendars_list via tool_call
resource: agentmemory://observation/obs_mu6ba0c1_f736586ece6f
tags: ["deferrable tools", "direct tool call", "Apple MCP", "error"]
timestamp: 2026-09-18T02:00:20.015326+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260917_210000
importance: 3
confidence: 0.9
---
# Summary

The system failed to execute a calendar list request because the tool was wrapped in a tool_call wrapper that is only intended for deferrable tasks. The agent must call the calendar tool directly to proceed.

## Facts
- The tool 'mcp__apple_mcp__calendars_list' is not a deferrable tool
- Error indicates the tool should be called directly if present in the model-facing tools list

## Concepts
- deferrable tools
- direct tool call
- Apple MCP

_Importance: 3 · Confidence: 0.9_
