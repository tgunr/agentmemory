---
type: FileRead
title: Read Hermes config.yaml (first 80 of 1219 lines)
description: /Users/davec/.hermes/config.yaml truncated at line 80
resource: agentmemory://observation/obs_muo26i4p_93c2798fb8cf
tags: ["Hermes config", "MoA / Mixture of Agents presets", "LLM provider configuration", "model routing and aggregation", "fileread"]
timestamp: 2026-09-30T12:05:31.077400+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 3
confidence: 1
---
# Summary

Read the top portion of the Hermes configuration file. It defines MoA presets (free-mix active), model defaults pointing to kilocode, and provider configs including a local Ollama instance. The file is much larger (1219 lines) and continues beyond line 80. This establishes the LLM routing and aggregation setup for the agent.

## Facts
- File path: /Users/davec/.hermes/config.yaml, total 1219 lines, 29321 bytes, truncated showing lines 1-80
- moa.default_preset is free-mix; free-mix preset enabled with reference models from nous (stepfun/step-3.7-flash:free, meituan/longcat-2.0:free) and kilocode (kilo-auto/free)
- free-mix aggregator: kilocode/kilo-auto/free; degraded_reference_policy: loud; max_tokens: 4096; fanout: user_turn
- all-free-cloud preset exists but enabled: false; default preset uses openai-codex/gpt-5.5 and openrouter/deepseek/deepseek-v4-pro
- model.default: kilo-auto/efficient; provider: kilocode; base_url: https://api.kilo.ai/api/gateway; api_mode: chat_completions; api_key from ${KILOCODE_API_KEY}
- providers section includes ollama-launch at http://127.0.0.1:11434/v1 with default_model gemma4:12b-mlx and discover_models: true

## Concepts
- Hermes config
- MoA / Mixture of Agents presets
- LLM provider configuration
- model routing and aggregation

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
