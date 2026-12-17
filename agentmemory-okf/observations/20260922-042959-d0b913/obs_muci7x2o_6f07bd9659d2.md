---
type: FileRead
title: Read OpenWarp Settings
description: Examining user configuration in settings.toml
resource: agentmemory://observation/obs_muci7x2o_6f07bd9659d2
tags: ["TOML configuration", "AI model providers", "OpenAI-compatible API", "terminal customization", "fileread"]
timestamp: 2026-09-22T10:01:16.843913+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

The user's global OpenWarp configuration file was read to understand environment preferences, terminal settings, and AI agent model configurations. This provides context for how the agent should behave and which models are available.

## Facts
- Settings sync is enabled.
- The terminal uses a "universal" input box type and "fancy_dracula" theme.
- Warp Agent is configured with multiple AI providers, including Kilo AI with several model variants (balanced, free, frontier, small).
- Kilo AI uses an OpenAI-compatible API at https://api.kilo.ai/api/gateway.
- Codebase context auto-indexing is enabled for agent mode.

## Concepts
- TOML configuration
- AI model providers
- OpenAI-compatible API
- terminal customization

## Files
- `/Users/davec/.openwarp/settings.toml`

_Importance: 3 · Confidence: 1_
