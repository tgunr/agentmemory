---
type: discovery
title: Described two macOS MCP server tools
description: Retrieved schemas for systemInfo and sendNotification MCP tools
resource: agentmemory://observation/obs_muazs7bu_9457349e671a
tags: ["MCP tools", "tool schema introspection", "macOS system information", "macOS native notifications", "JSON Schema parameter validation", "discovery"]
timestamp: 2026-09-21T08:37:24.373770+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260921_031731
importance: 3
confidence: 1
---
# Summary

The agent inspected the parameter schemas for two macOS community MCP server tools before use, confirming that systemInfo requires a category choice and sendNotification requires title and message with an optional sound flag. This discovery step matters so that subsequent calls pass correctly shaped arguments and avoid validation errors.

## Facts
- mcp__macos_community__systemInfo: retrieves macOS system information via system commands; required parameter "category" with enum values cpu, memory, disk, network, all; additionalProperties false
- mcp__macos_community__sendNotification: sends a native macOS notification; required parameters "title" and "message" (strings), optional "sound" boolean defaulting to true; additionalProperties false
- Both tool schemas use JSON Schema draft-07
- Tool names are prefixed mcp__macos_community__ indicating tools from a macOS MCP server

## Concepts
- MCP tools
- tool schema introspection
- macOS system information
- macOS native notifications
- JSON Schema parameter validation

_Importance: 3 · Confidence: 1_
