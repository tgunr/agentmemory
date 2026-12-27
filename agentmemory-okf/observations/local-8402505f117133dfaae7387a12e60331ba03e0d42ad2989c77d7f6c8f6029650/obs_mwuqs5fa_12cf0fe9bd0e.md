---
type: CommandRun
title: Ollama OpenAI-compatible API test fails with JSON decode error
description: curl to localhost:11434/v1/chat/completions returned empty or invalid JSON
resource: agentmemory://observation/obs_mwuqs5fa_12cf0fe9bd0e
tags: ["OpenAI-compatible API", "Ollama", "LLM completion testing", "JSONDecodeError", "commandrun"]
timestamp: 2026-11-24T13:40:13.558300+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

The agent ran a curl request against the local Ollama OpenAI-compatible chat completions endpoint to verify connectivity for agentmemory, but curl returned no valid JSON. The downstream python json.load failed with JSONDecodeError at column 0, indicating the HTTP response was empty or non-JSON, likely because the Ollama server was not reachable or not returning a valid chat completion response.

## Facts
- Command tested the OpenAI-compatible completions API at http://127.0.0.1:11434/v1/chat/completions using model qwen3:14b
- curl output was piped to python3 json.load which raised json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)
- Exit code was 1, duration was 121086 ms, status was error
- Request used Authorization: Bearer ollama, stream disabled, temperature 0

## Concepts
- OpenAI-compatible API
- Ollama
- LLM completion testing
- JSONDecodeError

_Importance: 5 · Confidence: 1_
