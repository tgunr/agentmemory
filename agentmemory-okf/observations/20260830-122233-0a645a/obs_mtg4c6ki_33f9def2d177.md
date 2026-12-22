---
type: task
title: Todo list updated for llama.cpp deployment on pve
description: Local Qwen2.5-14B model server setup with Hermes integration
resource: agentmemory://observation/obs_mtg4c6ki_33f9def2d177
tags: ["llama.cpp", "GGUF model deployment", "Hermes local provider", "task"]
timestamp: 2026-08-30T18:04:03.518994+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

The todo tool updated a deployment plan for running a local Qwen2.5-14B model server on pve using llama.cpp. Source acquisition is in progress (GitHub throttled, using Mac download + scp), the model weights are already downloaded, and five tasks remain pending including building the server, configuring Hermes, and verifying end-to-end.

## Facts
- 7 total tasks: 1 in progress, 1 completed, 5 pending
- Task 1 in progress: obtain llama.cpp source on pve via Mac tarball then scp (GitHub throttled)
- Task 3 completed: Qwen2.5-14B-Instruct q4_k_m GGUF downloaded, 3 shards in ~/models
- Pending tasks include building llama-server (cmake, AVX2), running on port 8080, adding Hermes provider, restarting gateway, and end-to-end testing

## Concepts
- llama.cpp
- GGUF model deployment
- Hermes local provider

_Importance: 4 · Confidence: 1_
