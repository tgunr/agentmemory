---
type: FileRead
title: Read OpenWarp settings TOML configuration
description: User's local OpenWarp settings file at /Users/davec/.openwarp/settings.toml
resource: agentmemory://observation/obs_mucip3ej_3165ef380546
tags: ["TOML configuration", "OpenWarp settings", "AI agent providers", "LLM model configuration", "fileread"]
timestamp: 2026-09-22T10:14:38.201669+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

Read the OpenWarp user settings TOML file to inspect configuration. The file is large (5228 lines, 137KB) and was truncated at line 150. Visible sections cover terminal behavior, appearance theming, notification preferences, code indexing, and agent configuration including multiple LLM providers with kilo.auto models.

## Facts
- File path: /Users/davec/.openwarp/settings.toml
- File size: 137153 bytes, total lines: 5228, output truncated after line 150
- Contains [agents.warp_agent] section with Kilo Auto models via open_ai_resp provider at https://api.kilo.ai/api/gateway
- Models listed: kilo-auto/balanced, kilo-auto/free, kilo-auto/frontier, kilo-auto/small, AI21 Jamba Large 1.7, Aion-1.0, Aion-1.0-Mini, Aion-2.0
- Appearance theme: fancy_dracula; font: Menlo 12.0; notifications mode: enabled with sound
- Sections visible: account, terminal, appearance, notifications, code.indexing, agents

## Concepts
- TOML configuration
- OpenWarp settings
- AI agent providers
- LLM model configuration

## Files
- `/Users/davec/.openwarp/settings.toml`

_Importance: 4 · Confidence: 1_
