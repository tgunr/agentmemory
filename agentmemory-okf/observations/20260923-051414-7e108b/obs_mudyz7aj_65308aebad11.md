---
type: FileRead
title: Read Kilo agent configuration file
description: Configuration at /Users/davec/.kilo/kilo.json defines Ollama-based indexing and a local model provider
resource: agentmemory://observation/obs_mudyz7aj_65308aebad11
tags: ["Kilo agent configuration", "Ollama embeddings", "OpenAI-compatible API", "local LLM provider", "fileread"]
timestamp: 2026-09-23T10:38:09.831595+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 3
confidence: 1
---
# Summary

The agent read its local Kilo configuration file, revealing that both code indexing and chat generation are routed through a local Ollama server. This setup means embeddings use embeddinggemma and the coding model qwen3-coder are served from localhost:11434, so offline/local LLM operation is configured.

## Facts
- File is 22 lines, 433 bytes, plain JSON.
- Schema is https://app.kilo.ai/config.json.
- Indexing is enabled with provider ollama and model embeddinggemma:latest.
- Provider ollama uses npm package @ai-sdk/openai-compatible, name Ollama, baseURL http://localhost:11434/v1, and exposes model qwen3-coder.

## Concepts
- Kilo agent configuration
- Ollama embeddings
- OpenAI-compatible API
- local LLM provider

## Files
- `/Users/davec/.kilo/kilo.json`

_Importance: 3 · Confidence: 1_
