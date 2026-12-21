---
type: FileRead
title: Hermes AI profile config.yaml inspected
description: Read of ~/.hermes/profiles/ai/config.yaml via terminal cat
resource: agentmemory://observation/obs_mucx6pup_de00e6c5cd6b
tags: ["Hermes agent configuration", "LLM provider routing", "local inference servers", "context length", "compression settings", "memory limits", "skills directory", "fileread"]
timestamp: 2026-09-22T17:00:15.065538+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 3
confidence: 1
---
# Summary

The terminal read the Hermes AI profile configuration, revealing model routing to a Nous inference endpoint plus several local Ollama and llama.cpp backends. The file also encodes compression, memory, skills, terminal, and TTS settings that define the agent runtime environment. This is useful context for understanding model selection, local inference limits, and memory behavior.

## Facts
- Default model is tencent/hy3:free using provider nous with base_url https://inference-api.nousresearch.com/v1 and ollama_num_ctx 65536.
- Providers include apple-fm at http://localhost:8001/v1 (default model system, discovery enabled), llamacpp at http://127.0.0.1:8081/v1 (default qwen3:14b), and ollama-launch at http://127.0.0.1:11434/v1 (default codestral:latest).
- Local models such as llama3.2:3b, qwen3:14b, qwen3-coder:18b, deepseek-coder-v2:16b, devstral:latest, codestral:latest, qwen2.5-coder variants, gemma3:4B/12b, phi4:latest, and mistral:latest are configured with context_length 65536.
- Compression is enabled with threshold 0.5, target_ratio 0.2, protect_last_n 20, protect_first_n 3, hygiene_hard_message_limit 400, and abort_on_summary_failure false.
- Compression auxiliary provider is apple-fm model system at http://localhost:8001/v1 with timeout 120 and context_length 128000.
- Memory is enabled via builtin provider with user_profile_enabled true, memory_char_limit 2200, user_char_limit 1375, nudge_interval 10, and flush_min_turns 6.
- Skills external dir is /Users/davec/sources/hermes-knowledge/skills and no skills are disabled.
- Terminal cwd is /Volumes/AI; TTS provider is kittentts with use_gateway false and display show_cost true.
- Quick commands include route, classify, optimize, session-transfer, and session-merge scripts under ~/sources/hermes-knowledge/skills.

## Concepts
- Hermes agent configuration
- LLM provider routing
- local inference servers
- context length
- compression settings
- memory limits
- skills directory

## Files
- `~/.hermes/profiles/ai/config.yaml`

_Importance: 3 · Confidence: 1_
