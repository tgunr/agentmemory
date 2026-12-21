---
type: CommandRun
title: Checked enabled vs disabled MCP servers
description: Ran Python script against ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mtf3cls5_1d2248d0e772
tags: ["MCP servers", "YAML configuration", "server enablement", "commandrun"]
timestamp: 2026-08-30T00:48:37.441002+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

A Python snippet read ~/.hermes/config.yaml and listed MCP servers under mcp_servers, separating those with enabled:true from those without. Only context7 is enabled; all other 23 servers are disabled, including commonly used ones like git, stripe, paypal, and brave-search.

## Facts
- Config file: ~/.hermes/config.yaml
- Enabled servers (1): ['context7']
- Disabled servers (23): ['agentmemory', 'comfyui', 'desktop-commander', 'git', 'basic-memory', 'brave-search', 'apple-mcp', 'macos-community', 'browser-tools', 'iMCP', 'sequential-thinking', 'puppeteer', 'atlassian', 'redmine', 'docmost', 'zen', 'ollama-router', 'cloudflare', 'hugging_face', 'paypal', 'stripe', 'Homebrew', 'canva']
- Exit code: 0, no errors

## Concepts
- MCP servers
- YAML configuration
- server enablement

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
