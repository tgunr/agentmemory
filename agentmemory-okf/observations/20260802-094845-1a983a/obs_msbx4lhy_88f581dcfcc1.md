---
type: discovery
title: Enumerated local Ollama models and manifest digests
description: Terminal scan of ~/.ollama/models/manifests listing installed LLM models and their sha256 layer digests
resource: agentmemory://observation/obs_msbx4lhy_88f581dcfcc1
tags: ["Ollama local model registry", "model manifests and sha256 digests", "LLM model inventory", "discovery"]
timestamp: 2026-08-02T14:51:25.262836+00:00
source: agentmemory
session_id: 20260802_094845_1a983a
importance: 4
confidence: 1
---
# Summary

The agent ran a shell loop over the local Ollama model manifests to inventory which models and their layer digests are available. This establishes the local model catalog relevant for selecting a model for inference or coding tasks.

## Facts
- Command scanned ~/.ollama/models/manifests/registry.ollama.ai for model manifests and extracted the ollama.image.model layer digest for each model
- Many models found including: llama3.1-uncensored, qwen2.5-coder, gpt-oss, codestral, llama2, gemma, olmo2, codeqwen, nous-hermes2, wizardlm-uncensored, phi4, devstral, nomic-embed-text, llama3.1, qwen3, dolphin-llama3, dolphin-mistral, curious-bot, deepcoder, deepseek-r1, qwen3-embedding, everythinglm, mxbai-embed-large, mistral-nemo, qwen3-coder, deepseek-coder, minicpm-v, embeddinggemma, llama3.2, llava, wizard-vicuna-uncensored, nemotron-mini, exaone-d (output truncated at 40 lines)
- Notable digests: qwen2.5-coder → 60e05f2100071479f596b964f89f510f057ce397ea22f2833a0cfe029bfc2463; deepseek-r1 → 96c415656d377afbff962f6cdb2394ab092ccbcbaab4b82525bc4ca800fe8a49; llama3.1 → 667b0c1932bc6ffc593ed1d03f895bf2dc8dc6df21db3042284a6f4416b06a29; qwen3-coder → 1194192cf2a187eb02722edcc3f77b11d21f537048ce04b67ccf8ba78863006a
- Some models share the same digest (e.g. curious-bot, ashley-bot, mistral-nemo → b559938ab7a0392fc9ea9675b82280f2a15669ec3e0e0fc491c9cb0a7681cf94; sarah-lovely-caring-girlfriend shares llama2 digest)
- Output was truncated after the first 40 entries due to head -40

## Concepts
- Ollama local model registry
- model manifests and sha256 digests
- LLM model inventory

## Files
- `~/.ollama/models/manifests/registry.ollama.ai`

_Importance: 4 · Confidence: 1_
