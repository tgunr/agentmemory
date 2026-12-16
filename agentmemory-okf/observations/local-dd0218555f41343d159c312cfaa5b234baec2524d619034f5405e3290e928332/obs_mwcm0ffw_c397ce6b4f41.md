---
type: discovery
title: Inspect Hermes MCP Configuration
description: Exploring ~/.hermes/config.yaml and MCP server setups
resource: agentmemory://observation/obs_mwcm0ffw_c397ce6b4f41
tags: ["MCP (Model Context Protocol)", "server configuration", "environment variables", "discovery"]
timestamp: 2026-11-11T21:06:50.537158+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

The command inspected the Hermes MCP configuration to identify active and available Model Context Protocol servers. It revealed that 'agentmemory' is the primary active server, while others like Atlassian and Apple-MCP are configured but disabled.

## Facts
- mcp_discovery_timeout is set to 60
- agentmemory server is enabled, running via /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs
- agentmemory uses AGENTMEMORY_URL: http://localhost:3111
- apple-mcp (bunx) and atlassian (uvx) MCP servers are currently disabled
- Multiple .json configuration files exist in ~/.hermes/ (NextCloud, canva, cloudflare, linear, robinhood, stripe)

## Concepts
- MCP (Model Context Protocol)
- server configuration
- environment variables

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/NextCloud.json`
- `~/.hermes/canva.json`
- `~/.hermes/cloudflare.json`
- `~/.hermes/linear.json`
- `~/.hermes/robinhood.client.json`
- `~/.hermes/stripe.client.json`

_Importance: 5 · Confidence: 1_
