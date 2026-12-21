---
type: CommandRun
title: Inspected agentmemory dist for project routes and auth headers
description: Terminal grep in /Users/davec/MCP_Local/agentmemory
resource: agentmemory://observation/obs_mtaj7jbe_9bc3354e2124
tags: ["agentmemory MCP server", "route discovery", "API authentication", "Authorization Bearer header", "x-api-key", "compiled JavaScript dist build", "commandrun"]
timestamp: 2026-08-26T20:13:43.942704+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 4
confidence: 1
---
# Summary

A terminal command searched the compiled agentmemory server output for project-related route paths and how the server validates authorization headers. It found no project route matches but confirmed multiple API authentication header references and a secret-related symbol in dist/index.mjs. This helps clarify whether project routing is handled elsewhere and which auth mechanisms are compiled into the server.

## Facts
- The grep for dist routes matching /agentmemory/ paths containing project returned no matches.
- dist/index.mjs contains x-api-key at line 423 and Authorization/Bearer references at lines 516, 662, 887, 971, 1006, 1043, 3058, 10399, and 10413.
- AGENTMEMORY_SECRET appears in dist/index.mjs at line 10350.
- The command exited with code 0.

## Concepts
- agentmemory MCP server
- route discovery
- API authentication
- Authorization Bearer header
- x-api-key
- compiled JavaScript dist build

## Files
- `/Users/davec/MCP_Local/agentmemory/dist/index.mjs`

_Importance: 4 · Confidence: 1_
