---
type: CommandRun
title: Listed Hermes MCP servers via CLI
description: 19 configured MCP servers, 6 enabled
resource: agentmemory://observation/obs_mxz26ndh_92eb755ecd8e
tags: ["MCP server configuration", "Hermes CLI", "commandrun"]
timestamp: 2026-12-22T18:50:12.821378+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

The Hermes CLI returned the full configured MCP server inventory, showing six active servers and thirteen disabled ones. This provides a current snapshot of available tool integrations and their transports.

## Facts
- Command `hermes mcp list --json` completed successfully in 2253 ms with exit code 0.
- The JSON output was a list of 19 MCP server configurations.
- Enabled servers: agentmemory (stdio), cloudflare (http), docmost (stdio), redmine (stdio), zen (stdio), and ollama-router (stdio).
- Disabled servers: apple-mcp, basic-memory, browser-tools, canva, comfyui, hugging_face, iMCP, paypal, puppeteer, robinhood, stripe, NextCloud, and BTT.

## Concepts
- MCP server configuration
- Hermes CLI

_Importance: 4 · Confidence: 1_
