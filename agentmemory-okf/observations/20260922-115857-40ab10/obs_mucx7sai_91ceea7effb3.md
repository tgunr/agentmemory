---
type: FileRead
title: Read Hermes agent config.yaml profile
description: Configuration for the 'shop' profile at /Users/davec/.hermes/profiles/shop/config.yaml
resource: agentmemory://observation/obs_mucx7sai_91ceea7effb3
tags: ["AI agent configuration", "YAML config", "LLM provider configuration", "Hermes configuration", "モデルプロバイダ設定", "fileread"]
timestamp: 2026-09-22T17:01:04.886869+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 5
confidence: 1
---
# Summary

Read the Hermes AI agent configuration YAML for the 'shop' profile. The file defines LLM model settings, multiple local and remote inference providers, agent runtime parameters, and several assistant personalities. This establishes the model routing and behavior configuration for the coding agent.

## Facts
- File path: /Users/davec/.hermes/profiles/shop/config.yaml
- Default model: tencent/hy3:free via provider 'nous' at https://inference-api.nousresearch.com/v1
- Configured providers: ollama-launch (local:11434), apple-fm (localhost:8001), llamacpp (localhost:8081)
- Agent settings: max_turns: 150, gateway_timeout: 1800, api_max_retries: 3, tool_use_enforcement: auto
- Defined personalities include: catgirl, concise, creative, helpful, hype, kawaii, noir
- Toolsets enabled: hermes-cli, web

## Concepts
- AI agent configuration
- YAML config
- LLM provider configuration
- Hermes configuration
- モデルプロバイダ設定

## Files
- `/Users/davec/.hermes/profiles/shop/config.yaml`

_Importance: 5 · Confidence: 1_
