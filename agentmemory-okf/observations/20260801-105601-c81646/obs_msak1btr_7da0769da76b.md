---
type: FileRead
title: Qwen3 Context Length Reporting Quirk
description: Documentation of Ollama/Qwen3 metadata discrepancy
resource: agentmemory://observation/obs_msak1btr_7da0769da76b
tags: ["Ollama API", "context length", "num_ctx", "metadata mismatch", "Qwen3", "fileread"]
timestamp: 2026-08-01T15:57:11.541144+00:00
source: agentmemory
session_id: 20260801_105601_c81646
importance: 5
confidence: 1
---
# Summary

This reference document explains why Qwen3 models appear to have low context windows in Hermes. It identifies a specific quirk where Ollama metadata overrides Modelfile parameters in certain API responses and provides the necessary Hermes configuration overrides.

## Facts
- Qwen3 models report incorrect context length via Ollama's `/api/tags` endpoint even when `num_ctx` is correctly set in the Modelfile.
- The `/api/tags` endpoint uses baked-in metadata `qwen3.context_length` instead of runtime `num_ctx` parameters.
- The correct value is visible via the `/api/show` endpoint.
- The fix involves explicitly setting `model.context_length` in Hermes config and disabling `discover_models` for the provider.

## Concepts
- Ollama API
- context length
- num_ctx
- metadata mismatch
- Qwen3

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/ollama-provider-troubleshooting/references/qwen3-ollama-context-quirk.md`

_Importance: 5 · Confidence: 1_
