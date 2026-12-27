---
type: CommandRun
title: Direct LLM backend test on pve.local returns correct math answer
description: SSH curl to local OpenAI-compatible endpoint on port 8080
resource: agentmemory://observation/obs_mtk5tgdf_4839ab059006
tags: ["LLM inference backend", "OpenAI-compatible chat API", "GGUF quantized model", "commandrun"]
timestamp: 2026-09-02T13:56:33.696859+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

An SSH command was run against pve.local to curl a local OpenAI-compatible chat completions endpoint on port 8080. The Qwen2.5-7B-Instruct Q4_K_M GGUF model correctly answered "4" to "What is 2+2?" when instructed to answer with just the number. This test validates the direct backend for comparison purposes, likely against a proxy or gateway layer.

## Facts
- SSH target: pve.local
- Endpoint: http://127.0.0.1:8080/v1/chat/completions
- Model: /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
- Test prompt: "What is 2+2?" with system instruction "Answer with just the number."
- Response content: "4", finish_reason: "stop"
- Token usage: 26 prompt, 1 completion, 27 total
- Exit code: 0, no error
- Context: direct backend for comparison

## Concepts
- LLM inference backend
- OpenAI-compatible chat API
- GGUF quantized model

## Files
- `/home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf`

_Importance: 4 · Confidence: 1_
