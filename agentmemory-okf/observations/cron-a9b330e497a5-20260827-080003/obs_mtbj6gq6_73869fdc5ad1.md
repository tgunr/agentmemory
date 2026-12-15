---
type: Error
title: Mail MCP tool call failed
description: TimeoutError during unread mail retrieval
resource: agentmemory://observation/obs_mtbj6gq6_73869fdc5ad1
tags: ["MCP subprocess error", "stdio timeout", "apple-mcp", "error"]
timestamp: 2026-08-27T13:00:40.108200+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20260827_080003
importance: 3
confidence: 1
---
# Summary

An attempt to fetch unread emails via the Apple MCP tool failed because the underlying stdio subprocess exited unexpectedly. This resulted in a TimeoutError, preventing the tool from completing the requested operation.

## Facts
- Tool: mcp__apple_mcp__mail
- Operation: unread (limit 20)
- Error: MCP stdio subprocess for 'apple-mcp' exited

## Concepts
- MCP subprocess error
- stdio timeout
- apple-mcp

_Importance: 3 · Confidence: 1_
