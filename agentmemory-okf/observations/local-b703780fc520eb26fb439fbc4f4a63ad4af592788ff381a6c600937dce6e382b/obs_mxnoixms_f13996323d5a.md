---
type: Error
title: Tool invocation error: invalid tool name
description: Attempted to use 'personal-assistant:pa-setup' via tool_call
resource: agentmemory://observation/obs_mxnoixms_f13996323d5a
tags: ["MCP tool naming convention", "tool_search", "deferred tools", "error"]
timestamp: 2026-12-14T19:42:23.428046+00:00
source: agentmemory
session_id: local-b703780fc520eb26fb439fbc4f4a63ad4af592788ff381a6c600937dce6e382b
importance: 5
confidence: 1
---
# Summary

The agent attempted to invoke a tool using a shorthand name that does not match the required MCP naming pattern. This resulted in a tool invocation error, necessitating a tool search to find the correct name.

## Facts
- 'personal-assistant:pa-setup' is not a recognized tool name in the current environment
- Deferred tools must follow the mcp__<server>__<tool> naming convention
- The error suggests using tool_search to identify the correct tool identifier

## Concepts
- MCP tool naming convention
- tool_search
- deferred tools

## Files
- `references/manual-template.md`

_Importance: 5 · Confidence: 1_
