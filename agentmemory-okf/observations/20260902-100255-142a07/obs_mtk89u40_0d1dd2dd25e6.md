---
type: Error
title: Tool Call Error: Non-deferrable tool
description: Attempted to use tool_call on mcp__apple_mcp__mail
resource: agentmemory://observation/obs_mtk89u40_0d1dd2dd25e6
tags: ["tool invocation error", "deferrable tool", "MCP (Model Context Protocol)", "error"]
timestamp: 2026-09-02T15:05:17.225666+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 3
confidence: 1
---
# Summary

The agent attempted to invoke the mail search tool using a tool_call wrapper, but the tool is not compatible with deferrable execution. It must be called directly as per the system error message.

## Facts
- Tool name: mcp__apple_mcp__mail
- Operation: search
- Search term: Anker Make
- Error message: 'mcp__apple_mcp__mail' is not a deferrable tool

## Concepts
- tool invocation error
- deferrable tool
- MCP (Model Context Protocol)

_Importance: 3 · Confidence: 1_
