---
type: CommandRun
title: Fetched Kilo AI gateway model catalog, listed 20 free models
description: execute_code script queried https://api.kilo.ai/api/gateway/models and filtered zero prompt/completion pricing
resource: agentmemory://observation/obs_mt4j7bim_c863fdc01a3a
tags: ["Kilo AI gateway API", "free model catalog", "zero-price pricing filter", "context_length and input modalities metadata", "Python urllib request with JSON parsing", "commandrun"]
timestamp: 2026-08-22T15:26:56.778238+00:00
source: agentmemory
session_id: 20260822_095808_7caa9b
importance: 6
confidence: 1
---
# Summary

A script was run to enumerate the Kilo AI gateway's free-model catalog by fetching the /api/gateway/models endpoint and filtering zero-price entries. This produced a usable list of 20 free models with context windows and input modalities, useful for selecting free inference options. The result is a live snapshot, so the catalog may change over time.

## Facts
- API endpoint https://api.kilo.ai/api/gateway/models returns a JSON object with top-level key "data" containing 368 model entries.
- Filtering for models where both pricing.prompt and pricing.completion equal 0 yielded 20 free models.
- Largest context free models: meituan/longcat-2.0-free (1048756), stealth/ox-alpha (1048576, text/image/video), google/lyria-3-pro-preview and google/lyria-3-clip-preview (1048576, text/image), nvidia/nemotron-3.5-lightning:free (1000000), nvidia/nemotron-3-ultra-550b-a55b:free (1000000).
- Other notable free entries: stepfun/step-3.7-flash:free (262144, text+image), thinkingmachines/inkling and thinkingmachines/inkling-small (262144, text+image+audio), nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free (256000, text+audio+image+video), kilo-auto/free (256000, text), cohere/north-mini-code:free (256000, text), dots-studio/dots-3-note-preview:free (512000, text+image), poolside/laguna-s-2.1:free and poolside/laguna-xs-2.1:free (262144, text), nvidia/nemotron-3-super-120b-a12b:free (262144, text), openrouter/free (200000, text+image), nvidia/nemotron-3.5-content-safety:free (128000, text+image), liquid/lfm-2.5-2.6b:free (65536, text).
- Request used a Safari 17.0 macOS User-Agent string; script exited 0 in 0.58s with full stdout captured (1443 bytes, no truncation).

## Concepts
- Kilo AI gateway API
- free model catalog
- zero-price pricing filter
- context_length and input modalities metadata
- Python urllib request with JSON parsing

_Importance: 6 · Confidence: 1_
