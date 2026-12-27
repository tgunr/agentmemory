---
type: CommandRun
title: LLM inference test via SSH and curl to local API server
description: Tested Qwen2.5-7B GGUF model on pve.local at port 9091
resource: agentmemory://observation/obs_mtk9qybw_2ede1dce682e
tags: ["LLM inference", "llama.cpp server", "GGUF quantized model", "CPU vs GPU parallel processing", "REST chat completions API", "commandrun"]
timestamp: 2026-09-02T15:46:35.462801+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

An SSH command to pve.local wrote a chat completion request to /tmp/example_req2.json and sent it via curl to a local inference API at port 9091. The Qwen2.5-7B GGUF model responded successfully in about 17.5 seconds with HTTP 200, explaining that GPUs outperform CPUs for LLM inference due to massively parallel cores optimized for vector operations.

## Facts
- Ran ssh pve.local to create /tmp/example_req2.json via heredoc and POST it to http://127.0.0.1:9091/v1/chat/completions
- Model used: /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf (Qwen2.5-7B instruct Q4_K_M GGUF)
- Request asked for a 2-sentence summary of why CPUs are slower than GPUs for LLM inference; temperature 0.7, max_tokens 128, stream false
- Response: HTTP 200 in 17.475547s; usage 43 prompt + 62 completion = 105 total tokens; exit code 0

## Concepts
- LLM inference
- llama.cpp server
- GGUF quantized model
- CPU vs GPU parallel processing
- REST chat completions API

## Files
- `/tmp/example_req2.json`

_Importance: 4 · Confidence: 1_
