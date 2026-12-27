---
type: file_edit
title: Patch agent-memory-infrastructure skill with circuit breaker and Ollama guidance
description: skill_manage applied 1 patch operation successfully
resource: agentmemory://observation/obs_mwuseopr_5683335e29fd
tags: ["ResilientProvider circuit breaker", "Ollama single-threaded inference", "compression_failed", "file_edit"]
timestamp: 2026-11-24T14:25:44.607397+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

The agent-memory-infrastructure skill was patched to add operational notes on ResilientProvider circuit breaker behavior and recovery, plus local Ollama single-threaded inference constraints and model size recommendations for compression workloads.

## Facts
- Skill name: agent-memory-infrastructure
- Action: patch, 1 operation applied, success: true
- ResilientProvider circuit breaker opens after 3 failures within 60s, stays open for 30s, throws circuit_breaker_open which compress.ts catches and returns as compression_failed
- Local Ollama on port 11434 is single-threaded; large models (qwen3:14b, 8.5GB) block the HTTP frontend during inference
- Recommendation: prefer qwen3:1.7b for compression volume; use larger models only when tolerating 60-120s per call

## Concepts
- ResilientProvider circuit breaker
- Ollama single-threaded inference
- compression_failed

_Importance: 5 · Confidence: 1_
