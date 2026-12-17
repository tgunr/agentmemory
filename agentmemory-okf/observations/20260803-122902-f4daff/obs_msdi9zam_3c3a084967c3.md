---
type: CommandRun
title: Query MCP Router database
description: Inspecting registered servers in mcprouter.db
resource: agentmemory://observation/obs_msdi9zam_3c3a084967c3
tags: ["SQLite", "MCP Router", "Server registration", "commandrun"]
timestamp: 2026-08-03T17:31:14.538630+00:00
source: agentmemory
session_id: 20260803_122902_f4daff
importance: 5
confidence: 0.9
---
# Summary

The user executed a SQL query against the MCP Router SQLite database to list server names and bearer tokens. This identifies the currently configured MCP servers available to the system.

## Facts
- Database location: ~/Library/Application Support/MCP Router/mcprouter.db
- Registered servers include: iMCP, desktop-commander, context7, browser-tools, and sequential-thinking

## Concepts
- SQLite
- MCP Router
- Server registration

## Files
- `~/Library/Application Support/MCP Router/mcprouter.db`

_Importance: 5 · Confidence: 0.9_
