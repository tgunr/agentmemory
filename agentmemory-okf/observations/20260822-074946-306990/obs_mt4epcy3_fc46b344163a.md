---
type: CommandRun
title: Verify Hermes MCP basic-memory status
description: Testing connectivity and tool discovery for the basic-memory MCP
resource: agentmemory://observation/obs_mt4epcy3_fc46b344163a
tags: ["MCP (Model Context Protocol)", "stdio transport", "memory management tools", "basic-memory", "commandrun"]
timestamp: 2026-08-22T13:21:00.360130+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 5
confidence: 1
---
# Summary

The user ran a diagnostic test on the Hermes MCP 'basic-memory' server. The test confirmed the server is reachable via stdio and exposes 23 tools including note management, project control, and workspace listing.

## Facts
- Transport method: stdio
- Executable path: /Users/davec/.local/bin/basic-memory
- Status: Connected successfully in 1715ms
- Tools discovered: 23 tools available

## Concepts
- MCP (Model Context Protocol)
- stdio transport
- memory management tools
- basic-memory

## Files
- `/Users/davec/.local/bin/basic-memory`

_Importance: 5 · Confidence: 1_
