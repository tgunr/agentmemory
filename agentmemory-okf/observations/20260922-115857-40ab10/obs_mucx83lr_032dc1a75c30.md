---
type: CommandRun
title: Extracted config slices from multiple Hermes profiles
description: Ran awk lines 740-910 across ai, cc, ollama, ranch, shop, systems config.yaml files
resource: agentmemory://observation/obs_mucx83lr_032dc1a75c30
tags: ["Hermes agent profile configuration", "MCP servers", "YAML config inspection", "commandrun"]
timestamp: 2026-09-22T17:01:19.544820+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 5
confidence: 1
---
# Summary

Inspected gateway/telegram configuration sections across six Hermes agent profiles to compare settings. The cc profile yielded the most complete visibility, revealing MCP server configurations, security toggles, and plugin toolsets. The ai profile had no content in that line range, and output truncation prevented seeing ollama, ranch, shop, and systems details.

## Facts
- Command looped over profiles: ai, cc, ollama, ranch, shop, systems reading $HOME/.hermes/profiles/$p/config.yaml
- ai profile slice (lines 740-910) was empty
- cc profile contains MCP servers: agentmemory, desktop-commander, git, basic-memory, context7, brave-search, apple-mcp
- cc security config: allow_private_urls=true, redact_secrets=false, tirith_enabled=true, tirith_fail_open=true
- cc _config_version: 45, group_sessions_per_user: true
- cc known_plugin_toolsets: cli=[spotify], telegram=[spotify]
- cc agentmemory MCP command: /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs with AGENTMEMORY_URL=http://localhost:3111
- cc git MCP command: uvx with mcp==1.2.0 and mcp-server-git==0.5.0
- ollama profile output was truncated; ranch, shop, systems outputs not visible in truncated output

## Concepts
- Hermes agent profile configuration
- MCP servers
- YAML config inspection

## Files
- `$HOME/.hermes/profiles/ai/config.yaml`
- `$HOME/.hermes/profiles/cc/config.yaml`
- `$HOME/.hermes/profiles/ollama/config.yaml`
- `$HOME/.hermes/profiles/ranch/config.yaml`
- `$HOME/.hermes/profiles/shop/config.yaml`
- `$HOME/.hermes/profiles/systems/config.yaml`

_Importance: 5 · Confidence: 1_
