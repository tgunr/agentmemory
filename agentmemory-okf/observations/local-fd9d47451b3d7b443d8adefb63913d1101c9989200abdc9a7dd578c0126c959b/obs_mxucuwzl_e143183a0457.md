---
type: CommandRun
title: Ollama qwen3:8b generation benchmark via curl
description: Local LLM inference test on localhost:11434
resource: agentmemory://observation/obs_mxucuwzl_e143183a0457
tags: ["Ollama local inference", "LLM benchmarking", "qwen3:8b", "commandrun"]
timestamp: 2026-12-19T11:50:10.305388+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 3
confidence: 1
---
# Summary

A curl request was sent to the local Ollama instance to generate a one-sentence summary using qwen3:8b. The model produced the expected summary in 11 tokens at ~4.47 tok/s with a 7.6s model load time, confirming the local inference endpoint is operational.

## Facts
- Model: qwen3:8b served by Ollama at http://localhost:11434/api/generate
- Prompt: "Summarize in one sentence: the deploy failed because the API key expired."
- Response: "The deployment failed due to an expired API key."
- eval_count: 11 tokens, eval_duration: 2.46s, throughput: 4.47 tok/s
- load_duration: 7.6s, total duration: 11824ms
- Exit code 0, no errors

## Concepts
- Ollama local inference
- LLM benchmarking
- qwen3:8b

_Importance: 3 · Confidence: 1_
