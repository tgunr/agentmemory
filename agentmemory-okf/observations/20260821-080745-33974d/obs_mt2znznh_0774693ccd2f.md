---
type: CommandRun
title: Re-enabled all MCP servers in Hermes config.yaml
description: Python/YAML script set enabled=true for every server in /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mt2znznh_0774693ccd2f
tags: ["MCP server configuration", "YAML config file editing", "Hermes MCP servers", "commandrun"]
timestamp: 2026-08-21T13:32:16.055424+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 5
confidence: 1
---
# Summary

A terminal command ran a Python snippet that loaded the Hermes MCP server configuration YAML, set every server's enabled flag to true, wrote it back, and verified the result. All 22 MCP servers are now enabled with none disabled. This restores full MCP server availability in the local Hermes configuration.

## Facts
- Command used Python with yaml.safe_load/dump to iterate over mcp_servers and set enabled=True for all entries
- Config file path: /Users/davec/.hermes/config.yaml
- Verification reported 22 enabled, 0 disabled (command comment mentioned 18, actual count was 22)
- Enabled servers: agentmemory, comfyui, desktop-commander, git, basic-memory, context7, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, puppeteer, atlassian, redmine, docmost, zen, ollama-router, cloudflare, hugging_face, paypal, stripe
- Exit code 0, no errors

## Concepts
- MCP server configuration
- YAML config file editing
- Hermes MCP servers

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
