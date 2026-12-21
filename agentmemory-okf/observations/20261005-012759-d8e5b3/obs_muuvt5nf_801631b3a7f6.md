---
type: CommandRun
title: Ollama registry model availability check
description: Compared 20 registered Ollama models against live tags from /tmp/tags.json
resource: agentmemory://observation/obs_muuvt5nf_801631b3a7f6
tags: ["Ollama", "model registry", "model availability", "YAML parsing", "Python diagnostic", "model routing", "commandrun"]
timestamp: 2026-10-05T06:41:33.912972+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

A Python diagnostic compared Ollama models listed in the model-selection routing registry with currently live Ollama tags. It found 8 of 20 registry entries available and 12 missing, indicating several configured routing models are not installed or not exposed locally. This matters because those missing entries may need installation or fallback routing.

## Facts
- Read live model names from /tmp/tags.json using tags['models'].
- Parsed /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/models.yaml registry section between 'registry:' and the 'kilocode' marker.
- Registry contained 20 Ollama models after excluding 'ollama-launch'.
- Matching used exact names or bare names before the first colon for live model tags.
- 8 live models were present: qwen3:1.7b, qwen2.5-coder:1.5b, qwen2.5-coder:3b, qwen3:4B, qwen3:latest, devstral:latest, gpt-oss:latest, qwen3-coder:latest.
- 12 registry models were missing: ornith:9b, laguna-xs-2.1:q4_K_M, llama3.2:3b, phi3:mini, ministral-3:3b, ministral-3:14b, north-mini-code-1.0:mlx-nvfp4, qwen2.5-coder:14b, gemma4:12b-mlx, qwen3.6:27b-mlx, qwen3.6:35b-a3b, qwen3.5:latest.

## Concepts
- Ollama
- model registry
- model availability
- YAML parsing
- Python diagnostic
- model routing

## Files
- `/tmp/tags.json`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/models.yaml`

_Importance: 4 · Confidence: 1_
