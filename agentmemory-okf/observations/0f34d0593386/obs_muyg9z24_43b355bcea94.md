---
type: Error
title: Ollama model not found and agentmemory compression failures
description: Diagnostic check of Ollama API and agentmemory error logs
resource: agentmemory://observation/obs_muyg9z24_43b355bcea94
tags: ["Ollama API", "circuit breaker pattern", "model not found error", "agentmemory compression", "error"]
timestamp: 2026-10-07T18:37:49.367061+00:00
source: agentmemory
session_id: 0f34d0593386
importance: 7
confidence: 1
---
# Summary

A diagnostic command revealed that the specified llama3.2:3b model is missing from the local Ollama server. This missing model is causing downstream failures in the agentmemory compression service, which is currently triggering a circuit breaker.

## Facts
- The model 'llama3.2:3b' was not found in the local Ollama instance via /v1/chat/completions.
- agentmemory compression is failing with 'circuit_breaker_open' errors.
- agentmemory also reports 'fetch failed' and OpenAI API 404 errors when attempting to use the missing llama3.2:3b model.

## Concepts
- Ollama API
- circuit breaker pattern
- model not found error
- agentmemory compression

## Files
- `/tmp/agentmemory.stderr.log`

_Importance: 7 · Confidence: 1_
