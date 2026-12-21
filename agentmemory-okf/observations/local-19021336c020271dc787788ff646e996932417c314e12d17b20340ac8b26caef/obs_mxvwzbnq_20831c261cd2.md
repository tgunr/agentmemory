---
type: CommandRun
title: manage_connections status shows 6 MCP servers connected
description: post_tool_call hook output for task cron:a9b330e497a5:e9d889696f2449c98136b91d3167ce04
resource: agentmemory://observation/obs_mxvwzbnq_20831c261cd2
tags: ["MCP server management", "Connection status monitoring", "manage_connections tool", "commandrun"]
timestamp: 2026-12-20T14:01:14.438831+00:00
source: agentmemory
session_id: local-19021336c020271dc787788ff646e996932417c314e12d17b20340ac8b26caef
importance: 4
confidence: 1
---
# Summary

The manage_connections tool returned a successful status check for all MCP server connections. Six servers are currently connected, with cloudflare dominating tool count at 3084 over HTTP, while the remaining five run over stdio with between 6 and 90 tools each. No custom connectors are configured.

## Facts
- Tool manage_connections executed with action "status" and state "connected"; duration 2913 ms, status ok, no error
- Six MCP servers are connected: agentmemory (stdio, 54 tools), cloudflare (http, 3084 tools), docmost (stdio, 11 tools), redmine (stdio, 90 tools), zen (stdio, 20 tools), ollama-router (stdio, 6 tools)
- Connectors list is empty; hint explains connected=false means CONNECTION_REQUIRED and retired accounts are kept for record
- Cloudflare is the only server using http transport; all others use stdio

## Concepts
- MCP server management
- Connection status monitoring
- manage_connections tool

_Importance: 4 · Confidence: 1_
