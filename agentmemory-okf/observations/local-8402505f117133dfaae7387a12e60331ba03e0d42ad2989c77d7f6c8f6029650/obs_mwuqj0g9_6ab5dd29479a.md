---
type: CommandRun
title: AgentMemory summarize failures from missing model and circuit breaker
description: terminal command inspecting /tmp/agentmemory.stderr.log
resource: agentmemory://observation/obs_mwuqj0g9_6ab5dd29479a
tags: ["agentmemory", "circuit breaker", "LLM summarization", "model_not_found", "commandrun"]
timestamp: 2026-11-24T13:33:07.209223+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the agentmemory stderr log and surfaced repeated summarization failures. Initial failures were caused by a nonexistent OpenAI model 'kilo/kilo-auto/balanced' returning HTTP 404 model_not_found, after which the circuit breaker opened and blocked further summarization attempts across many session IDs, indicating a degraded summarization pipeline.

## Facts
- Command: tail -n 30 /tmp/agentmemory.stderr.log | grep -E "compress|retry|XML|parse|LLM|failed" | head -20
- Exit status: ok, duration 87ms, no error
- Errors include OpenAI API error (404) model_not_found for model 'kilo/kilo-auto/balanced'
- Errors include circuit_breaker_open across many session IDs
- Affected sessions include evt_00fc5fc23001lMxF5vebkmIvMg, evt_00fd61405001ZKeCTAUefdr5fO, and others

## Concepts
- agentmemory
- circuit breaker
- LLM summarization
- model_not_found

## Files
- `/tmp/agentmemory.stderr.log`

_Importance: 4 · Confidence: 1_
