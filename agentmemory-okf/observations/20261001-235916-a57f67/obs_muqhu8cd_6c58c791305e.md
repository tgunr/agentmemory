---
type: CommandRun
title: Hermes MCP server list inspection
description: Checked hermes config and MCP server status
resource: agentmemory://observation/obs_muqhu8cd_6c58c791305e
tags: ["MCP server management", "hermes CLI configuration", "commandrun"]
timestamp: 2026-10-02T04:59:24.730938+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 2
confidence: 1
---
# Summary

Inspected the hermes CLI configuration and MCP server registry. The config get command requires a specific key and returned only usage info. The MCP list shows a mix of enabled/disabled servers across local and remote transports. This is a routine environment inspection with no changes made.

## Facts
- hermes config get requires a key argument; no value retrieved
- 26 MCP servers configured: 16 enabled, 10 disabled
- Enabled servers include Homebrew, agentmemory, apple-mcp, brave-search, browser-tools, cloudflare, context7, desktop-commander, docmost, git, iMCP, macos-community, redmine, sequential-thinking
- Disabled servers include atlassian, basic-memory, canva, comfyui, hugging_face, ollama-router, paypal, puppeteer, robinhood, stripe, zen
- desktop-commander has -12 excluded tools but remains enabled

## Concepts
- MCP server management
- hermes CLI configuration

_Importance: 2 · Confidence: 1_
