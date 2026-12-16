---
type: CommandRun
title: List agentmemory processes
description: Checking running instances of agentmemory
resource: agentmemory://observation/obs_mv7tr0q8_914f7cef687a
tags: ["process management", "MCP server", "node.js runtime", "commandrun"]
timestamp: 2026-10-14T08:04:55.270288+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20261014_030039
importance: 3
confidence: 1
---
# Summary

The user ran a ps command to identify all active agentmemory related processes. The output shows several standalone mjs instances and multiple MCP server binaries running concurrently.

## Facts
- Multiple node processes running agentmemory/dist/standalone.mjs are active
- Several agentmemory-mcp instances are running from /opt/homebrew/bin/
- Process IDs include 95982, 90801, 88194, 88147, 88134, 66985, 59636, 14181, 4127, 1555

## Concepts
- process management
- MCP server
- node.js runtime

## Files
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`
- `/opt/homebrew/bin/agentmemory-mcp`

_Importance: 3 · Confidence: 1_
