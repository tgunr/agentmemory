---
type: task
title: Local LLM setup progress: llama-server build and model download complete
description: 3 of 7 tasks done; running llama-server on pve port 8080 in progress
resource: agentmemory://observation/obs_mtg58bhg_8af5f598bb49
tags: ["llama.cpp", "local LLM deployment", "GGUF model", "OpenAI-compatible API", "task"]
timestamp: 2026-08-30T18:29:02.880013+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

Progress update on deploying a local LLM stack on the pve machine. The llama.cpp server and Qwen2.5-14B model are ready; the server is being started on port 8080, after which Hermes config and gateway restart remain to switch to the local model.

## Facts
- Built llama-cpp-python 0.3.9 from PyPI sdist (GLIBC-2.36 compatible)
- Built llama-server binary on pve via cmake with CPU AVX2 support
- Downloaded Qwen2.5-14B-Instruct q4_k_m GGUF as 3 shards in ~/models
- Running llama-server on pve (OpenAI-compatible API, port 8080) is in progress
- Pending: add local provider to pve Hermes config.yaml and set model selector
- Pending: restart hermes-dashboard gateway (systemd --user) and verify local model switch
- Pending: end-to-end test sending a prompt via local model through Hermes

## Concepts
- llama.cpp
- local LLM deployment
- GGUF model
- OpenAI-compatible API

## Files
- `~/models`

_Importance: 5 · Confidence: 1_
