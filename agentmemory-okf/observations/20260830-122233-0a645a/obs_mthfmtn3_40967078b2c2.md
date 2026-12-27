---
type: CommandRun
title: llama.cpp Qwen2.5-14B server started via SSH on pve.local
description: proc_16292432fc1e serving on 127.0.0.1:8080 with CPU-only inference
resource: agentmemory://observation/obs_mthfmtn3_40967078b2c2
tags: ["llama.cpp", "LLM inference server", "Qwen2.5", "GGUF model quantization", "CPU-only inference", "SSH remote command execution", "commandrun"]
timestamp: 2026-08-31T16:08:01.907928+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A llama.cpp Python inference server was launched via SSH on pve.local using the Qwen2.5-14B-instruct GGUF model. It is configured for CPU-only execution with a 131k context window and is actively serving chat completion requests on localhost port 8080, returning successful HTTP 200 responses with observed generation throughput around 3 tokens per second.

## Facts
- Session ID: proc_16292432fc1e
- Command executed over SSH on pve.local: python -m llama_cpp.server with model ~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- Server configuration: n_gpu_layers 0 (CPU), n_ctx 131072, n_threads 48, n_batch 1024, host 127.0.0.1, port 8080
- Status: running; log shows multiple HTTP 200 responses for /v1/chat/completions and /v1/models endpoints
- Performance: model load ~4095 ms, prompt eval ~358 ms/token, generation ~3.11 tokens/second
- Log output truncated: 15 of 618 total lines shown

## Concepts
- llama.cpp
- LLM inference server
- Qwen2.5
- GGUF model quantization
- CPU-only inference
- SSH remote command execution

## Files
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 5 · Confidence: 1_
