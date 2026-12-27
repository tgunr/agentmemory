---
type: CommandRun
title: KiloCode API test returned truncated response (max_tokens too small)
description: POST to api.kilo.ai chat/completions with kilo-auto/free model
resource: agentmemory://observation/obs_mwus1sey_97f60c400855
tags: ["KiloCode API gateway", "chat completions truncation", "reasoning tokens", "model routing", "commandrun"]
timestamp: 2026-11-24T14:15:42.874312+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A test call to the KiloCode gateway chat completions endpoint succeeded with HTTP 200 but produced no usable content because max_tokens=100 was entirely spent on reasoning. The served model was nvidia/nemotron-3.5-super-vl:free rather than the requested kilo-auto/free alias. To get actual XML output, max_tokens must be increased.

## Facts
- Endpoint called: https://api.kilo.ai/api/gateway/v1/chat/completions
- Requested model "kilo-auto/free"; served model was "nvidia/nemotron-3.5-super-vl:free" via Nvidia provider
- HTTP 200 in 26.47s; exit code 0
- max_tokens=100 was fully consumed by reasoning tokens, leaving content null
- finish_reason: length (response truncated); prompt_tokens=53, completion_tokens=100, total=153, cost=0
- API key sourced from KILOCODE_API_KEY in ~/.hermes/.env

## Concepts
- KiloCode API gateway
- chat completions truncation
- reasoning tokens
- model routing

## Files
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
