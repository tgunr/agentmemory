---
type: CommandRun
title: Test OpenAI-compatible API parameters
description: Verifying support for various chat completion request parameters
resource: agentmemory://observation/obs_mujtiugq_a27ce962d6c4
tags: ["OpenAI API compatibility", "chat completions", "reasoning_effort", "streaming responses", "API parameter testing", "commandrun"]
timestamp: 2026-09-27T12:52:05.687612+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 5
confidence: 1
---
# Summary

The user ran a battery of curl commands to test how the local LLM server handles different OpenAI-compatible API features. This was used to identify the limitations of the 'system' model, specifically that it does not support the reasoning_effort parameter.

## Facts
- Endpoint: http://localhost:8001/v1/chat/completions
- Tested parameters: content-array, system+array, max_completion_tokens, parallel_tool_calls, response_format, reasoning_effort, and metadata
- reasoning_effort failed with 400 error: "reasoning_effort is not supported by the 'system' model."
- Most other parameters successfully returned streaming-style chat completion chunks

## Concepts
- OpenAI API compatibility
- chat completions
- reasoning_effort
- streaming responses
- API parameter testing

_Importance: 5 · Confidence: 1_
