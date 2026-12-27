---
type: CommandRun
title: LLM model benchmark against local Ollama API
description: Tested 9 models via curl POST to http://127.0.0.1:11434/v1/chat/completions
resource: agentmemory://observation/obs_mrtpepz7_1a7d72544803
tags: ["LLM benchmarking", "Ollama API", "local LLM inference", "model evaluation", "commandrun"]
timestamp: 2026-07-20T20:55:29.530816+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

A Python benchmark script tested nine local LLM models through an Ollama-compatible API, measuring response latency and output length for a single prompt. Only llama3.2:3b, qwen3-coder:latest, and qwen2.5-coder:latest produced substantial output; most qwen3 variants and gemma4 returned empty responses, indicating potential compatibility or context issues with those models.

## Facts
- Working directory: /Volumes/AI/agentmemory
- Prompt source: /tmp/sem_prompt.txt
- Models tested: qwen3:latest, qwen3-coder:latest, qwen3.5:latest, gemma4:12b-mlx, llama3.2:3b, qwen3:1.7b, qwen3:4B, qwen2.5-coder:latest, deepseek-r1:latest
- Request params: max_tokens=700, stream=False, curl --max-time 180s
- llama3.2:3b returned 3786 chars in 27.0s (fastest substantive response)
- qwen3-coder:latest returned 3473 chars in 63.8s
- qwen2.5-coder:latest returned 2891 chars in 46.8s
- qwen3:4B returned 354 chars, deepseek-r1:latest returned 838 chars
- qwen3:latest, qwen3.5:latest, gemma4:12b-mlx, qwen3:1.7b returned 0 chars (empty responses)
- Exit code: 0, no script errors

## Concepts
- LLM benchmarking
- Ollama API
- local LLM inference
- model evaluation

## Files
- `/tmp/sem_prompt.txt`
- `/Volumes/AI/agentmemory`

_Importance: 4 · Confidence: 1_
