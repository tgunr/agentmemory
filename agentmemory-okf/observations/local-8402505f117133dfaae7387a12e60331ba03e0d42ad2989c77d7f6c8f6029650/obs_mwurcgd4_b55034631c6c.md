---
type: discovery
title: Available models from Kilo API gateway
description: Queried https://api.kilo.ai/api/gateway/v1/models via browser_exec
resource: agentmemory://observation/obs_mwurcgd4_b55034631c6c
tags: ["Kilo gateway models", "model discovery", "LLM provider inventory", "discovery"]
timestamp: 2026-11-24T13:56:00.856122+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 3
confidence: 1
---
# Summary

A browser_exec call queried the Kilo gateway models endpoint and returned a list of 30 available model IDs spanning many providers (Anthropic, OpenAI, Google, DeepSeek, Mistral, Qwen, etc.). Some models are free-tier variants (suffix :free). This inventory can guide model selection for downstream tasks.

## Facts
- API returned 30+ models from multiple providers via Kilo gateway
- Model IDs include: kilo-auto/efficient, kilo-auto/free, anthropic/claude-opus-5.5, openai/gpt-6.2-sol, deepseek/deepseek-v4.1-flash-1017, z-ai/glm-5.3-flash, thinkingmachines/inkling-2-mini, radixark/daisyrose-27b, mistralai/pixtral-large-2502, google/gemini-4-neon, openai/gpt-6.2-astra-pro, openai/gpt-6.2-astra, openai/gpt-6.2-sol-pro, tencent/hy4-flash, qwen/qwen4-max, inclusionai/ling-3.2-flash:free, google/gemini-4-hydrogen, baidu/ernie-5.5-flash-preview:free, baidu/ernie-light-dt-1.0-intl, google/gemini-4-carbon, nex-agi/nex-n2.6, thinkingmachines/inkling-2-small, anthropic/claude-fable-5.2, meta/muse-ember, liquid/lfm-3-1.7b, liquid/lfm-3-1.7b:free, google/gemini-omni-1.2-flash, kt/midm-k-3.0-pro, google/gemini-omni-1.1-flash, ricursiveai/ripple-65b-preview
- Request authenticated with Authorization header (token redacted)
- Exit code 0, no error; browser-harness update 0.1.13 to 0.1.14 available

## Concepts
- Kilo gateway models
- model discovery
- LLM provider inventory

_Importance: 3 · Confidence: 1_
