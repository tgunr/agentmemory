---
type: FileRead
title: Read Kilo configuration file
description: /Users/davec/.config/kilo/kilo.jsonc
resource: agentmemory://observation/obs_mx78j9vk_4d9f52d1bcc7
tags: ["LLM configuration", "Ollama provider", "OpenAI compatible API", "JSONC configuration", "fileread"]
timestamp: 2026-12-03T07:30:26.624964+00:00
source: agentmemory
session_id: local-ad9a66dea868eed9510319c6fa54fcc2577022116e13bc5ebe6757ff9a64afe3
importance: 5
confidence: 1
---
# Summary

The tool read the global configuration file for the Kilo AI agent. This file defines the LLM provider settings and lists the specific local models available via Ollama.

## Facts
- The configuration uses the Ollama provider via @ai-sdk/openai-compatible
- Base URL for Ollama is http://localhost:11434/v1
- Contains a large registry of available models including qwen3-coder, deepseek-r1, gemma3, and codestral

## Concepts
- LLM configuration
- Ollama provider
- OpenAI compatible API
- JSONC configuration

## Files
- `/Users/davec/.config/kilo/kilo.jsonc`

_Importance: 5 · Confidence: 1_
