---
type: CommandRun
title: Read OpenAI-compatible provider config from settings.toml
description: Terminal command extracted provider sections from Warp settings
resource: agentmemory://observation/obs_mucju1a8_f609819269ee
tags: ["TOML configuration", "OpenAI-compatible API provider", "AI provider configuration", "commandrun"]
timestamp: 2026-09-22T10:46:28.343756+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

A terminal command read two sections of /Users/davec/.openwarp/settings.toml to inspect AI provider configurations. The output revealed an OpenAI-compatible provider using an Ollama base URL with cogito-2.1:671b model, and a Warp agent provider using Kilo AI gateway with open_ai_resp API type. The command executed successfully with exit code 0.

## Facts
- Command: sed -n '4717,4730p' and sed -n '67,75p' on /Users/davec/.openwarp/settings.toml
- Provider at lines 4717-4730: api_type="open_ai", base_url="https://ollama.com/v1", model cogito-2.1:671b, context_window=163840, max_output_tokens=32000
- Warp agent provider at lines 67-75: [agents.warp_agent], api_type="open_ai_resp", base_url="https://api.kilo.ai/api/gateway", kind="open_ai_compatible"
- Command exit code: 0, no error

## Concepts
- TOML configuration
- OpenAI-compatible API provider
- AI provider configuration

## Files
- `/Users/davec/.openwarp/settings.toml`

_Importance: 3 · Confidence: 1_
