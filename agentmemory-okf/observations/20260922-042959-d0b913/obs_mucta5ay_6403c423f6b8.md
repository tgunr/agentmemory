---
type: FileRead
title: Read OpenWarp settings.toml config sections
description: Lines 60-89 of /Users/davec/.openwarp/settings.toml show code indexing and warp_agent provider model config
resource: agentmemory://observation/obs_mucta5ay_6403c423f6b8
tags: ["TOML configuration", "LLM provider configuration", "OpenAI-compatible API gateway", "model context window", "codebase auto indexing", "fileread"]
timestamp: 2026-09-22T15:10:56.598731+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 1
---
# Summary

The agent read the tail of a large TOML settings file and found configuration for automatic codebase context indexing plus a Kilo gateway provider exposing multiple auto models. This establishes which model and context-window settings the warp agent may use.

## Facts
- File has 5230 lines and 137315 bytes; the read returned lines 60-89 only and was truncated
- [code.indexing] sets agent_mode_codebase_context_auto_indexing = true
- [agents.warp_agent] defines a provider with api_type = "open_ai_resp", kind = "open_ai_compatible", and base_url = "https://api.kilo.ai/api/gateway"
- Model "kilo-auto/balanced" has context_window 1000000, max_output_tokens 65536, reasoning true
- Model "kilo-auto/free" has context_window 256000

## Concepts
- TOML configuration
- LLM provider configuration
- OpenAI-compatible API gateway
- model context window
- codebase auto indexing

## Files
- `/Users/davec/.openwarp/settings.toml`

_Importance: 2 · Confidence: 1_
