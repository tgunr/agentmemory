---
type: Error
title: Mail MCP unread-messages call timed out after 300s
description: mcp__apple_mcp__mail "unread" operation failed with TimeoutError
resource: agentmemory://observation/obs_mt6az6tx_6b59e97b481f
tags: ["MCP tool call", "TimeoutError", "Apple Mail MCP", "unread messages query", "tool timeout configuration", "error"]
timestamp: 2026-08-23T21:12:12.881158+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260823_160031
importance: 4
confidence: 1
---
# Summary

The Apple Mail MCP tool was invoked to list up to 30 unread messages, but the request hung and was aborted after the 300-second MCP timeout. This indicates the mail MCP server is unresponsive or extremely slow, so unread-mail queries cannot currently be relied on without a smaller limit or server/connection check.

## Facts
- Called mcp__apple_mcp__mail with operation="unread" and limit=30
- Returned error: MCP call failed: TimeoutError: MCP call timed out after 300.1s
- Configured timeout for the MCP call is 300.0s
- No message data was returned

## Concepts
- MCP tool call
- TimeoutError
- Apple Mail MCP
- unread messages query
- tool timeout configuration

_Importance: 4 · Confidence: 1_
