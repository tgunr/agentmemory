---
type: Error
title: llama.cpp server rejects json_schema response_format
description: Qwen2.5-14B served via llama.cpp on pve.local
resource: agentmemory://observation/obs_mtg5r40w_5d9effd32347
tags: ["llama.cpp", "structured output", "json_schema response format", "OpenAI-compatible API", "error"]
timestamp: 2026-08-30T18:43:39.678610+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 6
confidence: 1
---
# Summary

The running llama.cpp server on pve.local is otherwise operational but rejects chat completion requests using response_format with type 'json_schema'. The installed llama_cpp server only accepts 'text' or 'json_object' for response_format.type, causing 500 errors. Callers must either use 'json_object' or a newer llama_cpp version supporting json_schema.

## Facts
- Process session_id: proc_a547eb9f0991, status: running
- Server command: python -m llama_cpp.server with model qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf, n_gpu_layers 0, n_ctx 131072, n_threads 48, n_batch 1024, host 127.0.0.1, port 8080
- Validation error: response_format.type input 'json_schema' rejected; expected 'text' or 'json_object'
- Endpoint affected: POST /v1/chat/completions returns 500 Internal Server Error
- Installed llama_cpp version does not support structured output via json_schema response format

## Concepts
- llama.cpp
- structured output
- json_schema response format
- OpenAI-compatible API

## Files
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/server/app.py`

_Importance: 6 · Confidence: 1_
