---
type: CommandRun
title: Queried OpenRouter API for image-capable model pricing
description: Python script filtered models with image input modalities and specific model IDs
resource: agentmemory://observation/obs_mx9gd9cr_903cb7406b61
tags: ["OpenRouter API", "LLM pricing", "multimodal models", "image input modalities", "commandrun"]
timestamp: 2026-12-04T20:45:15.291975+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 4
confidence: 1
---
# Summary

A Python script called the OpenRouter models API to enumerate image-capable LLMs matching Anthropic Claude Sonnet, Qwen, NVIDIA Nemotron, Google Gemma, and xAI Grok identifiers, printing prompt and completion pricing for each. The request completed in approximately 2 seconds with exit code 0 and no errors, though the heredoc execution triggered an approval workflow that was auto-approved.

## Facts
- Tool: terminal, command ran python3 heredoc querying https://openrouter.ai/api/v1/models with 30s timeout
- Filtered for models where 'image' is in architecture.input_modalities and name matches anthropic/claude-sonnet* or specific IDs (qwen/qwen3.7-flash, nvidia/nemotron-3.5-super-vl:free, google/gemma-4-31b-it:free, x-ai/grok-4.1-fast)
- Results included: nvidia/nemotron-3.5-super-vl:free (0,0), anthropic/claude-sonnet-5.5 (0.000002, 0.00001), qwen/qwen3.7-flash (0.00000003, 0.00000013), google/gemma-4-31b-it:free (0,0), anthropic/claude-sonnet-5 (0.000002, 0.00001), anthropic/claude-sonnet-4.6 (0.000003, 0.000015), anthropic/claude-sonnet-4.5 (0.000003, 0.000015), plus :batch variants
- Command completed successfully: exit_code 0, status ok, duration 1996 ms, no error_message
- Command was flagged for heredoc script execution and auto-approved by a saved 'always' approval

## Concepts
- OpenRouter API
- LLM pricing
- multimodal models
- image input modalities

_Importance: 4 · Confidence: 1_
