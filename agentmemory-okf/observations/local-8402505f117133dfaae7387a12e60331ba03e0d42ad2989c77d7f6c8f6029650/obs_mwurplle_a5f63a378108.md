---
type: CommandRun
title: Kilo gateway API connectivity test with kilo-auto/small
description: curl chat-completion probe against api.kilo.ai using a key read from the local agentmemory env file
resource: agentmemory://observation/obs_mwurplle_a5f63a378108
tags: ["Kilo AI gateway", "OpenAI-compatible chat completions API", "model routing and alias fallback", "curl API test", "environment secrets from dotenv", "commandrun"]
timestamp: 2026-11-24T14:06:14.162245+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 3
confidence: 1
---
# Summary

A quick connectivity and model-routing check of the Kilo AI gateway was performed by calling its OpenAI-compatible chat completions endpoint with a key loaded from ~/.agentmemory/.env. The endpoint responded successfully but served the request with google/gemma-4-26b-a4b-it rather than the requested kilo-auto/small, so the alias appears to resolve elsewhere.

## Facts
- Command extracted OPENAI_API_KEY from ~/.agentmemory/.env and sent a Bearer-authenticated POST to https://api.kilo.ai/api/gateway/v1/chat/completions with model kilo-auto/small (30s curl timeout, tool timeout 45s).
- Response reported model google/gemma-4-26b-a4b-it instead of the requested kilo-auto/small, indicating the gateway alias is routed to another upstream model.
- The returned completion echoed back the exact test XML prompt, finish_reason was stop, exit_code 0, no error; usage was 78 prompt tokens, 58 completion tokens, total 136, cost 0.000046.
- Overall status ok, duration 2424 ms.
- Secret value was sourced from a local dotenv file and must not be echoed or persisted.

## Concepts
- Kilo AI gateway
- OpenAI-compatible chat completions API
- model routing and alias fallback
- curl API test
- environment secrets from dotenv

## Files
- `~/.agentmemory/.env`

_Importance: 3 · Confidence: 1_
