---
type: CommandRun
title: Inspect Hermes configuration and model status
description: Checking active LLM provider and model settings via hermes CLI
resource: agentmemory://observation/obs_mta6oe3n_fab33049d5cb
tags: ["LLM configuration", "inference provider", "context window", "hermes CLI", "commandrun"]
timestamp: 2026-08-26T14:22:55.327671+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

The user ran diagnostic commands to verify the current Hermes environment configuration. The output reveals the active local/provider model setup and identifies missing credentials and credit issues for premium tool access.

## Facts
- Default model is set to nous/hy3-free
- Ollama context window (ollama_num_ctx) is 65536
- Provider is turboquant using base_url http://127.0.0.1:8000/v1
- OpenAI Codex and various API-Key Providers (Z.AI, Kimi, StepFun) are not configured
- Nous Portal account lacks paid credits, disabling advanced tools like browser, image, and TTS

## Concepts
- LLM configuration
- inference provider
- context window
- hermes CLI

_Importance: 4 · Confidence: 1_
