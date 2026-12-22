---
type: Error
title: AgentMemory summarization errors: circuit breaker and missing model
description: Post-tool terminal log tail revealed repeated Summarize failures
resource: agentmemory://observation/obs_mwuqegrw_af54f1229830
tags: ["circuit breaker", "model_not_found", "agentmemory summarization", "OpenAI API 404", "WebSocket error", "error"]
timestamp: 2026-11-24T13:29:35.084740+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the agentmemory stderr log and surfaced repeated summarization failures. The dominant error is circuit_breaker_open, with several OpenAI API 404 responses indicating the model kilo/kilo-auto/balanced is not found on the gateway. OTel WebSocket errors also appeared, suggesting the summarization pipeline is degraded by both upstream model unavailability and tripped circuit breakers.

## Facts
- Command tail -n 50 /tmp/agentmemory.stderr.log filtered for compress|retry|LLM|parse|XML|error
- Multiple agentmemory Summarize failures with error "circuit_breaker_open" across session IDs including evt_00f58bdea001l9gP88hubLoSJK, evt_00fc5fcb00012vygHZ07bKVC4H, evt_00fd0b67d001QnwrW0hFEkuAe8
- OpenAI API error 404 model_not_found: requested model 'kilo/kilo-auto/balanced' does not exist; advised to use exact model id from /api/gateway/models
- OTel WebSocket errors observed in log output
- Tool call status: ok, duration 18932 ms, no tool-level error

## Concepts
- circuit breaker
- model_not_found
- agentmemory summarization
- OpenAI API 404
- WebSocket error

## Files
- `/tmp/agentmemory.stderr.log`

_Importance: 5 · Confidence: 1_
