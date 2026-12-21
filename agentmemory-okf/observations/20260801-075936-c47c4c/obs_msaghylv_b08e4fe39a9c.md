---
type: CommandRun
title: Ollama local model inventory listed
description: Terminal command listing installed Ollama models; output truncated near stable-code.
resource: agentmemory://observation/obs_msaghylv_b08e4fe39a9c
tags: ["Ollama", "local LLM model inventory", "model tags and sizes", "commandrun"]
timestamp: 2026-08-01T14:18:09.133854+00:00
source: agentmemory
session_id: 20260801_075936_c47c4c
importance: 2
confidence: 1
---
# Summary

The command enumerated a large set of locally installed Ollama models across general, coding, embedding, vision, and speech-related families. This helps identify available local model choices, but truncation prevents a complete inventory.

## Facts
- Ran the terminal command `ollama list 2>&1`, which prints installed Ollama models with name, ID, size, and modified time.
- Recent Qwen3 128k entries include qwen3:4b-128k (2.5 GB), qwen3:0.6b-128k (522 MB), qwen3:14b-128k (9.3 GB), qwen3:1.7b-128k (1.4 GB), and qwen3:latest-128k (5.2 GB).
- Other notable models include laguna-xs-2.1:q4_K_M (20 GB), qwen3.6:35b-a3b (23 GB), ornith:9b (5.6 GB), north-mini-code-1.0:mlx-nvfp4 (19 GB), gemma4:12b-mlx (7.7 GB), qwen3-coder:latest (18 GB), gpt-oss:latest (13 GB), and devstral:latest (14 GB).
- Additional entries include qwen3-embedding:latest, qwen3-vl:8b, qwen3.5:latest, llama3.2:3b, phi3:mini, mistral:latest, curious-bot:latest, ashley-bot:latest, ministral-3 variants, and dimavz/whisper-tiny:latest.
- The visible inventory ends at stable-code:3b-code-q4_0 (ID e6b8d206c668, 1.6 GB), so the full model list is truncated and may contain more entries.

## Concepts
- Ollama
- local LLM model inventory
- model tags and sizes

_Importance: 2 · Confidence: 1_
