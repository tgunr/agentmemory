---
type: Error
title: Tool call failed: missing required argument
description: mcp__apple_mcp__mail requires 'operation' parameter
resource: agentmemory://observation/obs_mxoomssf_ae676e53b8ef
tags: ["parameter schema mismatch", "MCP tool usage", "email automation", "error"]
timestamp: 2026-12-15T12:33:09.951175+00:00
source: agentmemory
session_id: local-0223aaf40a834e700faad911d94e08dba5ad95c9ffaeb4c10171c8a9e07e0687
importance: 4
confidence: 1
---
# Summary

An attempt to list email accounts failed because the agent used an incorrect argument key ('action' instead of 'operation'). The tool schema requires 'operation' to define the specific task to be performed.

## Facts
- The tool 'mcp__apple_mcp__mail' was called with 'action': 'list_accounts' instead of the required 'operation' parameter.
- Valid operations for the tool are: 'unread', 'search', 'send', 'mailboxes', or 'accounts'.
- The tool invocation was blocked and not executed due to schema mismatch.

## Concepts
- parameter schema mismatch
- MCP tool usage
- email automation

_Importance: 4 · Confidence: 1_
