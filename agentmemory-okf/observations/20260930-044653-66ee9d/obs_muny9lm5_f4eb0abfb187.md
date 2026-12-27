---
type: discovery
title: Hermes has two separate compression config sections
description: skill_view returned slow-compression-diagnosis.md reference
resource: agentmemory://observation/obs_muny9lm5_f4eb0abfb187
tags: ["Hermes config sections", "auxiliary.compression.model", "VRAM pressure and CPU offload", "session summarization performance", "discovery"]
timestamp: 2026-09-30T10:15:57.098459+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned a diagnostic reference explaining that slow Hermes session compression is caused by confusing the two compression config sections. The summarizer model must be configured under auxiliary.compression.model, not the main compression section, and must be small enough to fit in VRAM alongside the chat model.

## Facts
- Hermes config.yaml has two compression sections: main `compression.*` controls main loop behavior (enabled, threshold, target_ratio, protect_last_n, hygiene_hard_message_limit)
- `auxiliary.compression.*` controls the LLM that does session summarization (provider, model, timeout, context_length)
- `hermes config set compression.model X` writes to the main section and does NOT change the summarizer model; the summarizer model is `auxiliary.compression.model`
- If the summarizer model exceeds free VRAM it runs on CPU or swaps with the chat model, causing minute-long compression
- Fix: set `auxiliary.compression.model` to a small model (qwen3:1.7b, llama3.2:3b, qwen3:0.6b) with provider ollama-launch
- Real example: qwen2.5-coder:14b (9 GB) summarizer on ~10 GB VRAM alongside a 3B chat model caused slowness; switching to qwen3:1.7b reduced compression to seconds

## Concepts
- Hermes config sections
- auxiliary.compression.model
- VRAM pressure and CPU offload
- session summarization performance

## Files
- `references/slow-compression-diagnosis.md`

_Importance: 5 · Confidence: 1_
