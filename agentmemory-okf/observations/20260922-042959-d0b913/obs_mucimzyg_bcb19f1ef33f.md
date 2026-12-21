---
type: CommandRun
title: Extracted LLM models and providers from OpenWarp settings.toml
description: grep and Python regex parsing of /Users/davec/.openwarp/settings.toml
resource: agentmemory://observation/obs_mucimzyg_bcb19f1ef33f
tags: ["TOML configuration parsing", "LLM provider configuration", "OpenWarp settings", "モデルレジストリ (model registry)", "commandrun"]
timestamp: 2026-09-22T10:13:00.420444+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

A terminal command parsed /Users/davec/.openwarp/settings.toml to enumerate configured LLM models and provider blocks. The output reveals a mix of Kilo Auto, Anthropic Claude, Amazon Nova, and other models, plus three providers: a Kilo AI gateway, a local Ollama instance, and the Ollama cloud API. This matters as discovery of the LLM provider/model configuration available to the OpenWarp tool.

## Facts
- Command grepped model id/name pairs from settings.toml, listing kilo-auto variants (balanced, free, frontier, small), AI21 Jamba Large 1.7, AionLabs models, AlfredPros CodeLLaMa, AllenAI Olmo 3 32B Think, Amazon Nova variants, and Anthropic Claude models including Opus 4/4.1/4.5/4.6/4.7 and Sonnet 4/4.5
- Python regex extracted 3 provider blocks: 0: Kilo Auto Balanced (api_type=open_ai_resp, base_url=https://api.kilo.ai/api/gateway, id=''), 1: DeepSeek-R1-Distill-Qwen-14B-Uncensored (api_type=ollama, base_url=http://localhost:11434/v1, id='7d81511e-...'), 2: cogito-2.1:671b (api_type=open_ai, base_url=https://ollama.com/v1, id='18db618c-...')
- Exit code 0; no errors; output contained model list followed by ---PROVIDERS--- section

## Concepts
- TOML configuration parsing
- LLM provider configuration
- OpenWarp settings
- モデルレジストリ (model registry)

## Files
- `/Users/davec/.openwarp/settings.toml`

_Importance: 4 · Confidence: 1_
