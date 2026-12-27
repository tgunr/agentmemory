---
type: CommandRun
title: Compared MCP server enabled states between current and backup config
description: ~/.hermes config diff for mcp_servers enabled flags
resource: agentmemory://observation/obs_mxz2l5ol_15cc5b146598
tags: ["MCP server configuration", "YAML config diff", "commandrun"]
timestamp: 2026-12-22T19:01:29.733487+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 2
confidence: 1
---
# Summary

A Python script using PyYAML compared the enabled flags of all MCP servers in the current config against a dated backup. No differences were found across 19 servers, confirming the MCP server enablement configuration is unchanged since the backup snapshot.

## Facts
- Compared ~/.hermes/config.yaml against ~/.hermes/config.yaml.bak-20261221T214124Z
- No MCP server enabled states changed between the two configs
- 19 servers checked: agentmemory, apple-mcp, basic-memory, browser-tools, canva, cloudflare, comfyui, docmost, hugging_face, iMCP, paypal, puppeteer, redmine, robinhood, stripe, zen, NextCloud, BTT, ollama-router
- All servers reported unchanged in enabled status

## Concepts
- MCP server configuration
- YAML config diff

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/config.yaml.bak-20261221T214124Z`

_Importance: 2 · Confidence: 1_
