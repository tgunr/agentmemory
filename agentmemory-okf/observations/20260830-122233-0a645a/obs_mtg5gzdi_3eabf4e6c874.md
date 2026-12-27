---
type: Error
title: llama_cpp server request exceeds context window
description: Qwen2.5-14B running locally on pve.local via SSH
resource: agentmemory://observation/obs_mtg5gzdi_3eabf4e6c874
tags: ["llama_cpp server", "context window overflow", "SSE streaming error", "error"]
timestamp: 2026-08-30T18:35:47.091053+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A local llama_cpp server on pve.local is serving Qwen2.5-14B with an 8192-token context window. A chat completion request attempted to process 19127 tokens, exceeding the configured limit and raising a ValueError during SSE streaming. The caller needs to reduce prompt size or increase n_ctx.

## Facts
- Process running llama_cpp.server with model qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- Config: n_gpu_layers 0, n_ctx 8192, n_threads 48, host 127.0.0.1, port 8080
- ValueError raised: Requested tokens (19127) exceed context window of 8192
- Failure occurs in _convert_text_completion_chunks_to_chat during streaming SSE response

## Concepts
- llama_cpp server
- context window overflow
- SSE streaming error

_Importance: 5 · Confidence: 1_
