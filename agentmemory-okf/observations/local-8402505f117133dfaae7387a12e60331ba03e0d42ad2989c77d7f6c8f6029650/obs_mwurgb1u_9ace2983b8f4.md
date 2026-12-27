---
type: file_edit
title: Patched agentmemory-hermes-integration notes with Kilo model selection and gotchas
description: Updated compression model guidance and switch procedure for agentmemory
resource: agentmemory://observation/obs_mwurgb1u_9ace2983b8f4
tags: ["AgentMemory compression", "Kilo gateway model IDs", "circuit breaker reset", "Ollama local inference", "environment file hygiene", "file_edit"]
timestamp: 2026-11-24T13:59:00.594101+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 6
confidence: 1
---
# Summary

Patched the agentmemory-hermes-integration memory entry to expand model-selection guidance and key gotchas for the Kilo gateway and local Ollama alternatives. The update documents that kilo-auto/small cannot emit valid compression XML, kilo-auto/efficient works but needs a paid account, and Kilo IDs must not carry a "kilo/" prefix or the circuit breaker trips on 404. It also records local Ollama trade-offs and .env hygiene pitfalls.

## Facts
- kilo-auto/small fails with "Failed to parse compression XML"; do not use for compression
- kilo-auto/efficient works and requires a paid Kilo account
- Kilo model IDs have no "kilo/" prefix; correct form is "kilo-auto/efficient", not "kilo/kilo-auto/efficient"
- Wrong model ID returns HTTP 404, trips the AgentMemory circuit breaker; restart service to reset
- Verify model IDs via GET https://api.kilo.ai/api/gateway/v1/models before configuring
- qwen3:1.7b (local Ollama) works cleanly: qualityScore 75-100, occasional 120s timeouts on large batches
- qwen3:14b is high quality but 60-120s per inference and blocks Ollama HTTP frontend on port 11434
- llama3.2:3b has ~53% failure rate at ~29.7s avg latency with 120s timeouts
- OPENAI_API_KEY line is commented out by default; append an active line rather than sed-replace
- OPENAI_BASE_URL must end in /v1 (https://api.kilo.ai/api/gateway/v1); bare base is rejected
- .env accumulates stale duplicate active lines; use Python atomic rewrite instead of appending

## Concepts
- AgentMemory compression
- Kilo gateway model IDs
- circuit breaker reset
- Ollama local inference
- environment file hygiene

## Files
- `agentmemory-hermes-integration`

_Importance: 6 · Confidence: 1_
