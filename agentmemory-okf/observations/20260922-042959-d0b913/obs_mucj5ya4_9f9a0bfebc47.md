---
type: FileRead
title: Read OpenWarp settings.toml model configuration section
description: Lines 4600-4639 of /Users/davec/.openwarp/settings.toml
resource: agentmemory://observation/obs_mucj5ya4_9f9a0bfebc47
tags: ["TOML configuration", "AI model provider settings", "OpenWarp settings", "fileread"]
timestamp: 2026-09-22T10:27:44.711796+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

Read a section of the OpenWarp settings TOML file showing AI provider model configurations. The section includes Z.ai cloud models (GLM Flash Latest, GLM Latest) and an Ollama local provider with several quantized and specialized models. The file is large (5228 lines) and the read was truncated, indicating extensive model/provider configuration.

## Facts
- Read lines 4600-4639 of /Users/davec/.openwarp/settings.toml
- File contains Z.ai GLM Flash Latest and GLM Latest model entries with context windows up to 1048576 tokens
- File contains Ollama provider at base_url http://localhost:11434/v1/ with multiple local models
- File is 5228 total lines, 137153 bytes, read was truncated
- Ollama models include DeepSeek-R1-Distill-Qwen-14B, MrTails assistant, smollm3, ashley-bot, stable-diffusion-prompt-generator

## Concepts
- TOML configuration
- AI model provider settings
- OpenWarp settings

## Files
- `/Users/davec/.openwarp/settings.toml`

_Importance: 3 · Confidence: 1_
