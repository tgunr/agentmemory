---
type: Search
title: Search for BoltAI custom provider Kilo Code setup
description: Web search returned Kilo Code docs on OpenAI-compatible custom providers, not BoltAI-specific setup
resource: agentmemory://observation/obs_mwjichcf_e0f71c1bf503
tags: ["custom provider configuration", "OpenAI-compatible API", "Kilo Code", "BoltAI integration", "kilo.json configuration", "model auto-detection via /v1/models", "search"]
timestamp: 2026-11-16T16:58:37.639339+00:00
source: agentmemory
session_id: local-63bd570472d7430dec4c581f71cae3d0df384a8d17f2f6bf3a098d733b1fba30
importance: 3
confidence: 1
---
# Summary

A web search attempting to find how to configure Kilo Code as a custom provider in BoltAI instead surfaced Kilo Code's own documentation about configuring OpenAI-compatible custom providers. The result is useful in reverse: Kilo Code's provider configuration fields and kilo.json format indicate the interface conventions needed if exposing Kilo Code to BoltAI. No BoltAI-specific guidance was found in this search.

## Facts
- Query: "BoltAI custom provider Kilo Code setup" with limit 5; search succeeded
- Top result: Kilo-Org/kilocode docs page ai-providers/openai-compatible.md
- Kilo Code supports any OpenAI-API-compatible provider (Ollama, LM Studio, Perplexity, Together AI, Anyscale, custom endpoints)
- Warning: do not use custom OpenAI-compatible provider for Azure OpenAI GPT-5 deployments; Azure rejects max_tokens, so use native azure provider with model id mapping in kilo.json
- VSCode setup: Settings -> Providers tab -> Custom provider button
- Custom provider fields: Provider ID (e.g. my-provider), Display name, Provider API (OpenAI Compatible, OpenAI Responses, or Anthropic Messages), Base URL (e.g. https://api.your-provider.com/v1), API key (optional if auth via headers)
- Kilo Code auto-detects models via provider's /v1/models endpoint and offers a searchable fuzzy-matching model picker when Base URL + API key are entered
- Custom provider can also be defined in kilo.json (~/.config/kilo/kilo.json or ./kilo.json) with an arbitrary provider key (e.g. "vllm"), at least one model, and recommended name and limit (context window and max output tokens)
- Output was truncated before the default-model selection instructions

## Concepts
- custom provider configuration
- OpenAI-compatible API
- Kilo Code
- BoltAI integration
- kilo.json configuration
- model auto-detection via /v1/models

## Files
- `packages/kilo-docs/pages/ai-providers/openai-compatible.md`
- `~/.config/kilo/kilo.json`
- `./kilo.json`

_Importance: 3 · Confidence: 1_
