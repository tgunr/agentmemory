---
type: CommandRun
title: Checked MCP server enablement in config.yaml
description: 22 MCP servers configured; only sequential-thinking enabled
resource: agentmemory://observation/obs_mt2zny8u_76184e29e85b
tags: ["MCP servers", "YAML configuration", "server enablement", "commandrun"]
timestamp: 2026-08-21T13:32:14.234088+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 3
confidence: 1
---
# Summary

The command inspected the mcp_servers section of the Hermes configuration and reported enablement status. Only sequential-thinking is currently enabled, while 21 other configured MCP servers are disabled.

## Facts
- Config file: /Users/davec/.hermes/config.yaml
- Total MCP servers: 22
- Enabled servers (1): sequential-thinking
- Disabled servers (21): agentmemory, comfyui, desktop-commander, git, basic-memory, context7, brave-search, apple-mcp, macos-community, browser-tools, iMCP, puppeteer, atlassian, redmine, docmost, zen, ollama-router, cloudflare, hugging_face, paypal, stripe

## Concepts
- MCP servers
- YAML configuration
- server enablement

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
