---
type: CommandRun
title: Inspect Kilo Code provider config in ~/.hermes/config.yaml
description: grep for kilo-auto entries in Hermes agent config
resource: agentmemory://observation/obs_mto2neaw_1e12712a5a1e
tags: ["Hermes config.yaml", "Kilo Code provider", "model fallback providers", "context_length limits", "compression model configuration", "API key env substitution", "commandrun"]
timestamp: 2026-09-05T07:38:56.931924+00:00
source: agentmemory
session_id: 20260905_023800_a0b04b
importance: 3
confidence: 1
---
# Summary

The agent inspected its own Hermes configuration to confirm which Kilo Code gateway models and fallbacks are configured. This establishes the active default (kilo-auto/frontier), 64k-context variants, fallback chain, and the 128k-context compression model used by the agent runtime.

## Facts
- Default model: kilo-auto/frontier; provider: kilocode; base_url: https://api.kilo.ai/api/gateway
- Kilocode provider uses api_key ${KILOCODE_API_KEY} and default_model kilo-auto/efficient with discover_models: false
- Configured kilo-auto models: kilo-auto/free, kilo-auto/efficient, kilo-auto/balanced — each context_length 65536
- Fallback providers: kilocode/kilo-auto/free, then openrouter/tencent/hy3:free
- Compression uses kilocode kilo-auto/small with timeout 120 and context_length 128000
- Command exit_code 0

## Concepts
- Hermes config.yaml
- Kilo Code provider
- model fallback providers
- context_length limits
- compression model configuration
- API key env substitution

## Files
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
