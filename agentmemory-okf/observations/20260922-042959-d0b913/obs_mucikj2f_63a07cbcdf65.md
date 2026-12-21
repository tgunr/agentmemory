---
type: CommandRun
title: Inspect OpenWarp agent settings configuration
description: grep output from /Users/davec/.openwarp/settings.toml
resource: agentmemory://observation/obs_mucikj2f_63a07cbcdf65
tags: ["OpenWarp settings", "TOML configuration", "agent providers", "base URLs", "model configuration", "commandrun"]
timestamp: 2026-09-22T10:11:05.219036+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

A terminal grep command searched the OpenWarp settings TOML file for agent configuration patterns including section headers, provider URLs, API keys, and model IDs. The inspection revealed multiple agent sections configured with Kilo AI gateway, local Ollama, and Ollama.com providers, plus a byop section with last_used_model_id set to byop::kilo-auto/balanced.

## Facts
- Settings file path: /Users/davec/.openwarp/settings.toml
- File is 5228 lines long
- [agents] section starts at line 65
- [agents.warp_agent] section at line 67 with providers at line 68
- warp_agent base_url at line 71: https://api.kilo.ai/api/gateway
- Additional base_urls: line 4622 http://localhost:11434/v1/, line 4719 https://ollama.com/v1
- [agents.byop] section at line 5213
- last_used_model_id = "byop::kilo-auto/balanced" at line 5214
- [agents.mcp_servers] section at line 5216

## Concepts
- OpenWarp settings
- TOML configuration
- agent providers
- base URLs
- model configuration

## Files
- `/Users/davec/.openwarp/settings.toml`

_Importance: 3 · Confidence: 1_
