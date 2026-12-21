---
type: CommandRun
title: Verified agentmemory MCP server connectivity via hermes CLI
description: Post-tool check of local MCP servers and agentmemory REST API
resource: agentmemory://observation/obs_mt4dtn4y_8ccd869084a3
tags: ["MCP server", "hermes CLI", "agentmemory", "REST API health check", "commandrun"]
timestamp: 2026-08-22T12:56:20.575401+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 4
confidence: 1
---
# Summary

Ran terminal commands to verify agentmemory MCP connection by checking dist directory logs, testing REST API endpoint, and querying hermes MCP server list. The hermes CLI confirms agentmemory is enabled, though the REST API did not respond within the timeout window.

## Facts
- agentmemory dist directory exists at /Users/davec/MCP_Local/agentmemory/dist/ with .env.example present
- REST API curl to http://localhost:3111/agentmemory/session/list returned no output within 5 second timeout
- hermes mcp list shows agentmemory as enabled with local transport path
- hermes mcp list shows 22 MCP servers; all enabled except ollama-router which is disabled

## Concepts
- MCP server
- hermes CLI
- agentmemory
- REST API health check

## Files
- `/Users/davec/MCP_Local/agentmemory/dist/`

_Importance: 4 · Confidence: 1_
