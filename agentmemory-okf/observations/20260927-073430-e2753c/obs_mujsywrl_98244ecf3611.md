---
type: FileRead
title: Reading Kilo AI configuration files
description: cat ~/.config/kilo/kilo.json and ~/.config/kilo/kilo.jsonc
resource: agentmemory://observation/obs_mujsywrl_98244ecf3611
tags: ["AI provider configuration", "MCP server configuration", "LLM model configuration", "fileread"]
timestamp: 2026-09-27T12:36:35.548663+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 4
confidence: 1
---
# Summary

Read both Kilo AI config files to inspect configured AI providers and MCP servers. kilo.json points to a local rapidmlx endpoint and an xcode MCP bridge, while kilo.jsonc lists multiple remote and local LLM providers including Ollama with a large set of models. This establishes the model routing and tool-use infrastructure available to the agent.

## Facts
- kilo.json configures an xcode MCP server (local, command: xcrun mcpbridge, enabled: true) and a rapidmlx provider with model qwen3.5-4b-4bit at baseURL http://localhost:8000/v1
- kilo.jsonc configures openai-compatible provider at https://routellm.abacus.ai/v1, lmstudio at http://10.1.2.7:1234/v1, and ollama at http://localhost:11434/v1 with many models (qwen3-coder, codellama variants, deepseek variants, gemma variants, llama variants, etc.)
- kilo.jsonc contains an openai-compatible apiKey which has been stripped from this record
- kilo.json schema: https://app.kilo.ai/config.json; kilo.jsonc schema: https://kilo.ai/config.json

## Concepts
- AI provider configuration
- MCP server configuration
- LLM model configuration

## Files
- `~/.config/kilo/kilo.json`
- `~/.config/kilo/kilo.jsonc`

_Importance: 4 · Confidence: 1_
