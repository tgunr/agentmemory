---
type: CommandRun
title: Verified local LLM server on pve.local responds with LOCAL_MODEL_OK
description: SSH test of an OpenAI-compatible inference endpoint on port 8080
resource: agentmemory://observation/obs_mtg5ckld_4e895587411c
tags: ["local LLM inference server", "OpenAI-compatible API", "/v1/models and /v1/chat/completions endpoints", "Qwen2.5 14B", "GGUF quantization (Q4_K_M)", "SSH remote testing", "commandrun"]
timestamp: 2026-08-30T18:32:21.310893+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

A quick smoke test confirmed the local inference server on pve.local is up and serving the Qwen2.5-14B GGUF model through an OpenAI-compatible API. The model listing and a generated completion both succeeded, so the local LLM endpoint is functional for further requests.

## Facts
- Serving model id is "/home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf" (Qwen2.5 14B, Q4_K_M GGUF quantized, 3 shard files)
- GET http://127.0.0.1:8080/v1/models returned one entry: {"id":"/home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf","object":"model","owned_by":"me"}
- POST /v1/chat/completions with model qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf, temperature 0, max_tokens 20, prompt "Reply with exactly: LOCAL_MODEL_OK" returned RESPONSE: LOCAL_MODEL_OK
- Command ran via ssh pve.local, exit code 0, no errors

## Concepts
- local LLM inference server
- OpenAI-compatible API
- /v1/models and /v1/chat/completions endpoints
- Qwen2.5 14B
- GGUF quantization (Q4_K_M)
- SSH remote testing

## Files
- `/home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 4 · Confidence: 1_
