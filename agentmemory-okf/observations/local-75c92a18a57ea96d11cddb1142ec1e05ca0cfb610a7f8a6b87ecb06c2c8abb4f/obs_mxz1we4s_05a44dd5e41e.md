---
type: CommandRun
title: List MCP servers from Hermes config
description: Python script inspecting ~/.hermes/config.yaml mcp_servers
resource: agentmemory://observation/obs_mxz1we4s_05a44dd5e41e
tags: ["MCP server configuration", "YAML config parsing", "~/.hermes/config.yaml", "mcp_servers", "commandrun"]
timestamp: 2026-12-22T18:42:14.284641+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

A Python script parsed the Hermes MCP configuration file and enumerated 19 MCP servers with enabled status, transport type, and command/URL. Three servers are enabled, 13 disabled, and three have undefined enabled state. The command was flagged for script execution via heredoc but auto-approved by a previously saved user approval.

## Facts
- 19 MCP servers configured in root ~/.hermes/config.yaml
- Enabled servers: agentmemory, cloudflare, ollama-router
- Disabled servers: apple-mcp, basic-memory, browser-tools, canva, comfyui, hugging_face, iMCP, paypal, puppeteer, robinhood, stripe, NextCloud, BTT
- Undefined enabled state (enabled=None): docmost, redmine, zen
- Command exited 0 with no error; auto-approved via saved 'always' approval after heredoc flag

## Concepts
- MCP server configuration
- YAML config parsing
- ~/.hermes/config.yaml
- mcp_servers

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
