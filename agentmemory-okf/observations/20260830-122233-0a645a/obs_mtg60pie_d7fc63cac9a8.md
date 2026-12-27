---
type: CommandRun
title: llama.cpp server crashes with FastAPI middleware TypeError
description: Remote session proc_c4881cdd0c0a on pve.local
resource: agentmemory://observation/obs_mtg60pie_d7fc63cac9a8
tags: ["llama.cpp server", "FastAPI middleware TypeError", "local LLM inference", "commandrun"]
timestamp: 2026-08-30T18:51:07.427019+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A remote llama.cpp server session on pve.local failed during startup with a FastAPI/Starlette middleware TypeError, causing the /v1/chat/completions endpoint to return 500 errors. The Qwen2.5-14B GGUF model was being served via llama_cpp.server on CPU with a 128k context window.

## Facts
- Session ID: proc_c4881cdd0c0a, command executed via ssh on pve.local
- Model: qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf, served by llama_cpp.server on port 8080
- Server config: n_ctx 131072, n_threads 48, n_batch 1024, n_gpu_layers 0 (CPU-only)
- Error: TypeError cannot unpack non-iterable type object in FastAPI build_middleware_stack (starlette/fastapi)
- Request POST /v1/chat/completions returned HTTP 500 Internal Server Error
- Log has 798 total lines, last 25 lines shown

## Concepts
- llama.cpp server
- FastAPI middleware TypeError
- local LLM inference

## Files
- `~/.hermes/hermes-agent/venv/bin/activate`
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 5 · Confidence: 1_
