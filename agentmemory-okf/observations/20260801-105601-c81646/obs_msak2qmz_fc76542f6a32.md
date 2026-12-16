---
type: CommandRun
title: List local LLM models with specific context window/size
description: Querying Ollama API via curl and python processing
resource: agentmemory://observation/obs_msak2qmz_fc76542f6a32
tags: ["Ollama API", "Local LLM", "Model filtering", "Context window", "commandrun"]
timestamp: 2026-08-01T15:58:17.427488+00:00
source: agentmemory
session_id: 20260801_105601_c81646
importance: 3
confidence: 1
---
# Summary

The command queried the local Ollama API to identify available models that meet specific size (4B) or context window (128k) requirements. This helps determine which local models are suitable for the current task's memory and capability needs.

## Facts
- Target endpoint: http://127.0.0.1:11434/v1/models
- Filtered models: qwen3:4b-128k, qwen3:14b-128k, qwen3:4B, gemma3:4B, DeepSeek-R1-Distill-Qwen-14B-Uncensored.i1-IQ1_M-1738611042937:latest
- Filter criteria: models containing '4b-128k', '4B', or '128k' in their ID

## Concepts
- Ollama API
- Local LLM
- Model filtering
- Context window

_Importance: 3 · Confidence: 1_
