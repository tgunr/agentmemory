---
type: CommandRun
title: OpenRouter vision model pricing discovery via API
description: Queried OpenRouter models endpoint and filtered vision-capable models by provider name or zero pricing
resource: agentmemory://observation/obs_mx9gj0cl_438a9f1cbe3c
tags: ["OpenRouter API", "vision models", "model pricing discovery", "commandrun"]
timestamp: 2026-12-04T20:49:43.557185+00:00
source: agentmemory
session_id: 20261204_144635_356f49
importance: 3
confidence: 1
---
# Summary

A Python one-liner queried the OpenRouter API to enumerate vision-capable models, filtering by modality and known provider names or zero pricing. The call succeeded, returning 100 matching models with pricing details printed for the first 45. This informs model selection for vision-capable tasks based on cost and provider.

## Facts
- GET https://openrouter.ai/api/v1/models returned HTTP 200
- 100 vision models matched filter (image input modality and gemini/qwen/llama/mistral/gpt-4.1 in ID or prompt price == 0)
- First 45 models printed with model ID, prompt price, and completion price
- Notable free vision models: particle-ai/particle-1:free, nvidia/nemotron-3.5-super-vl:free
- Command ran via python3 -c with requests library, timeout 30s, duration 506ms, exit code 0
- Command was flagged for script execution via -c flag and auto-approved by a saved 'always' approval
- Workdir: /Volumes/www

## Concepts
- OpenRouter API
- vision models
- model pricing discovery

## Files
- `/Volumes/www`

_Importance: 3 · Confidence: 1_
