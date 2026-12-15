---
type: discovery
title: Kilo Code integration with local LLMs
description: Researching Kilo model usage with Ollama and LM Studio
resource: agentmemory://observation/obs_mul6g7ks_0a059f1f872f
tags: ["local LLM inference", "Ollama", "LM Studio", "AI coding agent", "OpenAI-compatible API", "Kilo Code", "discovery"]
timestamp: 2026-09-28T11:41:43.896436+00:00
source: agentmemory
session_id: 20260928_064036_be4be4
importance: 5
confidence: 1
---
# Summary

The search successfully identified how to configure the Kilo Code agent to use local inference engines. This allows the user to run coding tasks using Ollama or LM Studio instead of cloud APIs, supporting both specific models and custom hosts.

## Facts
- Kilo Code (kilocode) is an open-source AI coding agent (MIT license) available via VS Code, JetBrains, and CLI.
- Kilo supports local models through Ollama and LM Studio via specific provider strings.
- Ollama provider format: `ollama:<model>` (e.g., `ollama:llama3.2`).
- LM Studio provider format: `lmstudio:<model>` (e.g., `lmstudio:llama-3.2-3b-instruct`).
- LM Studio requires setting `LMSTUDIO_HOST` for custom endpoints (default: `http://localhost:8080/v1`).
- Ollama requires setting `OLLAMA_HOST` for custom endpoints (default: `http://localhost:11434`).
- Ollama limitation: It lacks file-reading tools; multi-file references in AGENTS.md should be consolidated.

## Concepts
- local LLM inference
- Ollama
- LM Studio
- AI coding agent
- OpenAI-compatible API
- Kilo Code

## Files
- `https://github.com/Gentleman-Programming/gentleman-guardian-angel/blob/main/docs/providers.md`
- `https://promptquorum.com/power-local-llm/kilo-code-review`

_Importance: 5 · Confidence: 1_
