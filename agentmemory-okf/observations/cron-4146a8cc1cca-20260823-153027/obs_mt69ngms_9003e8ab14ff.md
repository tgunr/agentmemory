---
type: Error
title: Apple MCP mail unread fetch failed — server unreachable
description: mail unread operation blocked after 4 consecutive MCP failures
resource: agentmemory://observation/obs_mt69ngms_9003e8ab14ff
tags: ["MCP server failure", "apple-mcp", "retry backoff / cooldown", "tool unavailability", "error"]
timestamp: 2026-08-23T20:35:06.095401+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260823_153027
importance: 3
confidence: 1
---
# Summary

The agent attempted to list unread mail via the apple-mcp mail tool, but the MCP server had already failed 4 consecutive times and is now in a cooldown window (~59s) before auto-retry. Retrying immediately will fail, so the agent should pause mail-dependent work, use alternative approaches, or prompt the user to verify the apple-mcp server is running.

## Facts
- Called mcp__apple_mcp__mail with operation "unread" and limit 50
- Error: MCP server 'apple-mcp' is unreachable after 4 consecutive failures
- Auto-retry available in ~59 seconds; instruction explicitly says do NOT retry this tool yet
- Recommended alternatives: use other approaches or ask user to check the MCP server

## Concepts
- MCP server failure
- apple-mcp
- retry backoff / cooldown
- tool unavailability

_Importance: 3 · Confidence: 1_
