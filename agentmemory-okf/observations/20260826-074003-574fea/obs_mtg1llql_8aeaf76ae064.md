---
type: Observation
title: Loaded local-model-providers skill for Hermes
description: Skill reference for configuring local OpenAI-compatible inference servers with Hermes
resource: agentmemory://observation/obs_mtg1llql_8aeaf76ae064
tags: ["Hermes Agent", "local LLM inference", "OpenAI-compatible API", "Ollama", "vLLM", "llama.cpp", "Apple Foundation Models", "provider parameter incompatibilities", "observation"]
timestamp: 2026-08-30T16:47:24.231731+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

The agent loaded the local-model-providers skill to guide Hermes setup for local OpenAI-compatible inference servers. The skill defines provider configuration, common server commands and ports, and debugging for parameter incompatibilities such as reasoning_effort, developer-role messages, and context-window parameters.

## Facts
- Skill name: local-model-providers; version 1.0.0; description: configure local OpenAI-compatible inference servers such as Apple FM, Ollama, vLLM, and llama.cpp with Hermes, including provider-specific parameter incompatibilities.
- Tags: local, ollama, vllm, llama.cpp, apple-fm, openai-compatible, custom-provider; related skills: none.
- Use when setting up local LLM servers, configuring custom providers in Hermes, debugging parameter incompatibilities with local endpoints, integrating macOS-native AI services, or configuring remote OpenAI-compatible gateways such as Kilo AI and OpenRouter that share client-side quirks.
- Custom provider config goes in ~/.hermes/config.yaml under providers with api, api_key, default_model, and discover_models; example api is http://localhost:PORT/v1 and api_key may be not-needed or a real key.
- Ollama defaults to port 11434 and ollama serve binds only to 127.0.0.1; for LAN access use OLLAMA_HOST=0.0.0.0:11434 ollama serve. Hermes 0.19+ top-level model form uses provider ollama, default qwen3.6:35b-a3b, base_url http://10.1.2.7:11434/v1, and fallback_providers: [kilo] for cloud fallback if the Mac is asleep.
- vLLM command: python -m vllm.entrypoints.openai.api_server --port 8000, configured at http://localhost:8000/v1. llama.cpp server command: ./server -m model.gguf --port 8080, configured at http://localhost:8080/v1. Apple Foundation Models on macOS 27+ uses fm serve --port 8001, configured at http://localhost:8001/v1.
- Reasoning parameters: some local servers reject reasoning_effort or extra_body.reasoning with HTTP 400; logs may show reasoning_effort is only supported by the 'X' model or Unknown parameter: reasoning_effort; fix by modifying the Hermes transport layer to detect the provider and skip or conditionally include unsupported parameters.
- Developer role messages: some servers reject role developer; Hermes swaps system to developer for GPT-5/Codex models via DEVELOPER_ROLE_MODELS in agent/prompt_builder.py, and affected custom providers may also reject it. Detection is HTTP 400, often the vague Invalid request: The data couldn't be read because it isn't in the correct format. from fm serve, which is actually a role rejection; fix by preprocessing developer to system for that provider.
- Context window parameters: some servers do not support num_ctx or similar context configuration; omit them from provider config or patch the transport to include them conditionally.
- Skill references include references/apple-fm-incompatibilities.md for the Apple FM implementation and references/kilo-ai-gateway.md for remote OpenAI-compatible gateways such as Kilo AI and OpenRouter.

## Concepts
- Hermes Agent
- local LLM inference
- OpenAI-compatible API
- Ollama
- vLLM
- llama.cpp
- Apple Foundation Models
- provider parameter incompatibilities
- reasoning_effort
- developer role messages
- context window parameters
- num_ctx
- transport layer patching
- Kilo AI gateway
- OpenRouter

## Files
- `~/.hermes/config.yaml`
- `agent/prompt_builder.py`
- `references/apple-fm-incompatibilities.md`
- `references/kilo-ai-gateway.md`

_Importance: 4 · Confidence: 1_
