---
type: CommandRun
title: Scanned Ollama model manifest disk usage
description: Inventory of /Volumes/ai/ollama/.ollama/models/manifests on a macOS volume
resource: agentmemory://observation/obs_mwa5gauh_5ba603fc9078
tags: ["Ollama model manifests", "disk usage inventory", "quantized LLM models", "GGUF", "Python os.walk JSON manifest parsing", "commandrun"]
timestamp: 2026-11-10T03:47:45.254867+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 3
confidence: 1
---
# Summary

The terminal command inspected local Ollama model manifests and reported layer-size totals by model. It showed many large quantized and coding models dominating disk storage, while one .DS_Store file caused a parsing error. The result is useful for identifying heavy model storage, but the final aggregate was truncated.

## Facts
- Command recursively walked manifest JSON files under /Volumes/ai/ollama/.ollama/models/manifests and summed layer sizes to rank models by disk usage.
- Largest reported model was registry.ollama.ai/viraatdas/Falcon3-7B-Instruct-1.58bit/latest at 29.83 GB.
- registry.ollama.ai/library/qwq/latest and registry.ollama.ai/library/qwq/32b-preview-q4_K_M each reported 19.85 GB, as did registry.ollama.ai/library/deepseek-r1/32b.
- Several qwen3-coder variants and hf.co/mradermacher/Qwen3-30B-A3B-python-coder-i1-GGUF/Q4_K_M were around 18.56 GB.
- registry.ollama.ai/orcarouter/Qwen3.8-27B-Uncensored/latest and its HF counterpart were 17.74 GB; deepseek-coder-v2/16b-lite-base-q8_0 was 16.70 GB; devstral was 14.33 GB.
- A non-JSON .DS_Store at /Volumes/ai/ollama/.ollama/models/manifests/registry.ollama.ai/.DS_Store caused a UTF-8 decode error and was skipped; final total and manifest count were not visible because output was truncated.

## Concepts
- Ollama model manifests
- disk usage inventory
- quantized LLM models
- GGUF
- Python os.walk JSON manifest parsing

## Files
- `/Volumes/ai/ollama/.ollama/models/manifests`

_Importance: 3 · Confidence: 1_
