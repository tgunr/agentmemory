---
type: FileRead
title: Read OpenWarp settings.toml configuration lines 55-104
description: Tool: read_file on /Users/davec/.openwarp/settings.toml
resource: agentmemory://observation/obs_mucjoia8_eb205e93e992
tags: ["TOML configuration", "AI agent provider settings", "OpenWarp settings", "kilo.ai gateway", "fileread"]
timestamp: 2026-09-22T10:42:10.444977+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Read a section of the OpenWarp TOML settings file revealing AI agent provider configuration for kilo.ai, including model definitions and general behavior flags. Matters because it exposes the LLM backend endpoint, model capabilities, and auto-indexing settings used by the Warp agent.

## Facts
- File path: /Users/davec/.openwarp/settings.toml, total 5228 lines, 137153 bytes
- Read offset 55 limit 50, truncated; next offset 105
- Settings: is_password_prompt_enabled=true, long_running_threshold=30, mode="enabled", play_notification_sound=true
- [code.indexing] agent_mode_codebase_context_auto_indexing=true
- [agents.warp_agent] provider base_url=https://api.kilo.ai/api/gateway, api_type=open_ai_resp, kind=open_ai_compatible
- Models listed: kilo-auto/balanced (ctx 1M, max_out 65536), kilo-auto/free (ctx 256K, max_out 10000), kilo-auto/frontier (ctx 1M, max_out 128000, image/pdf=true)

## Concepts
- TOML configuration
- AI agent provider settings
- OpenWarp settings
- kilo.ai gateway

## Files
- `/Users/davec/.openwarp/settings.toml`

_Importance: 5 · Confidence: 1_
